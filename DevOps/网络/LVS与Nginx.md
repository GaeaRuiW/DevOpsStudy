# LVS 四层转发与 Nginx 七层代理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [04 网络协议与流量转发](../../CATALOG.md#unit-04) · 第 07 课

> **学习目标**　按转发所需的信息，判断请求应该在哪一层分流。

<details>
<summary>本篇目录 · 5 节</summary>

- [01 · 核心概念：四层 vs 七层](#s01)
- [02 · LVS（Linux Virtual Server）—— 内核态的四层转发引擎](#s02)
- [03 · Nginx —— 用户态的七层调度引擎](#s03)
- [04 · 生产架构：LVS + Nginx 两级联动](#s04)
- [05 · AI Infra 视角](#s05)

</details>

<a id="s01"></a>

## 01 · 核心概念：四层 vs 七层

负载均衡的"层"指的是 OSI 模型的层级：

| 维度 | 四层负载均衡（L4） | 七层负载均衡（L7） |
|------|-------------------|-------------------|
| **工作层级** | 传输层（[TCP](tcp.md)/[UDP](udp.md)） | 应用层（HTTP/gRPC） |
| **决策依据** | 源/目的 IP + 端口（四元组） | URL 路径、Header、Cookie、请求内容 |
| **是否解析内容** | 不解析，只转发数据包 | 完整解析 HTTP 请求 |
| **性能** | 极高（内核态转发，百万级并发） | 较高（用户态处理，十万级并发） |
| **灵活性** | 低（无法按内容路由） | 高（灰度发布、A/B 测试、路径路由） |
| **典型代表** | **LVS**、云厂商 NLB | **Nginx**、Envoy、HAProxy、云厂商 ALB |

> **一句话总结**：L4 像高速公路收费站——只看车牌号（IP:Port）就放行；L7 像机场安检——要打开行李（HTTP 请求）检查才能分流。

<a id="s02"></a>

## 02 · LVS（Linux Virtual Server）—— 内核态的四层转发引擎

LVS 工作在 Linux 内核的 Netfilter 框架中（和 iptables 同级），数据包在内核态直接转发，**不经过用户态**，所以性能极高。

### LVS 的三种转发模式

```mermaid
graph TB
    Client["客户端"] -->|"请求"| VIP["VIP<br/>(虚拟 IP)"]

    subgraph NAT_Mode ["NAT 模式"]
        direction LR
        LVS_N["LVS Director"]
        RS_N1["Real Server 1"]
        RS_N2["Real Server 2"]
        LVS_N -->|"改写目的 IP"| RS_N1
        LVS_N -->|"改写目的 IP"| RS_N2
        RS_N1 -->|"响应必须回 LVS"| LVS_N
    end

    subgraph DR_Mode ["DR 模式（最常用）"]
        direction LR
        LVS_D["LVS Director"]
        RS_D1["Real Server 1"]
        RS_D2["Real Server 2"]
        LVS_D -->|"改写目的 MAC"| RS_D1
        LVS_D -->|"改写目的 MAC"| RS_D2
        RS_D1 -->|"直接回客户端"| Client2["客户端"]
    end

    subgraph TUN_Mode ["TUN 模式"]
        direction LR
        LVS_T["LVS Director"]
        RS_T1["Real Server 1<br/>(可跨机房)"]
        LVS_T -->|"IP 隧道封装"| RS_T1
        RS_T1 -->|"直接回客户端"| Client3["客户端"]
    end
```

| 模式 | 原理 | 响应路径 | 限制 | 适用场景 |
|------|------|---------|------|---------|
| **NAT** | LVS 改写目的 IP 为后端 RS | 响应必须经过 LVS（双向流量） | LVS 是瓶颈（带宽/CPU） | 小规模、后端在内网 |
| **DR**（最常用） | LVS 只改写目的 MAC 地址 | RS **直接回客户端**（不经 LVS） | RS 必须和 LVS 同网段 | 大流量生产环境 |
| **TUN** | LVS 用 IP 隧道封装原始包 | RS 直接回客户端 | RS 需支持 IP 隧道解封装 | 跨机房/跨地域调度 |

> **DR 模式的精髓**：LVS 只处理入站小请求（几百字节），出站大响应（HTML/模型推理结果）由 RS 直接回给客户端。LVS 的带宽压力降低 10~100 倍。

### LVS 调度算法

| 算法 | 说明 |
|------|------|
| **rr**（轮询） | 依次分配，最简单 |
| **wrr**（加权轮询） | 按权重比例分配，性能强的机器多分 |
| **lc**（最少连接） | 谁的活跃连接数最少，请求就分给谁 |
| **wlc**（加权最少连接） | 综合权重和连接数，**LVS 默认算法** |

### 高可用：Keepalived + VIP 漂移

LVS Director 本身是单点。生产环境用 **Keepalived** 实现主备热切换：
- 两台 LVS 通过 VRRP 协议竞选，Master 持有 VIP（虚拟 IP）。
- Master 宕机后，Backup 在秒级接管 VIP，客户端无感知。
- Keepalived 同时负责对后端 RS 做健康检查，自动摘除故障节点。

<a id="s03"></a>

## 03 · Nginx —— 用户态的七层调度引擎

### Nginx 架构：Master-Worker 模型

```mermaid
graph TB
    subgraph Nginx_Arch ["Nginx 进程模型"]
        Master["Master 进程<br/>(读取配置、管理 Worker)"]
        W1["Worker 1<br/>(epoll 事件循环)"]
        W2["Worker 2<br/>(epoll 事件循环)"]
        W3["Worker N<br/>(epoll 事件循环)"]
        Master --> W1
        Master --> W2
        Master --> W3
    end

    Client1["客户端请求"] --> W1
    Client2["客户端请求"] --> W2
    Client3["客户端请求"] --> W3
```

- **Master 进程**：读取/验证配置、管理 Worker 生命周期、接收信号（`SIGHUP` 热加载、`SIGTERM` 优雅退出）。
- **Worker 进程**：真正处理请求。每个 Worker 是单线程，通过 **epoll**（详见 [IO模型](../操作系统/IO模型.md)）驱动事件循环，一个 Worker 就能并发处理数万连接。Worker 数量通常等于 CPU 核心数。
- **为什么高性能**：单线程 + epoll 事件驱动 = 无锁竞争、无上下文切换开销、无线程创建销毁成本。这和 Redis 高性能的原因如出一辙。

### Nginx 的两种角色

**反向代理（Reverse Proxy）**：
客户端不知道后端真实服务器的存在，只和 Nginx 通信。Nginx 代替客户端向后端发起请求，拿到响应后转交给客户端。

**正向代理（Forward Proxy）**：
客户端主动配置代理，通过代理访问目标服务器（如翻墙的 VPN、企业出口代理）。服务器不知道真实客户端是谁。

> **区别**：反向代理**隐藏服务器**（客户端不知道后端是谁），正向代理**隐藏客户端**（服务器不知道用户是谁）。

### Nginx 负载均衡算法

```nginx
upstream ai_inference {
    # 加权轮询（默认）
    server vllm-1:8080 weight=3;   # GPU A100，权重高
    server vllm-2:8080 weight=1;   # GPU T4，权重低

    # 其他可选算法：
    # least_conn;          # 最少连接
    # ip_hash;             # 按客户端 IP 哈希（会话保持）
    # hash $request_uri;   # 按 URL 哈希（缓存友好）
}
```

| 算法 | 说明 | 适用场景 |
|------|------|---------|
| **round-robin** | 默认轮询，支持 weight 加权 | 通用 |
| **least_conn** | 分配给活跃连接最少的后端 | 长连接场景（WebSocket、gRPC Streaming） |
| **ip_hash** | 按客户端 IP 哈希到固定后端 | 需要会话保持（Session Sticky） |
| **consistent hash** | 一致性哈希（`hash $key consistent`） | 缓存集群（减少缓存失效） |

<a id="s04"></a>

## 04 · 生产架构：LVS + Nginx 两级联动

```mermaid
graph LR
    Client["客户端"] --> LVS["LVS (L4)<br/>DR 模式<br/>百万级并发"]
    LVS --> N1["Nginx 1 (L7)<br/>路径路由 + SSL 终结"]
    LVS --> N2["Nginx 2 (L7)<br/>路径路由 + SSL 终结"]
    N1 --> V1["vLLM Pod 1"]
    N1 --> V2["vLLM Pod 2"]
    N2 --> V1
    N2 --> V2
```

- **第一层 LVS（L4）**：海量连接入口，DR 模式在内核态高速转发，单机扛百万并发。Keepalived 保证高可用。
- **第二层 Nginx（L7）**：按 URL 路径路由到不同的 AI 服务（`/v1/chat` → vLLM、`/v1/embeddings` → 向量服务），执行 SSL 终结、限流、鉴权。

> **K8s 中的映射**：K8s 的 [Service](../kubernetes/Service.md)（ClusterIP / NodePort）本质是 iptables / IPVS 规则（详见 [kube-proxy 与内核转发](../kubernetes/kube-proxy%20与内核转发.md)），类似 L4 负载均衡；[Ingress](../kubernetes/Ingress.md) Controller（如 ingress-nginx）本质就是一个 Nginx Pod，提供 L7 路由（详见 [Ingress 与 CNI](../kubernetes/Ingress%20与%20CNI.md)）。

<a id="s05"></a>

## 05 · AI Infra 视角

1. **推理网关选型**：面向外部的 AI API 网关推荐 Nginx / Envoy 做 L7 路由 + gRPC 代理（详见 [HTTP 的三次进化](HTTP%20的三次进化.md)）。流式推理响应（SSE / gRPC Streaming）是典型的长连接场景，负载均衡算法应选 `least_conn` 而非默认的 round-robin，否则会出现热点倾斜。
2. **GPU 节点流量隔离**：GPU 机器昂贵，推理流量应通过 Nginx 的 `upstream` 权重精确控制分配比例。A100 节点 `weight=4`，T4 节点 `weight=1`，避免廉价卡被打满而高端卡闲置。
3. **K8s 集群内负载均衡**：kube-proxy 默认用 iptables 做 L4 转发，大规模集群（>1000 Service）应切换为 **IPVS 模式**——本质就是内核态的 LVS，支持更多调度算法，规则更新从 O(N) 降为 O(1)。

---

[← 上一篇 · HTTP/1.1、HTTP/2 与 HTTP/3](HTTP%20的三次进化.md) · [本单元目录](../../CATALOG.md#unit-04) · [下一篇 · RDMA 与 RoCEv2 网络 →](RDMA与RoCEv2.md)
