# kube-proxy 的内核转发路径

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [08 Kubernetes 服务与网络](../../CATALOG.md#unit-08) · 第 05 课

> **学习目标**　比较 iptables 和 IPVS 选择后端的方式。

<details>
<summary>本篇目录 · 5 节</summary>

- [01 · kube-proxy：根本不转发流量的"配置下发员"](#s01)
- [02 · iptables 模式：线性链表的灾难](#s02)
- [03 · IPVS 模式：O(1) 的降维打击](#s03)
- [04 · 三代演进全景](#s04)
- [05 · AI Infra 视角](#s05)

</details>

<a id="s01"></a>

## 01 · kube-proxy：根本不转发流量的"配置下发员"

### 初学者误区

以为 kube-proxy 像 [Nginx](../网络/LVS与Nginx.md) 一样，接收流量然后转发给 [Pod](Pod.md)。早期 K8s 的 **userspace 模式**确实如此——流量从内核态拷贝到用户态再发出去，性能极差，早已废弃。

### 底层真相

现在的 kube-proxy **完全不转发任何数据包**。

```mermaid
graph TB
    API["APIServer"] -->|"List-Watch<br/>Service / Endpoints 变化"| KP["kube-proxy<br/>(DaemonSet，每个 Node 一个)"]

    KP -->|"翻译成内核规则"| RULES["Linux 内核<br/>iptables 规则 或 IPVS Hash 表"]

    PKT["业务数据包<br/>目的: ClusterIP"] --> NF["网卡 → 内核 netfilter"]
    NF -->|"查规则 → DNAT"| POD["真实 Pod IP"]

    KP -.->|"kube-proxy 从不<br/>经手数据包"| PKT

    style KP fill:#d6eaf8,stroke:#2980b9
    style NF fill:#f9e79f,stroke:#f39c12
    linkStyle 4 stroke:red,stroke-dasharray:5
```

它以 [DaemonSet](DaemonSet.md) 的形式跑在每个 Node 上，唯一任务：
1. 通过 [List-Watch](Kube-APIServer%20与%20etcd.md) 监听 [Service](Service.md) 和 [Endpoints](Endpoints.md)（或 EndpointSlice）的变化
2. 将变化**翻译**成 Linux 内核的网络规则（写进内核）
3. 真正的业务数据包到了网卡后，是 **Linux 内核自己**看着规则完成 DNAT 路由的

> **一句话**：kube-proxy 是"立法者"，内核 netfilter 才是"执法者"。

---

<a id="s02"></a>

## 02 · iptables 模式：线性链表的灾难

### 机制

kube-proxy 将 [Service](Service.md) 的 VIP → 后端 Pod IP 映射写成一长串 **iptables DNAT 规则**。

```mermaid
graph LR
    subgraph iptables_chain ["iptables 规则链（线性遍历）"]
        direction TB
        R1["规则 1: SvcA → PodA-1<br/>概率 33%"]
        R2["规则 2: SvcA → PodA-2<br/>概率 50%（剩余）"]
        R3["规则 3: SvcA → PodA-3<br/>概率 100%（兜底）"]
        R4["规则 4: SvcB → PodB-1<br/>概率 50%"]
        R5["..."]
        RN["规则 N: SvcZ → PodZ-M<br/>（第 N 条）"]

        R1 --> R2 --> R3 --> R4 --> R5 --> RN
    end

    PKT["数据包进入"] --> R1
    RN --> DONE["匹配成功 → DNAT"]

    style R1 fill:#fadbd8,stroke:#e74c3c
    style RN fill:#fadbd8,stroke:#e74c3c
```

**DNAT 过程**：数据包访问 ClusterIP 时被 iptables 拦截。iptables 利用**统计学概率**（`--probability`）做随机选择——3 个后端则第一条 33%、第二条 50%（剩余的）、第三条 100% 兜底——将目的 IP 改写为某个真实 Pod IP。

### 致命缺陷

| 问题 | 说明 |
|------|------|
| **O(N) 线性匹配** | 规则是链表，内核必须从头到尾逐条遍历。1 万个 Service → 几十万条规则 → 每个包都要走完整条链 |
| **全量刷新** | 新增一条规则 → kube-proxy 必须**加锁并重写整个 iptables 表** → 大集群下延迟达**分钟级** |
| **CPU 空耗** | 即使没有业务流量，内核遍历规则链本身就消耗大量 CPU |
| **负载均衡粗糙** | 只能做概率轮询 / 随机，无法实现最少连接等高级策略 |

---

<a id="s03"></a>

## 03 · IPVS 模式：O(1) 的降维打击

### 出身名门

IPVS（IP Virtual Server）是 Linux 内核专为**高性能四层负载均衡**设计的模块——它就是 [LVS](../网络/LVS与Nginx.md) 的内核实现。

### 机制

kube-proxy 不再写几十万条 iptables，而是将 Service → Pod 映射写入 IPVS 的 **Hash 表**。

```mermaid
graph LR
    subgraph IPVS_Hash ["IPVS Hash 表（O(1) 查找）"]
        direction TB
        H["Hash(ClusterIP:Port)"]
        H --> B1["SvcA → [PodA-1, PodA-2, PodA-3]"]
        H --> B2["SvcB → [PodB-1, PodB-2]"]
        H --> B3["SvcZ → [PodZ-1, ..., PodZ-M]"]
    end

    PKT["数据包进入<br/>目的: ClusterIP:Port"] --> H
    B1 --> DNAT["命中 → DNAT → Pod IP"]

    style H fill:#d5f5e3,stroke:#27ae60
    style DNAT fill:#d5f5e3,stroke:#27ae60
```

**降维打击**：Hash 表查找时间复杂度 **O(1)**。无论 10 个 Service 还是 10 万个 Service，内核收到数据包后一次 Hash 计算就能定位到目标，**瞬间**完成 DNAT。

### 全面对比

| 维度 | iptables 模式 | IPVS 模式 |
|------|--------------|-----------|
| **数据结构** | 线性链表（规则链） | Hash 表 |
| **匹配复杂度** | **O(N)**——逐条遍历 | **O(1)**——一次哈希 |
| **规则更新** | 全量刷新（加锁重写整表） | **增量更新**（只改变动的条目） |
| **更新延迟** | 大集群达分钟级 | 毫秒级 |
| **负载均衡算法** | 概率轮询（极其粗糙） | rr / wrr / lc / wlc / dh / sh 等丰富算法 |
| **连接追踪** | 依赖 conntrack | 自带连接表 + conntrack |
| **适用规模** | < 1000 Service | **无上限**（万级 Service 轻松应对） |

---

<a id="s04"></a>

## 04 · 三代演进全景

```mermaid
graph TB
    subgraph Gen1 ["第一代：userspace（已废弃）"]
        U_KP["kube-proxy<br/>(用户态)"]
        U_PKT["数据包"] -->|"内核态 → 用户态"| U_KP
        U_KP -->|"用户态 → 内核态"| U_POD["Pod"]
        U_NOTE["两次上下文切换<br/>性能极差"]
    end

    subgraph Gen2 ["第二代：iptables（当前默认）"]
        I_KP["kube-proxy<br/>写规则"]
        I_NF["内核 netfilter<br/>iptables 规则链"]
        I_PKT["数据包"] --> I_NF
        I_NF -->|"DNAT (O(N))"| I_POD["Pod"]
        I_KP -.->|"配置"| I_NF
    end

    subgraph Gen3 ["第三代：IPVS（推荐）"]
        V_KP["kube-proxy<br/>写 Hash 表"]
        V_IPVS["内核 IPVS<br/>Hash 表"]
        V_PKT["数据包"] --> V_IPVS
        V_IPVS -->|"DNAT (O(1))"| V_POD["Pod"]
        V_KP -.->|"配置"| V_IPVS
    end

    style Gen1 fill:#fadbd8,stroke:#e74c3c
    style Gen2 fill:#f9e79f,stroke:#f39c12
    style Gen3 fill:#d5f5e3,stroke:#27ae60
```

| 代际 | 数据面 | kube-proxy 角色 | 性能 |
|------|--------|----------------|------|
| userspace | 用户态转发 | 亲自转发流量 | 极差（两次内核/用户态切换） |
| iptables | 内核态转发 | 写 iptables 规则 | 中等（O(N) 遍历 + 全量刷新） |
| **IPVS** | 内核态转发 | 写 IPVS Hash 表 | **极高**（O(1) 查找 + 增量更新） |

> **切换方法**：修改 kube-proxy 的 ConfigMap，将 `mode: ""` 改为 `mode: "ipvs"`，重启 kube-proxy DaemonSet 即可。节点需要加载 `ip_vs`、`ip_vs_rr`、`ip_vs_wrr`、`ip_vs_sh` 等内核模块。

---

<a id="s05"></a>

## 05 · AI Infra 视角

1. **万卡训练集群必选 IPVS**：字节、快手等万卡 AI 集群中 Service 数量动辄数千，iptables 模式下规则刷新延迟和 CPU 空耗完全不可接受。IPVS 的 O(1) 查找 + 增量更新是唯一选择。

2. **推理负载均衡算法**：iptables 的概率轮询无法感知后端 Pod 的实际负载。IPVS 的 **lc（最少连接）** 算法可以将推理请求分发给当前连接数最少的 Pod——对于处理时间差异大的大模型推理（长文本 vs 短文本），这比盲目轮询更合理。

3. **与 [LVS](../网络/LVS与Nginx.md) 的血缘**：kube-proxy IPVS 模式本质就是在每个 Node 上运行了一个迷你 LVS。ClusterIP = LVS 的 VIP，Pod = Real Server。04.07 学的 LVS 调度算法（rr / wrr / lc / wlc）在这里完全复用。

4. **conntrack 表溢出**：高并发推理场景下（数万 QPS），内核的 conntrack 连接追踪表可能被打满，导致丢包。需要调大 `nf_conntrack_max`（`sysctl -w net.netfilter.nf_conntrack_max=1048576`），并监控 `conntrack_entries` 指标。

---

[← 上一篇 · kube-proxy 与服务转发](kube-proxy.md) · [本单元目录](../../CATALOG.md#unit-08) · [下一篇 · CNI 与 Pod 网络配置 →](CNI.md)
