# Flannel 与 Calico 跨节点通信

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [08 Kubernetes 服务与网络](../../CATALOG.md#unit-08) · 第 07 课

> **学习目标**　画出封装转发和路由转发的数据包路径。

<details>
<summary>本篇目录 · 7 节</summary>

- [01 · CNI 接口规范](#s01)
- [02 · Flannel VXLAN 深度拆解](#s02)
- [03 · Calico 三种模式](#s03)
- [04 · Flannel vs Calico 全面对比](#s04)
- [05 · 数据包完整旅程（对比图）](#s05)
- [06 · AI 算力集群 CNI 选型](#s06)
- [07 · 底层内核机制补充](#s07)

</details>

> **思考题**　Flannel VXLAN 封包的完整链路是什么？Calico BGP 路由是怎么写进宿主机内核的？IPIP 模式和 VXLAN 有什么区别？跨子网场景怎么选？
>
> **前置知识**：本文是 [Ingress 与 CNI](../kubernetes/Ingress%20与%20CNI.md) 的深度延伸，聚焦数据面封包/路由的底层实现。建议先掌握 [kube-proxy 与内核转发](../kubernetes/kube-proxy%20与内核转发.md) 中 iptables / IPVS 的内核转发机制。

---

<a id="s01"></a>

## 01 · CNI 接口规范

### CNI 不是一个程序，是一个标准接口

CNI 全称 Container Network Interface，本质是一份 **JSON 配置 + 一组二进制插件**。K8s 自己不做网络，只定义了"你必须实现这些接口"的契约。

| 组成部分 | 说明 |
|----------|------|
| **JSON 配置文件** | 放在 `/etc/cni/net.d/`，声明使用哪个插件、子网 CIDR 等参数 |
| **二进制插件** | 放在 `/opt/cni/bin/`，kubelet 通过 exec 调用，参数通过 stdin + 环境变量传递 |
| **CNI 命令** | 只有 4 个动作：`ADD`（创建网络）、`DEL`（删除网络）、`CHECK`（健康检查）、`VERSION` |

### 调用链路

```mermaid
sequenceDiagram
    participant kubelet
    participant CRI as CRI (containerd)
    participant CNI as CNI Binary
    participant netns as Pod Network Namespace

    kubelet->>CRI: CreatePod (RunPodSandbox)
    CRI->>CRI: 创建 Pause 容器 + netns
    CRI->>CNI: exec ADD (stdin=JSON配置, env=CNI_CONTAINERID等)
    CNI->>netns: 1. 创建 veth pair
    CNI->>netns: 2. 分配 IP (IPAM)
    CNI->>netns: 3. 设置路由
    CNI->>netns: 4. 连接网桥 / 配置策略路由
    CNI-->>CRI: 返回 IP 分配结果 (JSON)
    CRI-->>kubelet: PodSandbox Ready
```

> **关键理解**：[Kubelet](../kubernetes/Kubelet.md) 调用 [CRI](../容器/CRI.md)（containerd），containerd 先创建 [Pause 容器](../../基础概念/Pause%20容器.md) 占住 [Namespace](../操作系统/Namespace.md)，再 exec 调用 CNI 插件配置网络。CNI 插件的职责就是：**创建 veth pair -> 分配 IP -> 设置路由 -> 连接网桥**。

### 典型 CNI 配置文件

```json
{
  "cniVersion": "0.3.1",
  "name": "cbr0",
  "type": "flannel",
  "delegate": {
    "hairpinMode": true,
    "isDefaultGateway": true
  }
}
```

`type` 字段决定 kubelet 去 `/opt/cni/bin/` 里找哪个二进制。Flannel 的二进制叫 `flannel`，Calico 的叫 `calico`。

---

<a id="s02"></a>

## 02 · Flannel VXLAN 深度拆解

### 架构总览

```mermaid
graph LR
    subgraph Node1 ["Node-1 (10.0.1.10)"]
        PA["Pod A<br/>10.244.1.5"] -->|veth| BR1["cni0 网桥<br/>10.244.1.1"]
        BR1 --> VTEP1["flannel.1<br/>(VTEP 设备)<br/>MAC: aa:bb:cc:11"]
        VTEP1 --> ETH1["eth0<br/>10.0.1.10"]
    end

    ETH1 -->|"UDP:4789<br/>VXLAN 隧道"| ETH2

    subgraph Node2 ["Node-2 (10.0.1.20)"]
        ETH2["eth0<br/>10.0.1.20"] --> VTEP2["flannel.1<br/>(VTEP 设备)<br/>MAC: aa:bb:cc:22"]
        VTEP2 --> BR2["cni0 网桥<br/>10.244.2.1"]
        BR2 -->|veth| PB["Pod B<br/>10.244.2.8"]
    end

    style VTEP1 fill:#fadbd8,stroke:#e74c3c
    style VTEP2 fill:#fadbd8,stroke:#e74c3c
    style BR1 fill:#d6eaf8,stroke:#2980b9
    style BR2 fill:#d6eaf8,stroke:#2980b9
```

**链路**：Pod A -> veth -> cni0 bridge -> flannel.1 (VTEP) -> UDP 封包 -> 物理网络 -> 对端 VTEP -> cni0 -> veth -> Pod B

### VXLAN 封包结构

```
+-----------------+-----------+---------------+-------------------+-----------------+-----------+---------+
| Outer Ethernet  | Outer IP  | Outer UDP     | VXLAN Header      | Inner Ethernet  | Inner IP  | Payload |
| (14B)           | (20B)     | dst:4789 (8B) | VNI=1 (8B)       | (14B)           | (20B)     |         |
+-----------------+-----------+---------------+-------------------+-----------------+-----------+---------+
|<------------- 50 字节额外开销 ------------->|<---------- 原始 Pod 数据包 --------->|
```

- **Outer Ethernet**：源 MAC = Node-1 网卡，目的 MAC = 下一跳网关
- **Outer IP**：源 = Node-1 IP (10.0.1.10)，目的 = Node-2 IP (10.0.1.20)
- **Outer UDP**：目的端口 4789（VXLAN 标准端口）
- **VXLAN Header**：VNI（VXLAN Network Identifier）标识隧道
- **Inner Ethernet + IP**：Pod A -> Pod B 的原始数据包，完整保留

### FDB + ARP 表：flannel 如何知道对端在哪

VXLAN 封包的核心问题：**Pod B 的 IP (10.244.2.8) 对应哪个 Node 的 VTEP？** flannel 通过两张表解决：

| 表 | 作用 | 示例 |
|----|------|------|
| **ARP 表** | Pod 子网 -> 对端 VTEP MAC | `10.244.2.0 -> aa:bb:cc:22` |
| **FDB 表** | VTEP MAC -> 对端 Node IP | `aa:bb:cc:22 -> 10.0.1.20 dev flannel.1` |

```bash
# 查看 FDB 表（flannel 自动维护）
bridge fdb show dev flannel.1
# aa:bb:cc:22 dst 10.0.1.20 self permanent

# 查看 ARP 表
ip neigh show dev flannel.1
# 10.244.2.0 lladdr aa:bb:cc:22 PERMANENT
```

**flanneld 守护进程**通过监听 K8s API（Node 事件）自动学习：哪个 Node 分了哪个子网、VTEP MAC 是什么、Node IP 是什么，然后写入 FDB 和 ARP 表。

### flanneld 守护进程职责

```mermaid
graph TB
    API["K8s APIServer"] -->|"Watch Node 事件"| FD["flanneld<br/>(DaemonSet)"]
    FD -->|"子网分配"| IPAM["IPAM:<br/>Node-1 → 10.244.1.0/24<br/>Node-2 → 10.244.2.0/24"]
    FD -->|"维护 FDB 表"| FDB["bridge fdb<br/>aa:bb:cc:22 → 10.0.1.20"]
    FD -->|"维护 ARP 表"| ARP["ip neigh<br/>10.244.2.0 → aa:bb:cc:22"]
    FD -->|"维护路由表"| RT["ip route<br/>10.244.2.0/24 → flannel.1"]

    style FD fill:#d6eaf8,stroke:#2980b9
```

### 性能开销分析

| 开销来源 | 影响 | 量化 |
|----------|------|------|
| **额外头部** | 每个包多 50 字节 → MTU 从 1500 缩小到 1450 | 小包场景带宽浪费 ~3.3% |
| **CPU 封包** | VTEP 设备执行 VXLAN 封装，消耗 CPU 周期 | 高吞吐时 CPU 占用增加 10-15% |
| **CPU 解包** | 对端 VTEP 执行 VXLAN 解封装 | 同上 |
| **吞吐折损** | 封包 + 解包 + MTU 缩小综合影响 | **20-30% 吞吐下降** |
| **延迟增加** | 封包/解包路径加长 | 单程增加 ~50-100us |

---

<a id="s03"></a>

## 03 · Calico 三种模式

Calico 的核心思想：**把每台 Node 变成一台路由器**，用标准的 BGP 协议交换路由信息，数据包直接按路由表转发，无需封包。

### BGP 全互联（Full Mesh）

```mermaid
graph TB
    subgraph Node1 ["Node-1 (192.168.1.101)"]
        P1["Pod 10.244.1.5"] -->|veth| K1["内核路由表"]
        B1["BIRD<br/>(BGP daemon)"]
    end
    subgraph Node2 ["Node-2 (192.168.1.102)"]
        K2["内核路由表"] -->|veth| P2["Pod 10.244.2.8"]
        B2["BIRD<br/>(BGP daemon)"]
    end
    subgraph Node3 ["Node-3 (192.168.1.103)"]
        K3["内核路由表"]
        B3["BIRD<br/>(BGP daemon)"]
    end

    B1 <-->|"BGP Peer"| B2
    B1 <-->|"BGP Peer"| B3
    B2 <-->|"BGP Peer"| B3

    K1 -->|"10.244.2.0/24<br/>via 192.168.1.102<br/>dev eth0"| K2

    style B1 fill:#d5f5e3,stroke:#27ae60
    style B2 fill:#d5f5e3,stroke:#27ae60
    style B3 fill:#d5f5e3,stroke:#27ae60
```

**工作原理**：
1. 每个 Node 运行 **BIRD**（BGP daemon），是 Calico 的路由代理
2. BIRD 通过 BGP 协议将本 Node 的 Pod CIDR 路由广播给所有其他 Node
3. 收到广播的 Node 将路由写入 **Linux 内核路由表**

**路由表示例**（在 Node-1 上）：
```bash
ip route show
# 10.244.1.0/24 dev cali-xxx  scope link    # 本机 Pod 子网
# 10.244.2.0/24 via 192.168.1.102 dev eth0  # Node-2 的 Pod 子网（BGP 学来的）
# 10.244.3.0/24 via 192.168.1.103 dev eth0  # Node-3 的 Pod 子网（BGP 学来的）
```

> **零封包**：数据包从 Pod A 出来后，内核查路由表直接发给对端 Node 的 eth0，**没有任何额外头部**。这就是 Calico 性能接近物理网络的秘密。

**Full Mesh 限制**：每个 Node 和其他所有 Node 建 BGP 会话，会话数 = **N*(N-1)/2 = O(N^2)**。100 个节点 = 4950 个 BGP 会话，500 个节点 = 124,750 个会话 —— **BGP 会话数爆炸**。

### BGP Route Reflector（大集群方案）

```mermaid
graph TB
    RR1["Route Reflector 1<br/>(专用节点)"]
    RR2["Route Reflector 2<br/>(专用节点)"]

    N1["Node-1<br/>BIRD"] -->|BGP| RR1
    N2["Node-2<br/>BIRD"] -->|BGP| RR1
    N3["Node-3<br/>BIRD"] -->|BGP| RR1
    N4["Node-N<br/>BIRD"] -->|BGP| RR1

    N1 -->|BGP| RR2
    N2 -->|BGP| RR2
    N3 -->|BGP| RR2
    N4 -->|BGP| RR2

    RR1 <-->|"iBGP Full Mesh<br/>(仅 RR 之间)"| RR2

    style RR1 fill:#f9e79f,stroke:#f39c12
    style RR2 fill:#f9e79f,stroke:#f39c12
```

| 维度 | Full Mesh | Route Reflector |
|------|-----------|-----------------|
| **BGP 会话数** | O(N^2) | **O(N)** |
| **100 节点** | 4,950 个会话 | ~200 个会话（每 Node 2 个到 RR） |
| **500 节点** | 124,750 个会话 | ~1,000 个会话 |
| **部署方式** | 默认，无需额外配置 | 需指定 2-3 台 RR 节点 |
| **故障影响** | 单 Node 挂只影响自己 | RR 挂需切换到备用 RR |

**实践**：大集群（>100 节点）必须部署 Route Reflector。通常选 2-3 台稳定的 Node 作为 RR，所有其他 Node 只和 RR 建 BGP 会话。RR 负责将路由反射给所有 Client。

### IPIP 模式（跨子网兜底）

**痛点**：BGP 直接路由要求两个 Node **在同一个二层网络**（同子网），内核才能直接通过 MAC 地址投递。如果 Node-1 在 `192.168.1.0/24`，Node-2 在 `172.16.1.0/24`（跨子网），**BGP 路由直连不通**——中间路由器不认识 Pod IP，会丢包。

**IPIP 封包**：在原始 IP 包外面再套一层 IP 头：

```
+-------------+-----------+---------+
| Outer IP    | Inner IP  | Payload |
| Src: Node-1 | Src: PodA |         |
| Dst: Node-2 | Dst: PodB |         |
| (20B 开销)  |           |         |
+-------------+-----------+---------+
```

对比 VXLAN 的 50 字节，IPIP **只有 20 字节额外开销**（只加一层 IP 头，没有 Ethernet + UDP + VXLAN Header）。

**Calico CrossSubnet 模式**（最佳实践）：

```mermaid
graph TB
    subgraph Subnet1 ["子网 192.168.1.0/24"]
        N1["Node-1"] <-->|"BGP 直连<br/>(零开销)"| N2["Node-2"]
    end

    subgraph Subnet2 ["子网 172.16.1.0/24"]
        N3["Node-3"] <-->|"BGP 直连<br/>(零开销)"| N4["Node-4"]
    end

    N1 <-->|"IPIP 隧道<br/>(20B 开销)<br/>自动切换"| N3
    N2 <-->|"IPIP 隧道"| N4

    style Subnet1 fill:#d5f5e3,stroke:#27ae60
    style Subnet2 fill:#d5f5e3,stroke:#27ae60
```

- **同子网**：自动使用 BGP 直连（零封包开销）
- **跨子网**：自动切换 IPIP 封包（仅 20 字节开销）
- 配置：`ipipMode: CrossSubnet`

### 封包开销对比

| 模式 | 额外头部 | 封包结构 | MTU 影响 | 性能损耗 |
|------|----------|----------|----------|----------|
| **Calico BGP 直连** | **0 字节** | 原始 IP 包直接转发 | 无影响 | **~0%** |
| **Calico IPIP** | **20 字节** | `[Outer IP][Inner IP][Payload]` | 1500 -> 1480 | **~5-10%** |
| **Flannel VXLAN** | **50 字节** | `[Outer ETH][Outer IP][UDP][VXLAN][Inner ETH][Inner IP][Payload]` | 1500 -> 1450 | **~20-30%** |

---

<a id="s04"></a>

## 04 · Flannel vs Calico 全面对比

| 维度 | Flannel (VXLAN) | Calico (BGP/IPIP) |
|------|-----------------|-------------------|
| **转发机制** | Overlay 隧道（VXLAN 封包/解包） | Underlay 路由（BGP 广播） / IPIP 兜底 |
| **封包开销** | 50 字节（ETH+IP+UDP+VXLAN） | 0 字节（BGP 直连）/ 20 字节（IPIP） |
| **性能损耗** | 20-30% 吞吐折损 | BGP 直连 ~0% / IPIP ~5-10% |
| **Network Policy** | **不支持** | **原生支持**（基于 iptables/[eBPF](../操作系统/eBPF.md)） |
| **大集群支持** | flanneld 压力大但可用 | Route Reflector 方案成熟 |
| **跨子网** | 天然支持（UDP 隧道穿越一切） | BGP 直连不通，需切 IPIP/CrossSubnet |
| **运维复杂度** | 低（开箱即用） | 中（需理解 BGP、可能需配 RR） |
| **IPAM** | etcd / K8s API 分配子网 | Calico IPAM（支持 IP 池、Per-NS 分配） |
| **路由学习** | flanneld 监听 API 写 FDB/ARP | BIRD BGP daemon 标准协议交换 |
| **适用场景** | 小集群 / 测试 / 网络环境复杂 | **生产 / AI 算力 / 高性能需求** |

---

<a id="s05"></a>

## 05 · 数据包完整旅程（对比图）

### Flannel VXLAN 链路

```mermaid
sequenceDiagram
    participant PA as Pod A (10.244.1.5)
    participant V1 as veth pair
    participant CB1 as cni0 网桥
    participant VT1 as flannel.1 VTEP
    participant E1 as Node-1 eth0
    participant NET as 物理网络
    participant E2 as Node-2 eth0
    participant VT2 as flannel.1 VTEP
    participant CB2 as cni0 网桥
    participant V2 as veth pair
    participant PB as Pod B (10.244.2.8)

    PA->>V1: 原始包 (src:10.244.1.5 dst:10.244.2.8)
    V1->>CB1: 进入 cni0 网桥
    CB1->>VT1: 路由表: 10.244.2.0/24 -> flannel.1
    VT1->>VT1: VXLAN 封包 (查 FDB/ARP)
    VT1->>E1: 封包后: [NodeIP][UDP:4789][VXLAN][原始包]
    E1->>NET: 物理网络传输 (对端 Node IP)
    NET->>E2: 到达 Node-2
    E2->>VT2: UDP:4789 -> flannel.1 设备
    VT2->>VT2: VXLAN 解包 -> 还原原始包
    VT2->>CB2: 进入 cni0 网桥
    CB2->>V2: 查本地路由转发
    V2->>PB: 到达 Pod B
```

### Calico BGP 链路

```mermaid
sequenceDiagram
    participant PA as Pod A (10.244.1.5)
    participant V1 as veth pair (cali-xxx)
    participant K1 as Node-1 内核路由表
    participant E1 as Node-1 eth0
    participant NET as 物理网络
    participant E2 as Node-2 eth0
    participant K2 as Node-2 内核路由表
    participant V2 as veth pair (cali-yyy)
    participant PB as Pod B (10.244.2.8)

    PA->>V1: 原始包 (src:10.244.1.5 dst:10.244.2.8)
    V1->>K1: 进入内核协议栈
    K1->>K1: 查路由: 10.244.2.0/24 via 192.168.1.102
    K1->>E1: 直接转发 (无封包!)
    E1->>NET: 物理网络传输
    NET->>E2: 到达 Node-2
    E2->>K2: 进入内核协议栈
    K2->>K2: 查路由: 10.244.2.8 -> cali-yyy
    K2->>V2: 路由到 veth
    V2->>PB: 到达 Pod B
```

> **关键差异**：Flannel 链路经过 cni0 网桥 + VTEP 封包/解包（**12 步**），Calico BGP 链路直接走内核路由表转发（**9 步，无封包**）。这就是为什么 Calico 性能碾压 Flannel。

---

<a id="s06"></a>

## 06 · AI 算力集群 CNI 选型

| 场景 | 推荐方案 | 原因 |
|------|----------|------|
| **分布式训练（NCCL AllReduce）** | Calico BGP 或 Cilium | 训练通信（梯度同步）对延迟和带宽极其敏感，20-30% 的封包折损 = 训练时间增加 20-30%，**完全不可接受** |
| **推理服务** | Calico CrossSubnet | 最务实：同子网 BGP 零开销，跨子网 IPIP 仅 20B 开销，兼顾性能与兼容性 |
| **万卡集群** | CNI 只管控制面 | 数据面走 **RDMA / GPUDirect RDMA**，绕过 CPU 和内核协议栈，详见 [RDMA与RoCEv2](RDMA与RoCEv2.md) |
| **多租户隔离** | Calico + Network Policy | 原生支持 NetworkPolicy，基于 [eBPF](../操作系统/eBPF.md) 实现 Pod 级别网络隔离 |

### 万卡集群的网络分层

```mermaid
graph TB
    subgraph Control ["控制面网络 (CNI 管)"]
        API["K8s API / etcd 通信"]
        DNS["CoreDNS / Service 发现"]
        MON["Prometheus / 监控采集"]
    end

    subgraph Data ["数据面网络 (RDMA / GPUDirect)"]
        NCCL["NCCL AllReduce<br/>梯度同步"]
        PS["Parameter Server<br/>参数更新"]
        CKPT["Checkpoint 存储"]
    end

    CNI["Calico BGP<br/>(控制面 CNI)"] --> Control
    RDMA["RDMA / RoCEv2<br/>(专用高速网络)"] --> Data

    style Control fill:#d6eaf8,stroke:#2980b9
    style Data fill:#f9e79f,stroke:#f39c12
```

> **核心认知**：在真正的万卡 AI 集群中，CNI 只是"管家"——负责 K8s 控制面通信、Service 发现、监控采集等。真正的训练数据传输走独立的 RDMA 网络（100Gbps+ InfiniBand 或 RoCEv2），完全绕过内核协议栈和 CNI。详见 [RDMA与RoCEv2](RDMA与RoCEv2.md)。

---

<a id="s07"></a>

## 07 · 底层内核机制补充

### veth pair 与 [Namespace](../操作系统/Namespace.md)

每个 Pod 的网络 namespace 通过 veth pair 与宿主机连接。veth pair 是一对虚拟网卡：一端在 Pod 的 netns 里（`eth0`），另一端在宿主机上（Flannel: 接到 `cni0` 网桥；Calico: 命名为 `cali-xxx`，不接网桥，直接参与路由）。

### Calico 为什么不用网桥

Flannel 用 `cni0` Linux Bridge 做本机 Pod 间转发，Calico 则完全不用网桥——**每个 veth 端点直接配一条 /32 路由**：

```bash
# Calico 的路由（Node 上）
ip route show
# 10.244.1.5 dev cali-abcd1234 scope link   # 直接路由到 Pod A 的 veth
# 10.244.1.8 dev cali-efgh5678 scope link   # 直接路由到 Pod B 的 veth
```

这意味着即使同一台机器上的 Pod 间通信，也走内核路由表——更统一、更可控，且方便 Network Policy 在路由层做拦截。

### eBPF 加持：Cilium 的进化

Cilium 用 [eBPF](../操作系统/eBPF.md) 程序替代 iptables 做包过滤和路由，绕过了 netfilter 框架。在 Calico 的基础上进一步降低延迟，同时提供 L7 可观测性（HTTP/gRPC 级别的流量监控）。Calico 自身也在引入 eBPF 数据面作为可选模式。

---

[← 上一篇 · CNI 与 Pod 网络配置](../kubernetes/CNI.md) · [本单元目录](../../CATALOG.md#unit-08) · [下一篇 · Ingress 与 HTTP 入口路由 →](../kubernetes/Ingress.md)
