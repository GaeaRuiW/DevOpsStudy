# RDMA 与 RoCEv2 网络

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [04 网络协议与流量转发](../../CATALOG.md#unit-04) · 第 08 课

> **学习目标**　多机训练时，RDMA 怎样减少数据路径中的 CPU 参与？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · TCP/IP 的性能天花板](#s01)
- [02 · RDMA 核心原理](#s02)
- [03 · RDMA 三大传输层](#s03)
- [04 · GPUDirect RDMA —— GPU 直连网络](#s04)
- [05 · AI 算力集群网络架构](#s05)
- [06 · K8s 中使用 RDMA](#s06)
- [07 · RDMA 运维与排障速查](#s07)
- [08 · 延伸阅读与关联](#s08)

</details>

> **思考题**　为什么 AI 分布式训练需要 RDMA？TCP/IP 协议栈的瓶颈在哪？InfiniBand 和 RoCEv2 有什么区别？GPUDirect RDMA 是怎么让 GPU 直接收发网络数据的？
>
> **延伸阅读**　RDMA 是 AI 算力集群的网络底座，与 [CNI 选型](CNI底层原理.md)、[K8s 网络架构](../kubernetes/Ingress%20与%20CNI.md) 互补。在 K8s 中通过 [Device Plugin](../kubernetes/Device%20Plugin.md) 暴露 RDMA 设备给 Pod。与 [IO模型](../操作系统/IO模型.md) 中的异步 IO 思想一脉相承，可结合 [eBPF](../操作系统/eBPF.md) 进行 RDMA 流量观测。

---

<a id="s01"></a>

## 01 · TCP/IP 的性能天花板

### 传统网络数据路径

一个普通的 `send()` 调用，数据要走过以下所有环节：

```
App Buffer → syscall → Kernel TCP/IP Stack → Socket Buffer → NIC Driver → NIC → Wire
```

每一步都有显著开销：

| 环节 | 开销来源 | 说明 |
|------|---------|------|
| **系统调用** | 用户态 ↔ 内核态上下文切换 | 每次 `send()`/`recv()` 都要陷入内核，详见 [用户态内核态](../操作系统/用户态内核态.md) |
| **协议栈处理** | 校验和计算、分段/重组、拥塞控制 | TCP 的可靠性代价，详见 [滑动窗口与拥塞控制](滑动窗口与拥塞控制.md) |
| **内存拷贝** | 用户态 buffer → 内核 socket buffer → DMA buffer | 至少 **2-3 次**内存拷贝，带宽被内存总线瓶颈限制 |
| **中断处理** | 每个包触发硬中断 + 软中断 | 高吞吐场景下 CPU 被中断风暴淹没 |
| **锁竞争** | 内核协议栈的全局/per-socket 锁 | 多核场景下锁竞争成为热点 |

### 数据路径 Mermaid 图

```mermaid
graph TD
    A[应用程序 Buffer] -->|"① syscall<br/>用户态→内核态切换"| B[内核 Socket Buffer]
    B -->|"② 协议栈处理<br/>TCP 分段/校验和/拥塞控制"| C[内核 TCP/IP Stack]
    C -->|"③ 内存拷贝<br/>socket buffer → DMA buffer"| D[NIC 驱动]
    D -->|"④ DMA 传输"| E[网卡 NIC]
    E -->|"⑤ 线缆传输"| F[远端 NIC]

    style A fill:#4CAF50,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#2196F3,color:#fff

    linkStyle 0 stroke:#f00,stroke-width:2px
    linkStyle 1 stroke:#f00,stroke-width:2px
    linkStyle 2 stroke:#f00,stroke-width:2px
```

> **橙色部分**全都是瓶颈：内核参与的每一层都在消耗 CPU 和增加延迟。

### 性能数据对比

| 指标 | TCP/IP | RDMA | 差距 |
|------|--------|------|------|
| **端到端延迟** | ~50 μs | ~1-2 μs | **25-50x** |
| **吞吐上限** | ~40 Gbps (单流) | 400 Gbps (线速) | **10x** |
| **CPU 占用** | 高（每 GB 数据消耗 ~1 core） | 近零 | 释放 CPU 给计算任务 |
| **内存拷贝次数** | 2-3 次 | **0 次** | 零拷贝 |

---

<a id="s02"></a>

## 02 · RDMA 核心原理

### 一句话定义

**RDMA = Remote Direct Memory Access**：远端机器的网卡（RNIC）可以**直接读写本机应用内存**，完全绕过 CPU 和内核。

### 三大核心特性

| 特性 | 英文 | 含义 | 效果 |
|------|------|------|------|
| **零拷贝** | Zero-Copy | 数据从 NIC 直接 DMA 到应用注册的内存区域，不经过任何内核 buffer | 消除 2-3 次内存拷贝 |
| **内核旁路** | Kernel Bypass | 用户态应用通过 `verbs API` 直接向 RNIC 下发指令，无需 syscall | 消除上下文切换开销，参见 [用户态内核态](../操作系统/用户态内核态.md) |
| **CPU 卸载** | CPU Offload | 传输协议（可靠传输、重传、流控）全部在 RNIC 硬件上完成 | CPU 完全解放给计算任务 |

### RDMA 数据路径

```mermaid
graph LR
    subgraph "节点 A"
        A1[应用内存<br/>Memory Region] <-->|"用户态 verbs API<br/>无 syscall"| A2[RNIC / HCA<br/>硬件协议处理]
    end

    A2 <-->|"网络传输<br/>IB / RoCE / iWARP"| B2

    subgraph "节点 B"
        B2[RNIC / HCA<br/>硬件协议处理] <-->|"DMA 直达<br/>零拷贝"| B1[应用内存<br/>Memory Region]
    end

    style A1 fill:#4CAF50,color:#fff
    style B1 fill:#4CAF50,color:#fff
    style A2 fill:#2196F3,color:#fff
    style B2 fill:#2196F3,color:#fff
```

> **关键点**：整条路径中**没有内核参与**。应用通过 `libibverbs` 在用户态直接操作 RNIC 的硬件队列。

### RDMA 操作类型

| 操作 | 类型 | 说明 | 是否需要远端 CPU |
|------|------|------|-----------------|
| **SEND / RECV** | 双边操作 | 类似 socket 的收发语义，双方都要参与 | 是（远端需 post recv） |
| **READ** | 单边操作 | 本地 RNIC 从远端内存读数据，远端 CPU **无感知** | **否** |
| **WRITE** | 单边操作 | 本地 RNIC 向远端内存写数据，远端 CPU **无感知** | **否** |

> 单边操作（READ/WRITE）是 RDMA 最强大的能力：远端机器的 CPU 完全不参与，RNIC 硬件自己完成内存读写。

### 关键概念速查

| 概念 | 说明 |
|------|------|
| **QP (Queue Pair)** | 一对发送/接收队列，RDMA 通信的基本单元（类比 socket fd） |
| **CQ (Completion Queue)** | 完成事件队列，RNIC 完成操作后写入通知 |
| **MR (Memory Region)** | 注册给 RNIC 使用的内存区域，pin 在物理内存中 |
| **PD (Protection Domain)** | 安全隔离域，防止非法访问 |
| **WR (Work Request)** | 应用下发给 QP 的工作请求 |

---

<a id="s03"></a>

## 03 · RDMA 三大传输层

### InfiniBand (IB)

- **专用网络生态**：需要专用 HCA 网卡 + IB 交换机（Mellanox/NVIDIA），**非以太网**
- **性能最强**：100 / 200 / 400 Gbps 线速，延迟 < 1μs
- **天然无损**：IB 网络内置信用机制（Credit-Based Flow Control），无需额外配置
- **缺点**：成本极高，需要独立组网，运维团队需要 IB 专业知识
- **场景**：超算中心、大型 AI 训练集群（如 NVIDIA DGX SuperPOD）

### RoCE v2 (RDMA over Converged Ethernet)

在**普通以太网**上实现 RDMA，通过 UDP 封装 IB 传输层报文。

#### RoCEv2 报文封装结构

```mermaid
packet-beta
  0-13: "Ethernet Header (14B)"
  14-33: "IP Header (20B)"
  34-41: "UDP Header (8B)<br/>dst port 4791"
  42-53: "IB BTH (12B)<br/>Base Transport Header"
  54-95: "RDMA Payload"
  96-99: "ICRC (4B)"
```

> RoCEv2 的**关键设计**：用 UDP/IP 封装让 RDMA 报文可以被标准以太网交换机路由（三层可达），同时保留 IB 语义。

#### 无损以太网要求

RoCEv2 的最大运维挑战是**以太网天生是有损的**，需要额外配置：

| 技术 | 作用 | 说明 |
|------|------|------|
| **PFC** (Priority Flow Control) | 逐跳流控 | 当接收缓冲区将满时，向上游发 PAUSE 帧暂停特定优先级的流量 |
| **ECN** (Explicit Congestion Notification) | 端到端拥塞通知 | 交换机标记拥塞，接收端反馈 CNP，发送端降速 |
| **DSCP / PCP** | 流量分类 | 将 RDMA 流量标记为高优先级，与普通 TCP 流量隔离 |
| **Buffer 调优** | 交换机缓冲区分配 | headroom buffer 预留足够空间吸收 PFC 延迟 |

> **运维坑**：PFC 配置不当会导致 **PFC Storm**（死锁），整个网络瘫痪。生产环境需要配合 DCBX 协议自动协商。

### iWARP (Internet Wide Area RDMA Protocol)

- RDMA over **TCP**，兼容性最好（能穿越任何 TCP/IP 网络）
- 但继承了 TCP 的所有缺点：高延迟、低吞吐、CPU 消耗高
- 几乎被行业淘汰，Chelsio 是主要厂商
- **了解即可**

### 三种传输层对比

| 维度 | InfiniBand | RoCE v2 | iWARP |
|------|-----------|---------|-------|
| **底层网络** | 专用 IB 网络 | 以太网 (UDP/IP) | 以太网 (TCP/IP) |
| **延迟** | < 1 μs | ~2 μs | ~10 μs |
| **带宽** | 400 Gbps (NDR) | 400 Gbps (受限于以太网) | 100 Gbps |
| **是否需要无损** | 天然无损 | **需要 PFC + ECN** | TCP 自带可靠性 |
| **成本** | 极高（专用设备） | 中等（复用以太网交换机） | 低 |
| **运维难度** | 高（需 IB 专家） | 中（无损以太网调优） | 低 |
| **三层路由** | 不支持（二层） | **支持**（UDP/IP 封装） | 支持（TCP/IP） |
| **适用场景** | 超算 / 顶级 AI 集群 | **AI 训练集群（主流）** | 遗留场景 |

---

<a id="s04"></a>

## 04 · GPUDirect RDMA —— GPU 直连网络

### 问题：传统 GPU 通信路径

没有 GPUDirect 时，GPU 间的网络通信要这样走：

```
GPU Memory → PCIe → CPU Memory（拷贝 1）→ TCP/IP Stack → NIC（拷贝 2）→ Wire
```

**两次 PCIe 穿越 + CPU 内存中转**，CPU 成为瓶颈。

### GPUDirect RDMA 路径

```
GPU Memory → PCIe → NIC (RDMA)  →  Wire
```

**GPU 显存直接通过 PCIe 和 RNIC 通信，CPU 完全不参与数据搬运。**

### 路径对比 Mermaid 图

```mermaid
graph TD
    subgraph "传统路径 (慢)"
        G1[GPU Memory] -->|"PCIe 拷贝"| C1[CPU Memory]
        C1 -->|"内核协议栈"| N1[NIC]
        N1 -->|"TCP/IP"| W1[网络]
    end

    subgraph "GPUDirect RDMA 路径 (快)"
        G2[GPU Memory] -->|"PCIe 直连<br/>CPU 不参与"| N2[RNIC]
        N2 -->|"RDMA"| W2[网络]
    end

    style G1 fill:#76B900,color:#fff
    style G2 fill:#76B900,color:#fff
    style C1 fill:#FF9800,color:#fff
    style N1 fill:#2196F3,color:#fff
    style N2 fill:#2196F3,color:#fff
    style W1 fill:#9E9E9E,color:#fff
    style W2 fill:#9E9E9E,color:#fff
```

### NVIDIA NCCL 与 GPUDirect

**NCCL (NVIDIA Collective Communications Library)** 是 NVIDIA 官方的集合通信库：

- 自动检测 GPU 拓扑（NVLink / NVSwitch / PCIe / RDMA）
- 选择最优的通信路径和算法（Ring AllReduce / Tree AllReduce）
- 底层通过 GPUDirect RDMA 实现跨节点 GPU 直连

```mermaid
graph LR
    subgraph "Node 0"
        GPU0[GPU 0] <-->|NVLink| GPU1[GPU 1]
    end

    subgraph "Node 1"
        GPU2[GPU 2] <-->|NVLink| GPU3[GPU 3]
    end

    GPU1 <-->|"GPUDirect RDMA<br/>(跨节点)"| GPU2

    style GPU0 fill:#76B900,color:#fff
    style GPU1 fill:#76B900,color:#fff
    style GPU2 fill:#76B900,color:#fff
    style GPU3 fill:#76B900,color:#fff
```

### 对 AI 分布式训练的意义

以一个 **万卡 (10,000 GPU) 训练集群**为例：

| 参数 | 值 |
|------|-----|
| 模型大小 | 数百 B 参数（如 LLaMA 405B） |
| 每次 AllReduce 数据量 | 数 GB 梯度数据 |
| 通信频率 | 每个 mini-batch iteration 一次 |
| 可接受通信延迟 | < 计算时间的 10%（否则 GPU 空等） |

> **核心矛盾**：GPU 算力越来越强（H100: 989 TFLOPS FP16），但通信带宽增长跟不上。RDMA + GPUDirect 是目前唯一能让通信不拖后腿的方案。

---

<a id="s05"></a>

## 05 · AI 算力集群网络架构

### 典型 Spine-Leaf 拓扑

```mermaid
graph TD
    S1[Spine 交换机 1<br/>400G IB/RoCE] --- L1[Leaf 交换机 1]
    S1 --- L2[Leaf 交换机 2]
    S1 --- L3[Leaf 交换机 3]
    S2[Spine 交换机 2<br/>400G IB/RoCE] --- L1
    S2 --- L2
    S2 --- L3

    L1 --- N1[GPU Node 1<br/>8x H100]
    L1 --- N2[GPU Node 2<br/>8x H100]
    L2 --- N3[GPU Node 3<br/>8x H100]
    L2 --- N4[GPU Node 4<br/>8x H100]
    L3 --- N5[GPU Node 5<br/>8x H100]
    L3 --- N6[GPU Node 6<br/>8x H100]

    style S1 fill:#E91E63,color:#fff
    style S2 fill:#E91E63,color:#fff
    style L1 fill:#FF9800,color:#fff
    style L2 fill:#FF9800,color:#fff
    style L3 fill:#FF9800,color:#fff
    style N1 fill:#76B900,color:#fff
    style N2 fill:#76B900,color:#fff
    style N3 fill:#76B900,color:#fff
    style N4 fill:#76B900,color:#fff
    style N5 fill:#76B900,color:#fff
    style N6 fill:#76B900,color:#fff
```

> **设计原则**：任意两个 GPU 节点之间的跳数相同（Clos 网络），保证通信延迟一致性。支撑 ECMP 负载均衡。

### 多网络平面分离

生产 AI 集群通常有 **3 个独立网络平面**：

| 网络平面 | 用途 | 协议 | 典型带宽 | 备注 |
|----------|------|------|---------|------|
| **计算网络** | GPU 间梯度同步 (AllReduce) | RDMA (IB / RoCEv2) | 400 Gbps | GPUDirect，延迟敏感 |
| **存储网络** | 模型 checkpoint / 数据集加载 | RDMA / NFS over RDMA | 100 Gbps | 大吞吐，可容忍稍高延迟 |
| **管理网络** | K8s 控制面 + Pod 间通信 | TCP/IP (Calico/Cilium CNI) | 25 Gbps | 详见 [CNI底层原理](CNI底层原理.md)，可用 [eBPF](../操作系统/eBPF.md) 加速 |

> **关键架构思想**：计算和管理网络**物理隔离**。RDMA 走专用 NIC 和交换机，K8s CNI 走普通以太网 NIC。不要让 Pod 的管理流量干扰 GPU 通信。

### 节点内部互联

单个 GPU 节点（如 DGX H100）内部：

```mermaid
graph TD
    subgraph "DGX H100 节点"
        CPU1[CPU 0] <-->|PCIe 5.0| GPU_0[GPU 0]
        CPU1 <-->|PCIe 5.0| GPU_1[GPU 1]
        CPU2[CPU 1] <-->|PCIe 5.0| GPU_2[GPU 2]
        CPU2 <-->|PCIe 5.0| GPU_3[GPU 3]

        GPU_0 <-->|"NVLink 4.0<br/>900 GB/s 双向"| GPU_1
        GPU_2 <-->|"NVLink 4.0<br/>900 GB/s 双向"| GPU_3
        GPU_0 <-->|NVSwitch| GPU_2
        GPU_1 <-->|NVSwitch| GPU_3

        NIC1[ConnectX-7 400G] <-->|PCIe| CPU1
        NIC2[ConnectX-7 400G] <-->|PCIe| CPU2
    end

    style GPU_0 fill:#76B900,color:#fff
    style GPU_1 fill:#76B900,color:#fff
    style GPU_2 fill:#76B900,color:#fff
    style GPU_3 fill:#76B900,color:#fff
    style NIC1 fill:#2196F3,color:#fff
    style NIC2 fill:#2196F3,color:#fff
```

> 节点内用 **NVLink/NVSwitch**（900 GB/s），节点间用 **RDMA**（400 Gbps ≈ 50 GB/s）。节点间带宽远小于节点内，这就是为什么分布式训练要尽量优化通信拓扑。

---

<a id="s06"></a>

## 06 · K8s 中使用 RDMA

### 架构概览

在 Kubernetes 集群中暴露 RDMA 设备给 AI 训练 Pod：

```mermaid
graph TD
    subgraph "K8s Node"
        KL[kubelet] -->|"gRPC"| DP[RDMA Device Plugin<br/>rdma/hca]
        DP -->|"发现设备"| DEV["/dev/infiniband/*<br/>RDMA 设备"]
        POD[AI Training Pod] -->|"挂载设备"| DEV
        POD -->|"Pod IP (管理面)"| CNI[CNI Plugin<br/>Calico / Cilium]
        POD -->|"RDMA (数据面)"| DEV
    end

    style POD fill:#4CAF50,color:#fff
    style DP fill:#FF9800,color:#fff
    style DEV fill:#2196F3,color:#fff
    style CNI fill:#9C27B0,color:#fff
```

### Device Plugin 机制

通过 [Device Plugin](../kubernetes/Device%20Plugin.md) 框架将 RDMA 资源注册到 K8s：

```yaml
# RDMA Device Plugin DaemonSet (简化)
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: rdma-device-plugin
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: rdma-device-plugin
  template:
    spec:
      containers:
      - name: rdma-dp
        image: mellanox/k8s-rdma-shared-dev-plugin
        volumeMounts:
        - name: device-plugin
          mountPath: /var/lib/kubelet/device-plugins
        - name: config
          mountPath: /k8s-rdma-shared-dev-plugin
      volumes:
      - name: device-plugin
        hostPath:
          path: /var/lib/kubelet/device-plugins
      - name: config
        configMap:
          name: rdma-devices
```

### Pod 中请求 RDMA 资源

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-training-pod
spec:
  containers:
  - name: trainer
    image: nvcr.io/nvidia/pytorch:24.01-py3
    resources:
      limits:
        nvidia.com/gpu: 8          # 8 块 GPU
        rdma/hca: 1                # 1 个 RDMA HCA 设备
    env:
    - name: NCCL_IB_DISABLE
      value: "0"                   # 启用 InfiniBand
    - name: NCCL_NET_GDR_LEVEL
      value: "5"                   # 启用 GPUDirect RDMA
    - name: NCCL_IB_HCA
      value: "mlx5"               # 指定 HCA 设备
```

### CNI 与 RDMA 的关系

| 维度 | CNI (管理网络) | RDMA (计算网络) |
|------|---------------|----------------|
| **职责** | Pod IP 分配、路由、网络策略 | GPU 间高速数据传输 |
| **协议** | TCP/IP | IB / RoCEv2 |
| **K8s 集成方式** | CNI Plugin (Calico/Cilium) | [Device Plugin](../kubernetes/Device%20Plugin.md) |
| **流量类型** | API 调用、健康检查、日志 | 梯度同步、参数广播 |
| **网络平面** | 共享以太网 | 专用 RDMA 网络 |

> **一句话总结**：CNI 管控制面（Pod 怎么找到彼此），RDMA 管数据面（GPU 怎么高速交换梯度）。两者**互不干扰，各走各的网卡**。

---

<a id="s07"></a>

## 07 · RDMA 运维与排障速查

### 常用诊断命令

```bash
# 查看 RDMA 设备
ibstat                          # IB 设备状态
ibv_devinfo                     # RDMA 设备详细信息
rdma link show                  # 显示 RDMA 链路

# 性能测试
ib_write_bw                     # RDMA WRITE 带宽测试
ib_write_lat                    # RDMA WRITE 延迟测试
ib_send_bw / ib_send_lat        # SEND/RECV 测试

# RoCEv2 诊断
ethtool -S <iface> | grep roce  # RoCE 计数器
mlnx_qos -i <iface>            # PFC / DSCP 配置查看
dcbnetlink show                 # DCBX 状态

# GPUDirect 验证
nvidia-smi topo -m              # GPU 拓扑和亲和性
gdrcopy_sanity                  # GDR 功能验证

# NCCL 调试
export NCCL_DEBUG=INFO          # 开启 NCCL 详细日志
export NCCL_DEBUG_SUBSYS=NET    # 只看网络子系统
```

### 常见问题排查

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| NCCL timeout | RDMA 链路 down / PFC 风暴 | `ibstat` 检查端口状态，交换机查 PFC 计数器 |
| 带宽远低于预期 | PCIe 带宽瓶颈 / NUMA 不亲和 | `nvidia-smi topo -m` 检查 GPU-NIC 亲和性 |
| GPUDirect 未生效 | 内核模块未加载 / IOMMU 冲突 | 检查 `nvidia-peermem` 模块，确认 IOMMU=off |
| 丢包重传 | ECN/PFC 未配置 / 交换机 buffer 溢出 | `ethtool -S` 看 RoCE 丢包计数 |

---

<a id="s08"></a>

## 08 · 延伸阅读与关联

| 主题 | 链接 | 关系 |
|------|------|------|
| 用户态与内核态 | [用户态内核态](../操作系统/用户态内核态.md) | RDMA Kernel Bypass 的理论基础 |
| TCP 拥塞控制 | [滑动窗口与拥塞控制](滑动窗口与拥塞控制.md) | 理解为什么 TCP 慢 |
| K8s 网络架构 | [Ingress 与 CNI](../kubernetes/Ingress%20与%20CNI.md) | RDMA 集群中的管理网络 |
| CNI 底层原理 | [CNI底层原理](CNI底层原理.md) | 管理面网络选型 |
| Device Plugin | [Device Plugin](../kubernetes/Device%20Plugin.md) | K8s 暴露 RDMA 设备的机制 |
| 千卡训练调度 | [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md) | RDMA 网络拓扑感知调度与 GPUDirect |
| IO 模型 | [IO模型](../操作系统/IO模型.md) | RDMA 的异步 IO 思想 |
| eBPF | [eBPF](../操作系统/eBPF.md) | 可用于 RDMA 流量监控和诊断 |

---

[← 上一篇 · LVS 四层转发与 Nginx 七层代理](LVS与Nginx.md) · [本单元目录](../../CATALOG.md#unit-04) · [下一篇 · Linux Namespace 与资源隔离 →](../操作系统/Namespace.md)
