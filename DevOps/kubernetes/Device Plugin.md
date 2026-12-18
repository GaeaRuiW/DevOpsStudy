# Device Plugin 与 GPU 分配

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [07 Kubernetes 调度与资源管理](../../CATALOG.md#unit-07) · 第 07 课

> **学习目标**　设备如何注册为节点资源，并分配给请求它的容器？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · K8s 原生资源的局限](#s01)
- [02 · Device Plugin 架构](#s02)
- [03 · gRPC 接口详解](#s03)
- [04 · NVIDIA Device Plugin 深度拆解](#s04)
- [05 · GPU 为什么不走 Cgroup？](#s05)
- [06 · 其他 Device Plugin 实例](#s06)
- [07 · 调度链路全景](#s07)
- [08 · 生产运维要点](#s08)

</details>

> **思考题**　K8s 原生只认识 CPU 和内存，GPU/FPGA/RDMA 网卡这些异构设备是怎么被调度的？nvidia-device-plugin 的注册和分配流程是什么？为什么 GPU 不走 [Cgroup](../操作系统/Cgroup.md)？
>
> **延伸阅读**　Device Plugin 是 AI 算力调度的基石，与 [Scheduler 打分](Scheduler打分机制.md)、[Operator](Operator与CRD.md) 协同构建完整的异构资源管理体系。在 [大模型推理平台](../系统设计/大模型推理平台.md) 中是 GPU 资源分配的核心组件，在 [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md) 中负责 GPU 与 RDMA 设备注册。

---

<a id="s01"></a>

## 01 · K8s 原生资源的局限

K8s 原生调度器只理解两种资源：

| 原生资源 | 管理方式 | 隔离机制 |
|----------|----------|----------|
| `cpu` | requests/limits | [Cgroup](../操作系统/Cgroup.md) cpu subsystem (CFS) |
| `memory` | requests/limits | [Cgroup](../操作系统/Cgroup.md) memory subsystem (OOM Kill) |

**问题**：以下硬件 K8s 完全不认识：

- **GPU** —— NVIDIA / AMD / Intel 独立显卡
- **FPGA** —— 现场可编程门阵列（硬件加速）
- **InfiniBand RDMA NIC** —— 高性能计算网络（参考 [RDMA与RoCEv2](../网络/RDMA与RoCEv2.md)）
- **SR-IOV VF** —— 网卡虚拟化功能（Virtual Function）
- **TPU / NPU** —— AI 专用加速芯片

**解决方案**：**Device Plugin Framework**（KEP-3573）

- K8s **1.8** 引入（Alpha），**1.26** 升级为 Stable
- 以**插件形式**注册自定义设备资源，**不需要修改 K8s 源码**
- kubelet 通过 **gRPC** 与 Device Plugin 通信
- 设备以 `vendor-domain/resource-type` 格式注册（如 `nvidia.com/gpu`）

---

<a id="s02"></a>

## 02 · Device Plugin 架构

```mermaid
graph TB
    subgraph Node
        DP[Device Plugin<br/>e.g. nvidia-device-plugin] -->|1. Register via gRPC| KL[kubelet]
        DP -->|2. ListAndWatch<br/>上报设备列表+健康状态| KL
        KL -->|3. 更新| NS[Node.Status.Capacity<br/>nvidia.com/gpu: 8]
    end

    subgraph Control Plane
        SC[Scheduler] -->|4. Filter: 只选有 GPU 的节点| KL
        SC -->|5. Score: 打分排序| KL
    end

    U[用户提交 Pod<br/>nvidia.com/gpu: 2] --> API[kube-apiserver]
    API --> SC
    SC -->|6. Bind Pod 到 Node| API

    KL -->|7. Allocate 调用| DP
    DP -->|8. 返回设备路径+环境变量+Mount| KL
    KL -->|9. 启动容器<br/>挂载 /dev/nvidia0, /dev/nvidia1| C[Container Runtime]
```

**核心交互流程**：

```
Device Plugin 启动
    ↓
向 kubelet 注册（Register）：声明资源名 nvidia.com/gpu
    ↓
持续上报设备列表（ListAndWatch）：8 块 GPU，健康状态
    ↓
kubelet 更新 Node.Status.Capacity: nvidia.com/gpu=8
    ↓
用户提交 Pod：requests nvidia.com/gpu: 2
    ↓
Scheduler Filter → 只选 Capacity 满足的节点（→ Scheduler打分机制）
    ↓
Scheduler Score → 选最优节点 → Bind
    ↓
kubelet 调用 Device Plugin.Allocate(deviceIDs)
    ↓
Plugin 返回：设备文件路径 + 环境变量 + Volume Mount
    ↓
容器启动 → 挂载 /dev/nvidia0, /dev/nvidia1 → 可以使用 GPU
```

---

<a id="s03"></a>

## 03 · gRPC 接口详解

Device Plugin 与 kubelet 通过 **Unix Domain Socket** 通信，路径：`/var/lib/kubelet/device-plugins/`

### 三个核心 gRPC 方法

| 方法 | 调用方向 | 触发时机 | 功能描述 |
|------|----------|----------|----------|
| `Register` | Plugin → kubelet | Plugin 启动时 | 向 kubelet 声明：我管理 `nvidia.com/gpu` 资源 |
| `ListAndWatch` | kubelet → Plugin（流式） | 注册成功后持续调用 | Plugin 持续上报设备 ID 列表和健康状态（Healthy/Unhealthy） |
| `Allocate` | kubelet → Plugin | Pod 被调度到此节点时 | kubelet 传入分配的 deviceIDs，Plugin 返回容器需要的设备/环境/挂载 |

### Register 接口

```protobuf
// Plugin 向 kubelet 注册
message RegisterRequest {
    string version          = 1;  // API 版本，如 "v1beta1"
    string endpoint         = 2;  // Plugin 的 Unix socket 路径
    string resource_name    = 3;  // 资源名，如 "nvidia.com/gpu"
    DevicePluginOptions options = 4;
}
```

### ListAndWatch 接口

```protobuf
message Device {
    string ID       = 1;  // 设备唯一 ID，如 "GPU-uuid-xxxx"
    string health   = 2;  // "Healthy" 或 "Unhealthy"
}

// 返回当前所有设备列表（流式推送）
message ListAndWatchResponse {
    repeated Device devices = 1;
}
```

### Allocate 接口

```protobuf
message AllocateRequest {
    repeated string devicesIDs = 1;  // 要分配的设备 ID 列表
}

message AllocateResponse {
    map<string, string> envs           = 1;  // 注入容器的环境变量
    repeated Mount      mounts         = 2;  // 容器内的 Volume 挂载
    repeated DeviceSpec devices        = 3;  // 设备文件路径
    map<string, string> annotations    = 4;  // Pod 注解
}

message DeviceSpec {
    string container_path = 1;  // 容器内路径，如 /dev/nvidia0
    string host_path      = 2;  // 宿主机路径，如 /dev/nvidia0
    string permissions    = 3;  // 权限，如 "rw"
}
```

---

<a id="s04"></a>

## 04 · NVIDIA Device Plugin 深度拆解

`nvidia-device-plugin` 以 [DaemonSet](DaemonSet.md) 部署到每个 GPU 节点。

### 启动与注册流程

```mermaid
sequenceDiagram
    participant NDP as nvidia-device-plugin
    participant KL as kubelet
    participant API as kube-apiserver

    NDP->>NDP: 1. 扫描 /dev/nvidia* 设备文件
    NDP->>NDP: 2. 调用 NVML 库获取 GPU 信息<br/>(型号/显存/ECC状态/温度)
    NDP->>KL: 3. Register("nvidia.com/gpu")
    KL-->>NDP: 注册成功

    loop ListAndWatch (持续流式上报)
        NDP->>NDP: 4. NVML 检查每块 GPU 健康状态
        NDP->>KL: 5. 上报设备列表 [{GPU-uuid-0, Healthy}, {GPU-uuid-1, Healthy}, ...]
        KL->>API: 6. PATCH Node.Status.Capacity: nvidia.com/gpu=N
    end

    Note over NDP,KL: GPU 故障检测
    NDP->>NDP: 检测到 GPU-uuid-2 ECC 错误
    NDP->>KL: 上报 {GPU-uuid-2, Unhealthy}
    KL->>KL: 不再将新 Pod 调度到该 GPU
```

### 健康检查关注指标

| 检查项 | 说明 | Unhealthy 条件 |
|--------|------|----------------|
| ECC 错误 | 显存纠错 | 不可纠正的 ECC 错误累计 > 阈值 |
| GPU 温度 | 核心温度 | 超过 shutdown 温度阈值 |
| 显存故障 | 显存页退化 | 退化页数超过阈值 |
| XID 错误 | NVIDIA 驱动错误码 | 出现致命 XID 错误（如 XID 79） |
| NVLink | GPU 互联链路 | NVLink 故障 |

### Allocate 流程详解

当 Pod 被调度到节点后，kubelet 调用 Allocate：

```
kubelet → Allocate(deviceIDs=["GPU-uuid-0", "GPU-uuid-1"])

nvidia-device-plugin 返回:
├── Devices（设备文件）:
│   ├── /dev/nvidia0        → 第一块 GPU
│   ├── /dev/nvidia1        → 第二块 GPU
│   ├── /dev/nvidiactl      → GPU 控制设备
│   └── /dev/nvidia-uvm     → 统一虚拟内存
│
├── Envs（环境变量）:
│   └── NVIDIA_VISIBLE_DEVICES=GPU-uuid-0,GPU-uuid-1
│
└── Mounts（挂载）:
    └── nvidia-container-runtime hook 注入 GPU 驱动库
```

容器通过 **nvidia-container-runtime** 启动，自动注入 CUDA 库和 GPU 驱动。

### Pod YAML 示例

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-training-job
  namespace: ai-platform    # → [[Namespace]]
spec:
  containers:
  - name: trainer
    image: nvcr.io/nvidia/pytorch:24.01-py3
    command: ["python", "train.py"]
    resources:
      limits:
        nvidia.com/gpu: 2    # 请求 2 块 GPU
        cpu: "8"
        memory: "32Gi"
      requests:
        cpu: "4"
        memory: "16Gi"
  nodeSelector:
    accelerator: nvidia-a100   # 指定 GPU 型号
  tolerations:
  - key: "nvidia.com/gpu"
    operator: "Exists"
    effect: "NoSchedule"
```

> **注意**：`nvidia.com/gpu` 只能设在 `limits` 中，requests 会自动等于 limits（GPU 不可压缩，不支持超卖）。

---

<a id="s05"></a>

## 05 · GPU 为什么不走 Cgroup？

这是常见问题，需要清晰区分 CPU/Memory 与 GPU 的隔离机制差异。

| 对比维度 | CPU / Memory | GPU |
|----------|-------------|-----|
| Linux 子系统 | Cgroup v1/v2 原生支持 | **不在 Cgroup 子系统中** |
| 隔离方式 | 内核级 Cgroup 控制 | 设备文件隔离 + 驱动层控制 |
| 资源限制 | CFS 带宽 / OOM Kill | NVIDIA 驱动 + CUDA MPS |
| 弹性共享 | CPU 可压缩、内存可回收 | GPU 显存不可压缩 |
| K8s 管理 | kubelet 直接通过 Cgroup 管理 | 通过 Device Plugin 间接管理 |

### GPU 隔离的四种方式

| 隔离方式 | 隔离粒度 | 性能损耗 | 适用场景 | 硬件要求 |
|----------|----------|----------|----------|----------|
| **设备级隔离** | 整卡 | 无 | 训练任务，独占 GPU | 任意 NVIDIA GPU |
| **MIG** (Multi-Instance GPU) | 硬件分片（最多 7 个实例） | 极低（< 5%） | 推理任务，多租户共享 | A100 / H100 / A30 |
| **Time-Slicing** | 时间片共享 | 中等（上下文切换开销） | 开发测试，轻量推理 | 任意 NVIDIA GPU |
| **vGPU** | 虚拟化分片 | 低~中 | 虚拟化环境，VDI | NVIDIA GRID 许可证 |

**设备级隔离**（默认方式）：

- 每个容器只能看到 Allocate 分配的 `/dev/nvidia*` 设备
- 通过 `NVIDIA_VISIBLE_DEVICES` 环境变量控制可见 GPU
- 类似 Cgroup 的 devices 子系统，但由 NVIDIA 运行时实现

**MIG（Multi-Instance GPU）**：

- A100 可切分为最多 **7 个独立 GPU 实例**
- 每个实例有独立的显存、SM（流多处理器）、L2 Cache
- 硬件级隔离，互不干扰，通过 [GPU Operator](Operator与CRD.md) 自动管理 MIG Profile

**Time-Slicing**：

- 多个容器共享同一块 GPU 的时间片
- 类似 CPU CFS 调度，但由 **NVIDIA 驱动**实现（非 Linux Cgroup）
- 配置方式：修改 nvidia-device-plugin ConfigMap

---

<a id="s06"></a>

## 06 · 其他 Device Plugin 实例

| 设备类型 | Plugin 名称 | 资源名 | 用途 |
|----------|-------------|--------|------|
| NVIDIA GPU | `nvidia-device-plugin` | `nvidia.com/gpu` | AI 训练 / 推理 |
| AMD GPU | `amd-gpu-device-plugin` | `amd.com/gpu` | ROCm 计算 |
| Intel GPU | `intel-gpu-plugin` | `gpu.intel.com/i915` | 视频转码 / 推理 |
| Intel FPGA | `intel-fpga-plugin` | `fpga.intel.com/af` | 硬件加速（金融、基因组学） |
| RDMA / InfiniBand | `rdma-device-plugin` | `rdma/hca` | HPC 高性能网络 → [RDMA与RoCEv2](../网络/RDMA与RoCEv2.md) |
| SR-IOV NIC | `sriov-network-device-plugin` | `intel.com/sriov_netdevice` | 高性能网络直通 |
| Intel QAT | `intel-qat-plugin` | `qat.intel.com/generic` | 加解密 / 压缩加速 |
| Xilinx FPGA | `xilinx-device-plugin` | `xilinx.com/fpga` | 视频处理 / AI 推理 |

---

<a id="s07"></a>

## 07 · 调度链路全景

```mermaid
graph LR
    A[Device Plugin 启动] -->|Register| B[kubelet 注册设备]
    B -->|ListAndWatch| C[Node.Status.Capacity 更新<br/>nvidia.com/gpu: 8]
    C --> D[Pod 提交<br/>nvidia.com/gpu: 2]
    D --> E[Scheduler Filter<br/>过滤无 GPU 节点]
    E --> F[Scheduler Score<br/>打分排序]
    F --> G[Bind Pod 到最优节点]
    G --> H[kubelet 调用 Allocate]
    H --> I[Device Plugin 返回<br/>设备路径+环境变量]
    I --> J[Container Runtime 启动<br/>挂载 GPU 设备]

    style E fill:#f9f,stroke:#333
    style H fill:#bbf,stroke:#333
```

**关键链路说明**：

1. **Filter 阶段**（→ [Scheduler打分机制](Scheduler打分机制.md)）：Scheduler 检查 `Node.Status.Allocatable`，过滤掉 GPU 数量不足的节点
2. **Score 阶段**：可配置策略（如 `MostAllocated` 紧凑调度，减少 GPU 碎片）
3. **Allocate 阶段**：kubelet 选择具体的 GPU 设备 ID，调用 Plugin 获取挂载信息
4. **Topology 感知**：kubelet `TopologyManager` 确保 GPU 和 NIC 在同一 NUMA 节点（减少跨 NUMA 延迟）

---

<a id="s08"></a>

## 08 · 生产运维要点

### GPU 监控体系

```
DCGM Exporter (DaemonSet)
    ↓ 采集 GPU 指标
Prometheus (→ Prometheus)
    ↓ 存储 + 告警规则
Grafana Dashboard
    ↓ 可视化
告警: GPU 温度 > 85°C / 显存使用 > 95% / ECC 错误
```

> **GPU 可观测**：DCGM Exporter 指标采集详解与 XID 故障自愈见 [DCGM与GPU可观测](../可观测性/DCGM与GPU可观测.md)。

### 关键监控指标

| 指标 | 含义 | 告警阈值 |
|------|------|----------|
| `DCGM_FI_DEV_GPU_UTIL` | GPU 计算利用率 | < 10%（资源浪费） |
| `DCGM_FI_DEV_MEM_COPY_UTIL` | 显存带宽利用率 | > 95%（瓶颈） |
| `DCGM_FI_DEV_GPU_TEMP` | GPU 温度 | > 85°C |
| `DCGM_FI_DEV_ECC_DBE_VOL` | 不可纠正 ECC 错误 | > 0 |

### 节点标签与亲和性

```yaml
# 节点标签
kubectl label node gpu-node-01 accelerator=nvidia-a100
kubectl label node gpu-node-01 nvidia.com/gpu.count=8
kubectl label node gpu-node-01 nvidia.com/gpu.memory=80Gi

# Pod 使用 NodeSelector
nodeSelector:
  accelerator: nvidia-a100

# 或使用 NodeAffinity（→ [[NodeAffinity]]）
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: accelerator
          operator: In
          values: ["nvidia-a100", "nvidia-h100"]
```

### Topology Awareness

- **NUMA 亲和性**：GPU 和 RDMA NIC 在同一 PCIe Switch / NUMA 节点时性能最优
- kubelet `TopologyManager` Policy：`best-effort` / `restricted` / `single-numa-node`
- 对分布式训练（NCCL AllReduce）性能影响巨大

### MIG 配置自动化

通过 [GPU Operator](Operator与CRD.md) 管理 MIG Profile：

```yaml
apiVersion: nvidia.com/v1alpha1
kind: MigProfile
metadata:
  name: a100-3g-20gb
spec:
  devices:
  - "1g.5gb"    # 3 个小实例
  - "1g.5gb"
  - "1g.5gb"
```

---

[← 上一篇 · 调度器打分与节点选择](Scheduler打分机制.md) · [本单元目录](../../CATALOG.md#unit-07) · [下一篇 · 滚动发布、资源配额与弹性伸缩 →](发布策略与资源管理.md)
