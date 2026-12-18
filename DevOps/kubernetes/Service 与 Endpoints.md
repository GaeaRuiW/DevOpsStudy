## 微服务导航仪 —— VIP 幻象与 Endpoints 实体


### 一、Service：永不改变的虚拟前台

#### 1. 痛点

[[Pod]] 是"牛马（Cattle）"，随时生灭，IP 飘忽不定。前端应用不可能追着 Pod IP 的变化改配置。

#### 2. 解法

K8s 引入 [[Service]]。它通过 **Label Selector**（如 `app=vllm-backend`）圈定一批 Pod，分配一个**永不变化**的 ClusterIP（VIP）和集群内 DNS 域名（`<svc>.<ns>.svc.cluster.local`）。前端只需无脑把请求发给这个 VIP 即可。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: vllm-backend
spec:
  selector:
    app: vllm-backend        # 圈定所有带此标签的 Pod
  ports:
    - port: 80               # Service 对外暴露的端口
      targetPort: 8080        # Pod 实际监听的端口
  type: ClusterIP             # 默认类型：集群内可达
```

#### 3. 架构师认知：ClusterIP 是一个彻底的"假 IP"

```mermaid
graph LR
    Client["Pod A<br/>(前端)"] -->|"请求 10.96.0.100:80"| NF["Linux 内核<br/>netfilter / iptables"]
    NF -->|"DNAT: 改写目的地址<br/>→ 192.168.1.2:8080"| Pod1["Pod 1<br/>192.168.1.2"]
    NF -->|"DNAT: 改写目的地址<br/>→ 192.168.1.3:8080"| Pod2["Pod 2<br/>192.168.1.3"]
    NF -->|"DNAT: 改写目的地址<br/>→ 192.168.1.4:8080"| Pod3["Pod 3<br/>192.168.1.4"]

    style NF fill:#f9e79f,stroke:#f39c12
```

- `ifconfig` / `ip addr` 在宿主机上**找不到** ClusterIP，它没有绑定任何物理或虚拟网卡。
- 它完全是 Linux 内核的 **netfilter/iptables**（或 IPVS）规则"伪造"出来的拦截标识。
- 当数据包目的地址命中 ClusterIP 时，内核做 **DNAT（目的地址转换）**，将目的 IP 改写为后端某个真实 Pod IP，完成负载均衡。

> **与 [[LVS与Nginx|LVS]] 的联系**：[[kube-proxy]] 的 IPVS 模式本质就是内核态的 LVS。ClusterIP 就是 LVS 里的 VIP，后端 Pod 就是 Real Server。详见 [[kube-proxy 与内核转发]]。

#### 4. Service 的五种类型

| 类型 | 可达范围 | 说明 |
|------|---------|------|
| **ClusterIP**（默认） | 集群内部 | 分配虚拟 IP，仅集群内 Pod 可访问 |
| **NodePort** | 集群外部 | 在每个 Node 上开放一个固定端口（30000-32767），外部通过 `NodeIP:Port` 访问 |
| **LoadBalancer** | 公网 | 调用云厂商 API 创建外部负载均衡器（如 AWS ELB），自动绑定到 NodePort |
| **ExternalName** | DNS 别名 | 不分配 IP，返回一个 CNAME 记录，用于对接集群外部服务 |
| **Headless**（`clusterIP: None`） | Pod 直连 | 不分配 VIP，DNS 直接返回每个 Pod 的真实 IP，用于 StatefulSet 等需要 Pod 间直连的场景 |

---

### 二、Endpoints：真正的幕后花名册

#### 1. 底层真相

[[Service]] 只是个逻辑定义。真正决定流量去向的是 **[[Endpoints]]** 对象——一张动态维护的"Pod IP 花名册"。

#### 2. 维护机制

```mermaid
sequenceDiagram
    participant EC as Endpoint Controller
    participant API as APIServer
    participant KP as kube-proxy (每个 Node)
    participant KL as Kubelet

    Note over EC: Watch Service 和 Pod 的变化

    KL ->> API: Pod-3 启动完成<br/>Readiness Probe 通过 ✅
    EC ->> API: Watch 到 Pod-3 Ready<br/>→ 将 192.168.1.4:8080 写入 Endpoints
    API ->> KP: Watch 到 Endpoints 更新
    KP ->> KP: 刷新 iptables/IPVS 规则<br/>新增转发目标 192.168.1.4

    Note over KL: Pod-2 崩溃，Readiness Probe 失败 ❌
    KL ->> API: Pod-2 状态 → NotReady
    EC ->> API: Watch 到 Pod-2 NotReady<br/>→ 将 192.168.1.3 从 Endpoints 踢除
    API ->> KP: Watch 到 Endpoints 更新
    KP ->> KP: 刷新规则：移除 192.168.1.3
    Note over KP: 新流量绝不会打到崩溃的 Pod-2
```

| 步骤 | 负责人 | 说明 |
|------|--------|------|
| Pod 启动 + Readiness Probe 通过 | [[Kubelet]] | 只有探针绿灯，Pod 才算"能接客" |
| IP 写入 Endpoints | **Endpoint Controller** | 通过 [[Kube-APIServer 与 etcd\|List-Watch]] 监听 Pod 状态，自动维护花名册 |
| 刷新转发规则 | **[[kube-proxy]]** | Watch Endpoints 变更 → 更新 iptables / IPVS 规则（详见 [[kube-proxy 与内核转发]]） |
| Pod 崩溃 / 探针失败 | Endpoint Controller | 秒级从 Endpoints 踢除，新流量不再路由到坏 Pod |

> **Readiness Probe 在此链路中的决定性作用**：它是 Pod 进入 Endpoints 的"门票"。没有 Readiness Probe 或探针未通过，Pod 的 IP 永远不会出现在转发列表中。

#### 3. kube-proxy：每个节点上的规则刷新器

[[kube-proxy]] 运行在集群**每个 Node** 上，Watch [[Endpoints]] 的变化并刷新本机的内核转发规则：

| 模式 | 原理 | 适用规模 |
|------|------|---------|
| **iptables**（默认） | 为每个 Service + Endpoints 生成 iptables DNAT 规则链 | 中小集群（<1000 Service） |
| **IPVS** | 使用内核态 [[LVS与Nginx\|LVS]] 模块，哈希表查找 | 大规模集群（规则更新 O(1)） |

> iptables 模式下，规则数随 Service 数量**线性增长**，每次更新需要全量重写规则链——大集群会导致规则刷新延迟飙升。切换到 IPVS 模式后，规则存储在内核哈希表中，查找和更新均为 O(1)。

---

### 三、EndpointSlice：超大规模集群的救星

#### 痛点

早期 K8s 中，一个 Service 背后若有 **1 万个 Pod**，则 1 万条 IP 全塞在一个巨大的 Endpoints 对象里。任何一个 Pod 状态变化 → 整个 Endpoints 对象被完整更新 → 通过 [[Kube-APIServer 与 etcd\|APIServer]] 分发给所有节点 → **网络风暴 + APIServer 性能灾难**。

#### 解法：EndpointSlice（K8s 1.21+ 标配）

```mermaid
graph TB
    subgraph Before ["旧方案：Endpoints"]
        EP["一个巨型 Endpoints 对象<br/>10,000 条 Pod IP"]
        EP -->|"1 个 Pod 变化<br/>→ 更新整个对象"| STORM["全量分发<br/>网络风暴"]
    end

    subgraph After ["新方案：EndpointSlice"]
        S1["Slice-1<br/>100 条 IP"]
        S2["Slice-2<br/>100 条 IP"]
        S3["..."]
        S100["Slice-100<br/>100 条 IP"]
        S1 -->|"1 个 Pod 变化<br/>→ 只更新 1 个 Slice"| MINOR["增量分发<br/>影响极小"]
    end

    style STORM fill:#fadbd8,stroke:#e74c3c
    style MINOR fill:#d5f5e3,stroke:#27ae60
```

| 维度 | Endpoints | EndpointSlice |
|------|-----------|---------------|
| **粒度** | 1 个 Service = 1 个对象 | 1 个 Service = N 个 Slice（每个默认 100 条） |
| **更新范围** | Pod 变动 → 更新整个对象 | Pod 变动 → 只更新所在的那个 Slice |
| **APIServer 压力** | O(全量 Pod 数) | O(单 Slice 大小) |
| **适用场景** | 小规模集群 | 万卡 AI 训练集群、超大规模微服务 |

---

### 四、全景：一个请求的服务发现之旅

```mermaid
graph LR
    A["Pod A 客户端"] -->|"DNS 查询"| DNS["CoreDNS<br/>返回 ClusterIP 10.96.0.100"]
    A -->|"发送请求 10.96.0.100:80"| NF["本机内核<br/>iptables / IPVS"]
    NF -->|"DNAT 192.168.1.2:8080"| P1["Pod 1 健康"]
    NF -.->|"已从 Endpoints 剔除"| P2["Pod 2 崩溃"]
    NF -->|"DNAT 192.168.1.4:8080"| P3["Pod 3 健康"]

    style P2 fill:#fadbd8,stroke:#e74c3c
    style DNS fill:#d6eaf8,stroke:#2980b9
```

1. Pod A 通过 DNS 解析 Service 名 → 拿到 ClusterIP
2. 请求发往 ClusterIP，被本机内核的 iptables/IPVS 规则拦截
3. 内核做 DNAT，从 Endpoints 列表中选一个健康 Pod 的真实 IP，转发过去
4. 崩溃的 Pod 已被 Endpoint Controller 踢出花名册，流量绝不会打到它

---

### 五、AI Infra 视角

1. **推理服务的 Readiness Probe**：大模型推理服务（vLLM / TGI）加载权重需要数分钟。必须配置 Readiness Probe（如 HTTP `/health`），在权重加载完毕前不让流量打入——否则用户会收到 503。Probe 通过后 Endpoint Controller 才会把 Pod 加入花名册。

2. **Headless Service + StatefulSet**：分布式训练（PyTorch DDP / DeepSpeed）需要 Worker 之间直接通信。使用 **Headless Service**（`clusterIP: None`），DNS 直接返回每个 Pod 的真实 IP，Worker 可以互相寻址。配合 [[StatefulSet]] 保证 Pod 名称稳定（`worker-0`、`worker-1`...）。

3. **EndpointSlice 监控**：万卡训练集群中 Pod 频繁上下线，应监控 EndpointSlice 的分发延迟（`endpoint_slice_controller_syncs_total`），避免控制面成为瓶颈。
