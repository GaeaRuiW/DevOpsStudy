# 从 Ingress 到 Pod 的请求链路

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [08 Kubernetes 服务与网络](../../CATALOG.md#unit-08) · 第 09 课

> **学习目标**　外部请求返回 502 时，怎样分段检查入口、服务与网络？

## 01 · Ingress：七层路由大闸（南北向流量入口）

### 痛点：NodePort 和 LoadBalancer 都不够好

| 方式 | 缺点 |
|------|------|
| **NodePort** | 端口范围受限（30000-32767）；客户端必须带端口号访问，不优雅、不安全；无法按路径/域名路由 |
| **LoadBalancer** | 每个 [Service](Service.md) 买一个公网 SLB/ELB；100 个微服务 = 100 份公网 LB 账单，成本爆炸 |

### 终极解法：Ingress + Ingress Controller

```mermaid
graph LR
    User["公网用户"] -->|"HTTPS"| SLB["公网 SLB<br/>(唯一入口)"]
    SLB --> IC["Ingress Controller<br/>(Nginx / Envoy Pod)"]

    IC -->|"/api/chat → "| SvcA["Service A<br/>(vLLM 推理)"]
    IC -->|"/api/embed → "| SvcB["Service B<br/>(向量服务)"]
    IC -->|"/dashboard → "| SvcC["Service C<br/>(前端面板)"]

    SvcA --> PA1["Pod A-1"]
    SvcA --> PA2["Pod A-2"]
    SvcB --> PB1["Pod B-1"]

    style IC fill:#d6eaf8,stroke:#2980b9
    style SLB fill:#f9e79f,stroke:#f39c12
```

- **Ingress**：一个 API 规则集合（YAML），定义 Host + Path → Service 的映射。
- **Ingress Controller**：真正干活的 [Pod](Pod.md)——通过 [List-Watch](Kube-APIServer%20与%20etcd.md) 监听 Ingress 规则变化，自动生成 `nginx.conf`（或 Envoy 配置），执行 `nginx -s reload` 热更新。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ai-gateway
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"          # 灰度发布
    nginx.ingress.kubernetes.io/canary-weight: "10"      # 10% 流量切新版
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /v1/chat
            pathType: Prefix
            backend:
              service:
                name: vllm-backend
                port:
                  number: 80
          - path: /v1/embeddings
            pathType: Prefix
            backend:
              service:
                name: embedding-svc
                port:
                  number: 80
  tls:
    - hosts:
        - api.example.com
      secretName: tls-secret                              # HTTPS 证书
```

> **一句话**：只买一个公网 IP 绑在 Ingress Controller 上，它就能把 HTTP/HTTPS 流量按域名和路径精准路由到后端几千个 Service。

### Ingress Controller 本质

| 维度 | 说明 |
|------|------|
| **部署方式** | 通常以 [DaemonSet](DaemonSet.md) 或 Deployment 运行在边缘节点 |
| **底层实现** | Nginx-Ingress / Envoy（Istio Gateway）/ Traefik / Kong |
| **动态热更新** | List-Watch 感知规则变化 → 生成配置 → reload，**零停机** |
| **SSL 终结** | 在 Controller 层解密 HTTPS，后端 Pod 只需处理 HTTP，减少加解密开销 |
| **与 [Nginx](../网络/LVS与Nginx.md) 的关系** | Ingress Controller 就是一个七层 Nginx Pod，04.07 学的 Nginx 架构在此完全复用 |

---

## 02 · CNI：跨宿主机通信的地下铁（东西向流量基建）

### 痛点

同一台机器上的 Pod 通过虚拟网桥（`cni0`）通信没问题。但 Pod A 在 Node-1（`10.244.1.5`），Pod B 在 Node-2（`10.244.2.8`），它们怎么用 Pod IP 直接互相通信？

### K8s 网络铁律

**所有 Pod 都可以不经过 NAT 直接与任何其他 Pod 通信。** K8s 不自己实现网络，而是定义了 **CNI（Container Network Interface）** 标准接口，各厂商写插件。

### 两大派系：Overlay vs Underlay

```mermaid
graph TB
    subgraph Overlay ["Overlay 隧道模式（Flannel VXLAN）"]
        direction LR
        PA["Pod A<br/>10.244.1.5<br/>(Node-1)"]
        VTEP1["VTEP<br/>封包：<br/>Pod 包 → UDP"]
        NET1["物理网络<br/>Node-1 → Node-2<br/>(UDP 隧道)"]
        VTEP2["VTEP<br/>解包：<br/>UDP → Pod 包"]
        PB["Pod B<br/>10.244.2.8<br/>(Node-2)"]
        PA --> VTEP1 --> NET1 --> VTEP2 --> PB
    end

    subgraph Underlay ["Underlay 路由模式（Calico BGP）"]
        direction LR
        PC["Pod C<br/>10.244.1.5<br/>(Node-1)"]
        RT1["Node-1 路由表<br/>10.244.2.0/24 → Node-2"]
        NET2["物理网络<br/>直接路由转发<br/>（无封包）"]
        RT2["Node-2 路由表<br/>→ cni0 → Pod D"]
        PD["Pod D<br/>10.244.2.8<br/>(Node-2)"]
        PC --> RT1 --> NET2 --> RT2 --> PD
    end

    style Overlay fill:#fadbd8,stroke:#e74c3c
    style Underlay fill:#d5f5e3,stroke:#27ae60
```

### Overlay 隧道（Flannel VXLAN / Calico IPIP）

**机制**：Pod 的原始数据包被塞进宿主机的 UDP 包里（封包），通过物理网络送到目标 Node 后拆开（解包），再转给目标 Pod。

```
[Pod IP 头 | Pod 数据] → 封包 → [Node IP 头 | UDP 头 | VXLAN 头 | Pod IP 头 | Pod 数据] → 物理网络 → 解包
```

| 优点 | 缺点 |
|------|------|
| 兼容性极好，什么烂网络都能跑 | 封包/解包消耗 CPU |
| 不需要底层网络设备配合 | 网络性能损耗 **20%-30%** |
| 配置简单，开箱即用 | MTU 因额外头部缩小（VXLAN 50 字节开销） |

### Underlay 路由（Calico BGP）

**机制**：完全不封包。每台 Node 变成一台路由器，通过 **BGP（边界网关协议）** 将 Pod IP 段广播给机房物理交换机。数据包按路由表直接转发。

| 优点 | 缺点 |
|------|------|
| 性能几乎等于物理网络原生（**无封包开销**） | 需要底层网络设备支持 BGP |
| 支持 Network Policy（网络策略） | 跨子网 / 跨机房部署复杂度高 |
| 适合高性能计算场景 | 需要网络团队配合 |

### 第三代：eBPF 驱动（Cilium）

Cilium 用内核态的 **[eBPF](../操作系统/eBPF.md)** 程序替代 iptables 做包过滤和路由，绕过了 netfilter 框架，进一步降低延迟。同时原生支持 L7 可观测性（HTTP/gRPC 级别的流量监控）和 Network Policy。

### 全面对比

| 维度 | Flannel (VXLAN) | Calico (BGP) | Cilium (eBPF) |
|------|-----------------|--------------|---------------|
| **转发机制** | Overlay 隧道（封包/解包） | Underlay 路由（BGP 广播） | eBPF 内核态直转 |
| **性能** | 损耗 20-30% | 接近原生 | 接近原生 + 更低延迟 |
| **Network Policy** | 不支持 | 支持（基于 iptables） | 支持（基于 eBPF，更高效） |
| **底层要求** | 无（任何网络） | 需 BGP 支持 | 需较新内核（≥4.19） |
| **适用场景** | 小集群 / 测试环境 | **生产 / AI 算力集群** | 大规模 + 可观测需求 |
| **配置复杂度** | 低 | 中 | 中高 |

---

## 03 · 全景：南北 + 东西流量路径

```mermaid
graph TB
    User["公网用户"] -->|"HTTPS"| SLB["公网 SLB"]
    SLB -->|"南北向"| IC["Ingress Controller<br/>(Nginx Pod on Node-1)"]
    IC -->|"路由: /v1/chat"| SvcA["Service A (ClusterIP)"]

    subgraph Node1 ["Node-1"]
        IC
        KP1["kube-proxy<br/>iptables/IPVS"]
    end

    subgraph Node2 ["Node-2"]
        PodA["vLLM Pod"]
        KP2["kube-proxy"]
    end

    SvcA -->|"DNAT by kube-proxy"| KP1
    KP1 -->|"东西向<br/>(CNI: Calico BGP)"| PodA

    style IC fill:#d6eaf8,stroke:#2980b9
    style SLB fill:#f9e79f,stroke:#f39c12
```

1. **南北向**（外 → 内）：用户 → 公网 SLB → [Ingress](Ingress.md) Controller → 按规则路由到 [Service](Service.md) → [kube-proxy](kube-proxy.md) DNAT 到 Pod
2. **东西向**（内 ↔ 内）：Pod 之间跨节点通信由 [CNI](CNI.md) 插件负责（Overlay 隧道 / BGP 路由 / eBPF 直转）

---

## 04 · AI Infra 视角

1. **推理 API 灰度发布**：通过 Ingress 的 `canary-weight` 注解，将 10% 真实流量切给新上线的 Llama-3 节点验证，90% 留在旧模型。配置变更通过 List-Watch 动态热更新，零停机。

2. **分布式训练 CNI 选型**：AI 训练的多卡张量同步（NCCL AllReduce）对网络延迟和带宽极其敏感。**坚决不用 Flannel VXLAN**——封包/解包的 CPU 抢占和 20-30% 的吞吐折损完全不可接受。应选 Calico BGP 或 Cilium，让容器网络性能逼近物理网卡原生水平。万卡集群还可使用 **[RDMA / GPUDirect](../网络/RDMA与RoCEv2.md)**（绕过 CPU 的 Host Channel Adapter 直传），此时 CNI 只负责管理面通信。底层原理详见 [CNI底层原理](../网络/CNI底层原理.md)。

3. **Ingress + Service Mesh**：当微服务数量上百时，仅靠 Ingress 做边缘路由不够——内部服务间的[熔断](../../开发/分布式系统/熔断与降级.md)、[限流](../../开发/分布式系统/限流算法.md)、链路追踪需要 **Service Mesh**（如 Istio / Linkerd）。Istio 的数据面 Envoy Sidecar 可以与 Ingress Controller 共享同一套 Envoy 配置体系。

---

[← 上一篇 · Ingress 与 HTTP 入口路由](Ingress.md) · [本单元目录](../../CATALOG.md#unit-08) · [下一篇 · PV 与持久化存储资源 →](PV.md)
