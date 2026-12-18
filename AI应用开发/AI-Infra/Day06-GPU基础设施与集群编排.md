# GPU 集群资源与工作负载编排

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [22 AI 基础设施与平台设计](../../CATALOG.md#unit-22) · 第 06 课

> **学习目标**　如何向集群声明 GPU 需求并验证设备可用性？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · GPU 架构基础](#s01)
- [02 · NVIDIA GPU 代际演进](#s02)
- [03 · GPU 互联技术](#s03)
- [04 · Kubernetes GPU 调度](#s04)
- [05 · NVIDIA Dynamo：分布式推理编排](#s05)
- [06 · llm-d：Kubernetes 原生推理栈](#s06)
- [07 · 云 vs 自建 GPU 集群](#s07)
- [08 · GPU 监控与成本优化](#s08)
- [09 · 知识图谱](#s09)

</details>

<a id="s01"></a>

## 01 · GPU 架构基础

### GPU vs CPU：并行计算 vs 串行计算

> CPU 是"几个博士解复杂题"，GPU 是"几千个小学生同时做加法"。

| 维度 | CPU | GPU |
|------|-----|-----|
| 核心数 | 几十个（强核心） | 数千~数万个（弱核心） |
| 设计目标 | 低延迟、复杂控制流 | 高吞吐、大规模并行 |
| 缓存 | 大 L1/L2/L3 缓存 | 小缓存、大寄存器文件 |
| 适用场景 | 操作系统、业务逻辑、分支密集 | 矩阵运算、图形渲染、深度学习 |
| 内存带宽 | ~100 GB/s（DDR5） | 2~8 TB/s（HBM） |
| 典型功耗 | 100~350W | 300~1000W |

```
CPU 执行模型（串行为主）:
┌─────────────────────────────────┐
│  Core 0   Core 1   ...  Core N  │   N ≈ 8~96
│  ┌─────┐  ┌─────┐      ┌─────┐ │   每个核心：复杂流水线
│  │ ALU │  │ ALU │      │ ALU │ │   大缓存 + 分支预测
│  │Cache│  │Cache│      │Cache│ │   适合串行 / 低延迟任务
│  └─────┘  └─────┘      └─────┘ │
│         共享 L3 Cache           │
└─────────────────────────────────┘

GPU 执行模型（大规模并行）:
┌──────────────────────────────────────────────┐
│  SM0        SM1        SM2   ...    SM_N     │   N ≈ 80~160+
│ ┌────────┐ ┌────────┐ ┌────────┐  ┌────────┐│   每个 SM：
│ │ 128    │ │ 128    │ │ 128    │  │ 128    ││   128 CUDA Cores
│ │ CUDA   │ │ CUDA   │ │ CUDA   │  │ CUDA   ││   + 4 Tensor Cores
│ │ Cores  │ │ Cores  │ │ Cores  │  │ Cores  ││   + 共享内存
│ │+ Tensor│ │+ Tensor│ │+ Tensor│  │+ Tensor││
│ └────────┘ └────────┘ └────────┘  └────────┘│
│              HBM（高带宽显存）                 │
└──────────────────────────────────────────────┘
```

### CUDA Core：通用浮点计算单元

CUDA Core 是 NVIDIA GPU 中的基本计算单元，每个 CUDA Core 可以在一个时钟周期内完成一次浮点乘加（FMA）运算。

```
CUDA Core 工作原理:
  输入 A ──→ ┌───────────┐
             │  FMA 单元  │ ──→ 输出 = A × B + C
  输入 B ──→ │ (Fused     │
  输入 C ──→ │  Multiply  │
             │  -Add)     │
             └───────────┘

一个 SM 中的 CUDA Core 以 Warp（32线程）为单位调度:
  Warp 0: Thread  0 ~ Thread 31   → 32 个 CUDA Core 同时执行
  Warp 1: Thread 32 ~ Thread 63   → 32 个 CUDA Core 同时执行
  ...
```

> **关键概念**：GPU 上的最小调度单位是 **Warp**（32 个线程），
> 一个 Warp 中的所有线程执行相同指令（SIMT 模型）。

### Tensor Core：矩阵乘法加速引擎

Tensor Core 是专门为矩阵乘法累加（MMA, Matrix Multiply-Accumulate）设计的硬件单元，
一个时钟周期内完成一次 **4×4 矩阵乘加**运算。

```
Tensor Core 单周期操作:
  D = A × B + C

  其中 A, B, C, D 都是 4×4 矩阵

  ┌         ┐   ┌         ┐   ┌         ┐   ┌         ┐
  │ a00 ... │   │ b00 ... │   │ c00 ... │   │ d00 ... │
  │  .      │ × │  .      │ + │  .      │ = │  .      │
  │  .      │   │  .      │   │  .      │   │  .      │
  │ ... a33 │   │ ... b33 │   │ ... c33 │   │ ... d33 │
  └         ┘   └         ┘   └         ┘   └         ┘
    FP16/BF16     FP16/BF16     FP32           FP32

  相比 CUDA Core: 一次 4×4 矩阵乘 = 128 次 FMA
  Tensor Core: 1 个周期完成 vs CUDA Core: 128 个周期
```

**各代 Tensor Core 支持的数据类型**：

| 代际 | GPU | 支持精度 | 关键特性 |
|------|-----|---------|---------|
| 第 1 代 | V100 | FP16 | 首次引入 |
| 第 2 代 | A100（Ampere） | FP16, BF16, TF32, INT8, INT4 | TF32 默认开启 |
| 第 3 代 | H100（Hopper） | FP16, BF16, TF32, FP8, INT8 | Transformer Engine + FP8 |
| 第 4 代 | B200（Blackwell） | FP16, BF16, TF32, FP8, FP4, INT8 | FP4 + 第二代 TE |

> **Transformer Engine（TE）**：H100 引入的智能精度切换引擎，
> 自动在 FP8 和 FP16 之间动态切换，在不损失精度的前提下将吞吐翻倍。

**精度格式对比**：

```
FP32 (32 bit):  1 位符号 + 8 位指数 + 23 位尾数  → 训练黄金标准
FP16 (16 bit):  1 位符号 + 5 位指数 + 10 位尾数  → 推理常用
BF16 (16 bit):  1 位符号 + 8 位指数 +  7 位尾数  → 训练友好（大动态范围）
TF32 (19 bit):  1 位符号 + 8 位指数 + 10 位尾数  → A100 默认
FP8  (8 bit) :  E4M3 或 E5M2                     → H100+ 推理加速
FP4  (4 bit) :  E2M1                              → B200 极致量化
```

### HBM（High Bandwidth Memory）：高带宽显存

HBM 是 GPU 显存的核心技术，通过 **3D 堆叠 + 硅中介层（Si Interposer）** 实现超高带宽。

```
HBM 3D 堆叠结构:
  ┌──────────┐
  │  DRAM 层8 │  ←── 多层 DRAM 芯片纵向堆叠
  │  DRAM 层7 │
  │  DRAM 层6 │
  │  DRAM 层5 │      通过 TSV（硅通孔）互联
  │  DRAM 层4 │      ↓
  │  DRAM 层3 │      数千条并行数据通道
  │  DRAM 层2 │      ↓
  │  DRAM 层1 │      超高带宽
  ├──────────┤
  │ 逻辑 Die  │
  ├──────────┤
  │ Si 中介层  │ ←── GPU Die 和 HBM 通过中介层互联
  └──────────┘
```

**HBM 代际演进**：

| HBM 代际 | 对应 GPU | 容量 | 带宽 | 堆叠层数 |
|----------|---------|------|------|---------|
| HBM2e | A100 | 80 GB | 2.0 TB/s | 8 层 |
| HBM3 | H100 SXM | 80 GB | 3.35 TB/s | 8 层 |
| HBM3e | H200 | 141 GB | 4.8 TB/s | 12 层 |
| HBM3e（增强） | B200 | 192 GB | 8.0 TB/s | 12 层 |
| HBM4 | 下一代 | 288+ GB | 10+ TB/s | 16 层 |

> **为什么 HBM 带宽是 LLM 推理的关键瓶颈？**
>
> LLM 推理（尤其是 Decode 阶段）是 **内存带宽受限（Memory-Bound）** 的：
> - 每生成一个 token，需要读取整个模型权重一次
> - 70B 模型（FP16）= 140 GB 权重 → 每个 token 读 140 GB
> - H100（3.35 TB/s）理论上限：3350 / 140 ≈ 24 tokens/s/卡
> - H200（4.8 TB/s）理论上限：4800 / 140 ≈ 34 tokens/s/卡（提升 43%）
>
> 这就是为什么 H200 仅增加显存和带宽（计算不变）就能显著提升推理性能。

### SM（Streaming Multiprocessor）结构

SM 是 GPU 的基本执行单元，包含计算核心、缓存、调度器等。

```
H100 单个 SM 结构:
┌─────────────────────────────────────────────┐
│                  SM (GPC)                    │
│  ┌──────────────────────────────────────┐   │
│  │  Warp Scheduler × 4                  │   │
│  │  (每周期调度 4 个 Warp)               │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────┐  ┌──────────┐                 │
│  │ 128      │  │  4       │                 │
│  │ CUDA     │  │ Tensor   │                 │
│  │ Cores    │  │ Cores    │                 │
│  │ (FP32)   │  │ (第4代)   │                 │
│  └──────────┘  └──────────┘                 │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ 寄存器    │  │ 共享内存  │  │ L1 Cache │  │
│  │ 文件      │  │ 256 KB   │  │          │  │
│  │ 256 KB   │  │ (可配置)  │  │          │  │
│  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────┘

H100 全芯片: 132 个 SM × 128 CUDA Cores = 16,896 CUDA Cores
                   132 个 SM × 4 Tensor Cores = 528 Tensor Cores
```

---

<a id="s02"></a>

## 02 · NVIDIA GPU 代际演进

### 核心参数对比

| GPU | 架构 | 显存 | HBM 带宽 | FP16 TFLOPS | FP8 TFLOPS | Tensor Core | 发布年 |
|-----|------|------|----------|-------------|------------|-------------|--------|
| A100 SXM | Ampere | 80GB HBM2e | 2.0 TB/s | 312 | - | 第 3 代 | 2020 |
| H100 SXM | Hopper | 80GB HBM3 | 3.35 TB/s | 990 | 1,979 | 第 4 代 | 2023 |
| H200 | Hopper | 141GB HBM3e | 4.8 TB/s | 990 | 1,979 | 第 4 代 | 2024 |
| B200 | Blackwell | 192GB HBM3e | 8.0 TB/s | 2,250 | 4,500 | 第 5 代 | 2025 |
| GB200 NVL72 | Blackwell | 72×192GB | 72×8 TB/s | - | 720 PFLOPS | 第 5 代 | 2025 |

> **GB200 NVL72** 是一个完整机柜级系统：72 块 B200 GPU + 36 块 Grace CPU，
> 通过 NVLink 5.0 全互联，组成一个统一的"超级 GPU"。

### 每代关键升级详解

```
代际演进路线:

  A100 (Ampere, 2020)
    │
    │  ✦ Transformer Engine（智能精度切换）
    │  ✦ FP8 支持（推理吞吐翻倍）
    │  ✦ HBM3（带宽 2.0 → 3.35 TB/s，+68%）
    │  ✦ NVLink 4.0（900 GB/s）
    ▼
  H100 (Hopper, 2023)
    │
    │  ✦ 显存 80 → 141 GB（+76%，大模型完整放入）
    │  ✦ 带宽 3.35 → 4.8 TB/s（+43%）
    │  ✦ 计算架构不变（同为 Hopper）
    │  ✦ 推理性能提升 ~45%（带宽驱动）
    ▼
  H200 (Hopper+, 2024)
    │
    │  ✦ 显存 141 → 192 GB（+36%）
    │  ✦ 带宽 4.8 → 8.0 TB/s（+67%）
    │  ✦ FP4 支持（极致量化推理）
    │  ✦ 第二代 Transformer Engine
    │  ✦ NVLink 5.0（1800 GB/s）
    │  ✦ FP16 计算 2,250 TFLOPS（+127%）
    ▼
  B200 (Blackwell, 2025)
    │
    │  ✦ 72 块 B200 通过 NVLink 全互联
    │  ✦ 总显存 13.8 TB，总带宽 576 TB/s
    │  ✦ MoE 模型（如 Llama 4 Maverick）7x 吞吐提升
    │  ✦ 整柜交付，液冷散热
    ▼
  GB200 NVL72 (Blackwell Ultra, 2025)
```

### 选型指南

| 使用场景 | 推荐 GPU | 理由 |
|---------|---------|------|
| 小模型推理（7B 以下） | A100 / L40S | 性价比高，显存充足 |
| 中模型推理（70B） | H200 | 141GB 可放下 70B FP16 |
| 大模型推理（405B+） | B200 / GB200 NVL72 | 大显存 + 高带宽 |
| 大模型训练（预训练） | H100 / B200 集群 | 高算力 + NVLink + IB |
| 微调 / LoRA | A100 / H100 | 算力需求适中 |
| 多租户 / 小任务 | H100 MIG | 一卡切 7 分区 |

---

<a id="s03"></a>

## 03 · GPU 互联技术

### NVLink：GPU 间高速互联

NVLink 是 NVIDIA 专有的 GPU 间点对点互联技术，提供远超 PCIe 的带宽。

| NVLink 版本 | 对应 GPU | 单链路带宽 | 链路数 | 总双向带宽 |
|------------|---------|----------|-------|----------|
| NVLink 3.0 | A100 | 50 GB/s | 12 | 600 GB/s |
| NVLink 4.0 | H100 | 50 GB/s | 18 | 900 GB/s |
| NVLink 5.0 | B200 | 100 GB/s | 18 | 1,800 GB/s |

### NVSwitch：全互联拓扑

NVSwitch 是连接多 GPU 的交换芯片，实现 **any-to-any** 全互联。

```
无 NVSwitch（Ring 拓扑）:
  GPU0 ──→ GPU1 ──→ GPU2 ──→ GPU3
    ↑                           │
    └───────────────────────────┘
  问题: GPU0→GPU2 需要经过 GPU1 转发，延迟高

有 NVSwitch（全互联拓扑）:
           ┌──── NVSwitch ────┐
           │                  │
    GPU0 ──┤   任意两个 GPU    ├── GPU2
    GPU1 ──┤   直接通信        ├── GPU3
    GPU4 ──┤   无需转发        ├── GPU6
    GPU5 ──┤                  ├── GPU7
           └──────────────────┘
  优势: 所有 GPU 对之间带宽相同，延迟一致
```

### PCIe：标准总线接口

| PCIe 版本 | 单通道带宽 | x16 双向带宽 | 典型用途 |
|----------|----------|------------|---------|
| PCIe Gen4 | 2 GB/s | 64 GB/s | A100 PCIe |
| PCIe Gen5 | 4 GB/s | 128 GB/s | H100 PCIe |
| PCIe Gen6 | 8 GB/s | 256 GB/s | 下一代 |

> **NVLink vs PCIe**：NVLink 4.0（900 GB/s）是 PCIe Gen5（128 GB/s）的 **7 倍**。
> 因此 **Tensor Parallelism 必须使用 NVLink**，跨 PCIe 做 TP 会严重拖慢训练/推理。

### InfiniBand：跨节点高速网络

InfiniBand（IB）是数据中心高性能计算的标准网络，提供低延迟 RDMA。

| IB 版本 | 速率 | 单端口带宽 | 对应时代 |
|--------|------|----------|---------|
| HDR | 200 Gbps | 25 GB/s | A100 时代 |
| NDR | 400 Gbps | 50 GB/s | H100 时代 |
| XDR | 800 Gbps | 100 GB/s | B200 时代 |

### RoCE（RDMA over Converged Ethernet）

RoCE 是在标准以太网上实现 RDMA 的技术，是 InfiniBand 的替代方案。

| 对比维度 | InfiniBand | RoCE v2 |
|---------|-----------|---------|
| 延迟 | ~1 μs | ~2-5 μs |
| 带宽 | 400-800 Gbps | 100-400 Gbps |
| 成本 | 高（专用交换机） | 中（复用以太网） |
| 拥塞控制 | 硬件 Credit-Based | 需要 ECN + PFC |
| 部署复杂度 | 中 | 高（网络调优） |
| 适用场景 | 超大规模训练 | 中等规模 / 云环境 |

### 节点内 + 节点间拓扑全景

```
单节点 DGX H100 (8×H100 SXM):
┌─────────────────────────────────────────────────┐
│                                                  │
│  GPU0 ←─NVLink 4.0─→ GPU1    GPU2 ←──→ GPU3    │
│    ↕         ↕          ↕        ↕       ↕      │
│  GPU4 ←──────→ GPU5    GPU6 ←──→ GPU7           │
│    │                                      │      │
│    └────────── NVSwitch (全互联) ─────────┘      │
│                                                  │
│  每对 GPU 间: 900 GB/s 双向                       │
│  2× ConnectX-7 (NDR 400Gbps InfiniBand)          │
│  8× NVMe SSD (30TB)                              │
│  2× Intel Xeon CPU + 2TB DDR5                    │
└─────────────────────────────────────────────────┘

多节点集群互联:
┌──────────────┐    IB NDR 400Gbps    ┌──────────────┐
│  Node 0      │◄═══════════════════►│  Node 1      │
│  8×H100 SXM  │    (每节点 8 端口)    │  8×H100 SXM  │
└──────┬───────┘                      └──────┬───────┘
       │         IB Spine Switch              │
       │    ┌──────────────────────┐          │
       └───►│   InfiniBand Fabric  │◄─────────┘
            │   (Fat-Tree 拓扑)    │
       ┌───►│   多级交换机          │◄─────────┐
       │    └──────────────────────┘          │
┌──────┴───────┐                      ┌──────┴───────┐
│  Node 2      │◄═══════════════════►│  Node 3      │
│  8×H100 SXM  │                      │  8×H100 SXM  │
└──────────────┘                      └──────────────┘

总计: 32 × H100 GPU，通过 NVLink（节点内）+ InfiniBand（节点间）互联

并行策略与互联的映射:
  TP (Tensor Parallel)   → NVLink（同节点 GPU 间，带宽敏感）
  PP (Pipeline Parallel) → NVLink 或 IB（节点间，延迟敏感）
  DP (Data Parallel)     → InfiniBand（节点间，批量同步）
  EP (Expert Parallel)   → NVLink + IB（MoE 模型专用）
```

---

<a id="s04"></a>

## 04 · Kubernetes GPU 调度

### NVIDIA GPU Operator：自动化 GPU 栈管理

GPU Operator 以 **Operator 模式** 自动在 K8s 集群中部署和管理完整的 GPU 软件栈。

```
GPU Operator 组件栈:
┌─────────────────────────────────────────┐
│           用户 Pod（AI 工作负载）          │
├─────────────────────────────────────────┤
│  NVIDIA Container Toolkit (nvidia-ctk)  │  ← 容器内 GPU 访问
├─────────────────────────────────────────┤
│  NVIDIA Device Plugin                   │  ← GPU 资源注册到 K8s
├─────────────────────────────────────────┤
│  DCGM Exporter                          │  ← GPU 监控指标导出
├─────────────────────────────────────────┤
│  GPU Feature Discovery (GFD)            │  ← GPU 型号/特性标签
├─────────────────────────────────────────┤
│  NVIDIA Driver (容器化)                  │  ← 自动安装 GPU 驱动
├─────────────────────────────────────────┤
│  Node Feature Discovery (NFD)           │  ← 节点硬件特征发现
└─────────────────────────────────────────┘
```

安装 GPU Operator：

```bash
# 添加 NVIDIA Helm 仓库
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update

# 安装 GPU Operator
helm install gpu-operator nvidia/gpu-operator \
  --namespace gpu-operator \
  --create-namespace \
  --set driver.enabled=true \
  --set toolkit.enabled=true \
  --set devicePlugin.enabled=true \
  --set dcgmExporter.enabled=true \
  --set migManager.enabled=true

# 验证安装
kubectl get pods -n gpu-operator
kubectl get nodes -o json | jq '.items[].status.allocatable["nvidia.com/gpu"]'
```

### Device Plugin：GPU 资源注册

Device Plugin 将物理 GPU 注册为 K8s 可调度资源 `nvidia.com/gpu`。

```
Device Plugin 工作流:
                                       K8s API Server
                                            │
  ┌──────────────┐   gRPC 注册资源           │
  │ NVIDIA       │ ─────────────────→  ┌────┴─────┐
  │ Device       │   "nvidia.com/gpu"  │ kubelet  │
  │ Plugin       │ ←─────────────────  │          │
  │              │   分配 GPU 设备      │  调度器   │
  └──────┬───────┘                     └──────────┘
         │
         │  绑定 GPU 到容器
         ▼
  ┌──────────────┐
  │  容器运行时    │  → 设置 CUDA_VISIBLE_DEVICES
  │  (containerd) │  → 挂载 /dev/nvidia*
  └──────────────┘
```

### GPU 调度策略

#### 独占模式（默认）

一个 Pod 申请 N 个完整 GPU，独占使用。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: llm-inference
spec:
  containers:
  - name: vllm
    image: vllm/vllm-openai:latest
    resources:
      limits:
        nvidia.com/gpu: 2        # 独占 2 块完整 GPU
    env:
    - name: CUDA_VISIBLE_DEVICES
      value: "0,1"
    command: ["python", "-m", "vllm.entrypoints.openai.api_server"]
    args:
    - "--model"
    - "meta-llama/Llama-3.1-70B-Instruct"
    - "--tensor-parallel-size"
    - "2"
    - "--port"
    - "8000"
    ports:
    - containerPort: 8000
```

#### MIG（Multi-Instance GPU）模式

将一块 H100 切分为最多 7 个独立 GPU 实例，每个实例有独立的显存、L2 缓存和计算资源。

```
H100 MIG 切分示例:

完整 H100 (80GB HBM3):
┌─────────────────────────────────────────────────┐
│                  H100 Full GPU                   │
│                132 SM, 80GB                      │
└─────────────────────────────────────────────────┘

7×1g.10gb 切分（7 个小实例）:
┌───────┬───────┬───────┬───────┬───────┬───────┬───────┐
│1g.10gb│1g.10gb│1g.10gb│1g.10gb│1g.10gb│1g.10gb│1g.10gb│
│ 14 SM │ 14 SM │ 14 SM │ 14 SM │ 14 SM │ 14 SM │ 14 SM │
│ 10 GB │ 10 GB │ 10 GB │ 10 GB │ 10 GB │ 10 GB │ 10 GB │
└───────┴───────┴───────┴───────┴───────┴───────┴───────┘

3×2g.20gb + 1×1g.10gb 切分（混合）:
┌───────────────┬───────────────┬───────────────┬───────┐
│   2g.20gb     │   2g.20gb     │   2g.20gb     │1g.10gb│
│   28 SM       │   28 SM       │   28 SM       │ 14 SM │
│   20 GB       │   20 GB       │   20 GB       │ 10 GB │
└───────────────┴───────────────┴───────────────┴───────┘
```

MIG 配置与使用：

```bash
# 启用 MIG 模式
sudo nvidia-smi -i 0 --mig 1

# 创建 MIG 实例（7×1g.10gb）
sudo nvidia-smi mig -i 0 -cgi 19,19,19,19,19,19,19 -C

# 查看 MIG 实例
nvidia-smi mig -i 0 -lgi
nvidia-smi mig -i 0 -lci

# K8s 中使用 MIG 资源
# Device Plugin 会自动发现 MIG 实例并注册为:
#   nvidia.com/mig-1g.10gb
#   nvidia.com/mig-2g.20gb
#   nvidia.com/mig-3g.40gb
```

```yaml
# 使用 MIG 实例的 Pod
apiVersion: v1
kind: Pod
metadata:
  name: small-model-inference
spec:
  containers:
  - name: triton
    image: nvcr.io/nvidia/tritonserver:24.01-py3
    resources:
      limits:
        nvidia.com/mig-1g.10gb: 1   # 申请 1 个 MIG 小实例
```

#### 时分复用（Time-Slicing）

多个 Pod 共享同一块 GPU，通过时间切片轮流使用。

```yaml
# GPU Operator ConfigMap 配置时分复用
apiVersion: v1
kind: ConfigMap
metadata:
  name: time-slicing-config
  namespace: gpu-operator
data:
  any: |-
    version: v1
    flags:
      migStrategy: none
    sharing:
      timeSlicing:
        renameByDefault: false
        failRequestsGreaterThanOne: false
        resources:
        - name: nvidia.com/gpu
          replicas: 4              # 每块 GPU 虚拟为 4 份
```

> **三种 GPU 共享方式对比**：
>
> | 方式 | 隔离性 | 显存隔离 | 性能影响 | 适用场景 |
> |------|-------|---------|---------|---------|
> | 独占 | 完全隔离 | 是 | 无 | 大模型训练/推理 |
> | MIG | 硬件隔离 | 是 | 极小 | 多小模型/多租户 |
> | Time-Slicing | 无隔离 | 否 | 中等 | 开发/测试/轻负载 |

### GPU 拓扑感知调度

```yaml
# 使用 nodeSelector 选择特定 GPU 型号
apiVersion: v1
kind: Pod
metadata:
  name: training-job
spec:
  nodeSelector:
    nvidia.com/gpu.product: "NVIDIA-H100-SXM"
    nvidia.com/gpu.count: "8"
  containers:
  - name: trainer
    image: nvcr.io/nvidia/pytorch:24.01-py3
    resources:
      limits:
        nvidia.com/gpu: 8
```

```python
# Python 代码中检测 GPU 拓扑
import torch
import subprocess

def get_gpu_topology():
    """获取 GPU 拓扑信息"""
    result = subprocess.run(
        ['nvidia-smi', 'topo', '-m'],
        capture_output=True, text=True
    )
    print(result.stdout)

    # 检查 NVLink 连接
    num_gpus = torch.cuda.device_count()
    print(f"可用 GPU 数量: {num_gpus}")
    for i in range(num_gpus):
        props = torch.cuda.get_device_properties(i)
        print(f"GPU {i}: {props.name}, {props.total_mem / 1e9:.1f} GB")

get_gpu_topology()
```

---

<a id="s05"></a>

## 05 · NVIDIA Dynamo：分布式推理编排

### 概述

NVIDIA Dynamo 是 2025 年开源的**分布式推理编排框架**，专为大规模 LLM 推理设计，
解决了传统推理框架在多节点、多 GPU 场景下的调度效率问题。

```
传统推理架构的问题:
┌────────┐    ┌──────────────────────────────┐
│ 客户端  │───→│  Load Balancer (Round Robin)  │
└────────┘    └──────────┬───────────────────┘
                         │  随机分配，不感知:
              ┌──────────┼──────────┐
              ▼          ▼          ▼
          ┌──────┐  ┌──────┐  ┌──────┐
          │vLLM 0│  │vLLM 1│  │vLLM 2│   ← 每个实例独立
          │ 忙碌  │  │ 空闲  │  │ 半满  │   ← 负载不均衡
          └──────┘  └──────┘  └──────┘   ← 缓存不共享

Dynamo 架构:
┌────────┐    ┌──────────────────────────────────────────┐
│ 客户端  │───→│  Dynamo Smart Router                     │
└────────┘    │  ✦ 前缀缓存感知 (prefix-cache aware)      │
              │  ✦ 负载感知 (load-aware)                  │
              │  ✦ KV Cache 全局索引                      │
              └──────────┬───────────────────────────────┘
                         │  智能分配
              ┌──────────┼──────────┐
              ▼          ▼          ▼
          ┌──────┐  ┌──────┐  ┌──────┐
          │Prefill│  │Decode│  │Decode│   ← PD 分离
          │Worker │  │Worker│  │Worker│   ← 角色专化
          └──┬───┘  └──┬───┘  └──┬───┘
             │         │         │
             └─────────┴─────────┘
                  KV Cache 传输
              (NVLink / InfiniBand)
```

### 核心能力详解

#### PD Disaggregation（Prefill/Decode 分离）

```
传统模式（Prefill 和 Decode 混合）:
┌──────────────────────────────────┐
│          单个 GPU                 │
│  ┌─────────┐    ┌─────────────┐ │
│  │ Prefill  │───→│   Decode    │ │   Prefill 是计算密集
│  │ (处理    │    │  (逐 token  │ │   Decode 是内存密集
│  │  prompt) │    │   生成)     │ │   混合运行互相干扰
│  └─────────┘    └─────────────┘ │
└──────────────────────────────────┘

Dynamo PD 分离模式:
┌────────────────┐         ┌────────────────┐
│ Prefill Worker  │  KV$    │ Decode Worker   │
│ (计算优化)      │ ══════► │ (带宽优化)      │
│                │ 传输     │                │
│ ✦ 大 batch     │         │ ✦ 小 batch     │
│ ✦ 高 GPU 利用率 │         │ ✦ 高 MBU       │
│ ✦ 适合 H100    │         │ ✦ 适合 H200    │
└────────────────┘         └────────────────┘
```

> **为什么要分离？**
> - Prefill 阶段：处理完整 prompt，**计算密集**，GPU 利用率高
> - Decode 阶段：逐 token 生成，**内存带宽密集**，GPU 计算利用率 < 10%
> - 混合运行时，长 Prefill 会阻塞 Decode，导致 TTFT / TPOT 都变差
> - 分离后可以针对不同阶段选择最优硬件和配置

#### Smart Routing：智能路由

```python
# Dynamo 智能路由的核心逻辑（简化伪代码）
class DynamoRouter:
    def route_request(self, request):
        prompt_hash = self.compute_prefix_hash(request.prompt)

        # 1. 前缀缓存匹配：找到已缓存相同前缀的 worker
        cached_worker = self.kv_cache_index.lookup(prompt_hash)
        if cached_worker and cached_worker.load < 0.8:
            return cached_worker  # 缓存命中，直接复用

        # 2. 负载感知：选择负载最低的 worker
        available_workers = self.get_workers_by_load()
        best_worker = min(available_workers, key=lambda w: w.queue_depth)

        # 3. 考虑 KV Cache 传输成本
        if cached_worker:
            transfer_cost = self.estimate_transfer_cost(
                cached_worker, best_worker, request.prompt_length
            )
            if transfer_cost < best_worker.queue_wait_time:
                return cached_worker  # 传输比排队快

        return best_worker
```

#### KV Cache 分层 Offloading

```
KV Cache 分层存储:
                    ┌─────────────────┐
  热数据 (活跃请求)  │    GPU HBM      │  容量: 80-192 GB
  访问延迟: ~ns     │    最快          │  带宽: 2-8 TB/s
                    ├─────────────────┤
  温数据 (最近使用)  │    CPU DRAM     │  容量: 512GB-2TB
  访问延迟: ~μs     │    中速          │  带宽: ~200 GB/s
                    ├─────────────────┤
  冷数据 (可复用)    │    NVMe SSD     │  容量: 10-30 TB
  访问延迟: ~ms     │    最慢          │  带宽: ~10 GB/s
                    └─────────────────┘

  Dynamo 自动管理 KV Cache 在三层间的迁移:
  - 新请求 Prefill → KV Cache 写入 GPU HBM
  - 请求完成 → KV Cache 降级到 CPU DRAM（保留以备复用）
  - DRAM 满 → 进一步降级到 SSD 或驱逐
  - 新请求匹配已缓存前缀 → 从 DRAM/SSD 加载回 GPU
```

#### Wide Expert Parallel（MoE 模型优化）

```
MoE (Mixture of Experts) 模型的专家并行:

传统 EP（每个 GPU 放部分专家）:
  GPU0: Expert 0,1    GPU1: Expert 2,3    GPU2: Expert 4,5 ...
  问题: 每个 token 只激活 2/16 专家，大部分 GPU 空闲

Dynamo Wide EP（跨更多 GPU 分布专家）:
  GPU0: Expert 0    GPU1: Expert 1    GPU2: Expert 2  ...  GPU15: Expert 15
  优势:
  - 每个专家独占 GPU → 更大 batch → 更高利用率
  - NVLink 5.0 提供足够带宽支持 token 路由
  - GB200 NVL72 上 MoE 模型吞吐提升 7x
```

### Dynamo 与推理引擎的关系

```
Dynamo 是编排层，不是推理引擎:

┌─────────────────────────────────────────┐
│            Dynamo 编排层                 │
│  ┌─────────┐ ┌────────┐ ┌───────────┐  │
│  │ Router  │ │ KV$    │ │ Scheduler │  │
│  │ 路由    │ │ 管理器  │ │ 调度器    │  │
│  └─────────┘ └────────┘ └───────────┘  │
├─────────────────────────────────────────┤
│            推理引擎（可插拔）              │
│  ┌──────┐  ┌───────┐  ┌─────────────┐  │
│  │ vLLM │  │SGLang │  │TensorRT-LLM │  │
│  └──────┘  └───────┘  └─────────────┘  │
└─────────────────────────────────────────┘

Dynamo 负责: 请求路由、PD 分离、KV Cache 管理、多节点编排
推理引擎负责: 单节点/单 GPU 上的高效推理执行
```

---

<a id="s06"></a>

## 06 · llm-d：Kubernetes 原生推理栈

### 核心理念

llm-d 的目标是在 Kubernetes 上实现 **SOTA（State-of-the-Art）推理性能**，
将 NVIDIA Dynamo 的高级推理能力与 K8s 云原生生态深度整合。

```
llm-d 架构:
┌──────────────────────────────────────────────────────────┐
│                      Gateway API                         │
│              (HTTPRoute + InferencePool)                  │
├──────────────────────────────────────────────────────────┤
│                  Endpoint Picker (EPP)                    │
│  ┌──────────────┐ ┌─────────────┐ ┌──────────────────┐  │
│  │ 前缀缓存感知  │ │ 负载均衡     │ │ SLO 感知调度     │  │
│  │ 路由         │ │ (加权选择)   │ │ (延迟/吞吐目标)  │  │
│  └──────────────┘ └─────────────┘ └──────────────────┘  │
├──────────────────────────────────────────────────────────┤
│                  推理后端 (InferencePool)                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ vLLM Pod │  │ vLLM Pod │  │ vLLM Pod │  ...          │
│  │ (Prefill)│  │ (Decode) │  │ (Decode) │               │
│  └──────────┘  └──────────┘  └──────────┘               │
├──────────────────────────────────────────────────────────┤
│  K8s 基础设施: HPA + KEDA + GPU Operator + Prometheus    │
└──────────────────────────────────────────────────────────┘
```

### 四大主题

#### Intelligent Routing：智能路由

```yaml
# llm-d InferencePool 定义
apiVersion: inference.networking.x-k8s.io/v1alpha2
kind: InferencePool
metadata:
  name: llama-70b-pool
spec:
  targetPortNumber: 8000
  selector:
    app: llama-70b
  endpointPickerConfig:
    extensionRef:
      name: llm-d-epp        # 自定义 Endpoint Picker
      group: ""
      kind: Service
---
# HTTPRoute 路由规则
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: llm-route
spec:
  parentRefs:
  - name: llm-gateway
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /v1/chat/completions
    backendRefs:
    - group: inference.networking.x-k8s.io
      kind: InferencePool
      name: llama-70b-pool
```

#### KV Cache Management：全局 KV Cache 管理

```
llm-d KV Cache 全局索引:
┌─────────────────────────────────────────────┐
│           Global KV Cache Index              │
│  ┌─────────────────────────────────────┐    │
│  │ Prefix Hash → (Pod, GPU, Offset)    │    │
│  │ "You are a helpful" → (pod-0, gpu0) │    │
│  │ "Summarize the"     → (pod-2, gpu1) │    │
│  └─────────────────────────────────────┘    │
└───────────────┬─────────────────────────────┘
                │  路由决策
    ┌───────────┼───────────┐
    ▼           ▼           ▼
┌──────┐   ┌──────┐   ┌──────┐
│Pod 0 │   │Pod 1 │   │Pod 2 │
│Local │   │Local │   │Local │
│KV $  │   │KV $  │   │KV $  │
└──────┘   └──────┘   └──────┘
```

#### Large Model Serving：PD 分离 + Expert Parallel

```yaml
# Prefill Worker 部署
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llama-70b-prefill
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: llama-70b
        role: prefill
    spec:
      containers:
      - name: vllm
        image: vllm/vllm-openai:latest
        resources:
          limits:
            nvidia.com/gpu: 4
        args:
        - "--model=meta-llama/Llama-3.1-70B-Instruct"
        - "--tensor-parallel-size=4"
        - "--enable-disagg=prefill"
---
# Decode Worker 部署
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llama-70b-decode
spec:
  replicas: 4
  template:
    metadata:
      labels:
        app: llama-70b
        role: decode
    spec:
      containers:
      - name: vllm
        image: vllm/vllm-openai:latest
        resources:
          limits:
            nvidia.com/gpu: 4
        args:
        - "--model=meta-llama/Llama-3.1-70B-Instruct"
        - "--tensor-parallel-size=4"
        - "--enable-disagg=decode"
```

#### Operational Excellence：运维卓越

```yaml
# 基于 GPU 利用率的 HPA 自动扩缩容
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: llm-inference-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: llama-70b-decode
  minReplicas: 2
  maxReplicas: 16
  metrics:
  - type: Pods
    pods:
      metric:
        name: DCGM_FI_DEV_GPU_UTIL   # GPU 利用率
      target:
        type: AverageValue
        averageValue: "75"            # 目标 75% 利用率
  - type: Pods
    pods:
      metric:
        name: vllm_pending_requests   # 排队请求数
      target:
        type: AverageValue
        averageValue: "10"            # 超过 10 个排队就扩容
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Pods
        value: 2
        periodSeconds: 120
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Pods
        value: 1
        periodSeconds: 300
```

---

<a id="s07"></a>

## 07 · 云 vs 自建 GPU 集群

### 全面对比

| 维度 | 云 GPU (AWS/GCP/Azure) | 自建集群 |
|------|----------------------|---------|
| 启动成本 | 低（按需付费） | 高（硬件采购 + 机房） |
| 长期成本（3年） | 高（持续支出） | 低（约 18 个月回本） |
| 弹性扩展 | 高（分钟级） | 低（采购周期数月） |
| GPU 可用性 | 受供应约束（常缺货） | 采购到位后确保可用 |
| 运维复杂度 | 低（云托管） | 高（自建团队） |
| 数据安全 | 依赖云厂商 | 完全自主可控 |
| 网络互联 | 受限于云商方案 | 自定义（IB/RoCE） |
| 定制化 | 有限 | 完全灵活 |

### 成本分析

```python
# GPU 集群成本对比计算
def cost_comparison():
    """3 年 TCO 对比: 云 vs 自建（8×H100 节点）"""

    # ====== 云 GPU 成本（以 AWS p5.48xlarge 为例）======
    cloud_hourly = 98.32          # 美元/小时（按需价格）
    cloud_reserved_hourly = 60.0  # 1 年预留实例
    cloud_spot_hourly = 35.0      # Spot 实例（可能被中断）

    hours_per_year = 8760
    years = 3

    cloud_ondemand_3y = cloud_hourly * hours_per_year * years
    cloud_reserved_3y = cloud_reserved_hourly * hours_per_year * years
    cloud_spot_3y = cloud_spot_hourly * hours_per_year * years

    print(f"云 GPU 3 年成本:")
    print(f"  按需:    ${cloud_ondemand_3y:>12,.0f}")
    print(f"  预留(1y): ${cloud_reserved_3y:>12,.0f}")
    print(f"  Spot:    ${cloud_spot_3y:>12,.0f}")

    # ====== 自建集群成本 ======
    hardware = 400_000            # DGX H100 硬件
    networking = 50_000           # InfiniBand 交换机 + 线缆
    datacenter = 30_000 * years   # 机柜 + 电力 + 制冷（年费用）
    staff = 80_000 * years        # 运维人员分摊成本
    total_self = hardware + networking + datacenter + staff

    print(f"\n自建集群 3 年成本:")
    print(f"  硬件:    ${hardware:>12,.0f}")
    print(f"  网络:    ${networking:>12,.0f}")
    print(f"  数据中心: ${datacenter:>12,.0f}")
    print(f"  运维人力: ${staff:>12,.0f}")
    print(f"  总计:    ${total_self:>12,.0f}")

    print(f"\n节省比例（vs 云按需）: {(1 - total_self/cloud_ondemand_3y)*100:.0f}%")

cost_comparison()
# 输出:
# 云 GPU 3 年成本:
#   按需:    $  2,583,826
#   预留(1y): $  1,576,800
#   Spot:    $    919,800
#
# 自建集群 3 年成本:
#   硬件:    $    400,000
#   网络:    $     50,000
#   数据中心: $     90,000
#   运维人力: $    240,000
#   总计:    $    780,000
#
# 节省比例（vs 云按需）: 70%
```

### 混合策略

```
最佳实践: 常驻负载自建 + 峰值弹性上云

  负载曲线:
  请求量
    │      ╱╲
    │     ╱  ╲        ╱╲
    │    ╱    ╲   ╱╲ ╱  ╲
    │───╱──────╲─╱──╳────╲───────  ← 峰值溢出 → 云 GPU
    │  ╱        ╳   │     ╲
    │─╱─────────╱───╱──────╲─────  ← 基线负载 → 自建集群
    │╱         ╱   ╱        ╲
    └──────────────────────────→ 时间

  策略:
  ┌──────────────────────────────────────────┐
  │ 基线负载（日常 70%）→ 自建 GPU 集群        │
  │  - 固定成本，利用率高                      │
  │  - InfiniBand 高速互联                    │
  │  - 数据不出内网                            │
  ├──────────────────────────────────────────┤
  │ 峰值溢出（偶发 30%）→ 云 GPU               │
  │  - Spot Instance 降低成本                 │
  │  - 用完即释放                              │
  │  - 可跨多云分散风险                         │
  ├──────────────────────────────────────────┤
  │ 实验/探索 → 云 GPU 按需                    │
  │  - 新模型验证                              │
  │  - 短期大算力需求                           │
  └──────────────────────────────────────────┘
```

### 云 GPU 选型建议

| 云厂商 | GPU 实例 | GPU 型号 | 特点 |
|-------|---------|---------|------|
| AWS | p5.48xlarge | 8×H100 SXM | 最成熟的 GPU 云 |
| AWS | p5e.48xlarge | 8×H200 | 最新，供应紧张 |
| GCP | a3-highgpu-8g | 8×H100 | Jupiter 网络优化 |
| Azure | ND H100 v5 | 8×H100 | IB 互联 |
| CoreWeave | 多种 | H100/H200/B200 | GPU 原生云，性价比高 |
| Lambda | 多种 | H100/H200 | 简单易用，开发者友好 |

```bash
# AWS 上启动 GPU 实例
aws ec2 run-instances \
  --instance-type p5.48xlarge \
  --image-id ami-xxxx \
  --key-name my-key \
  --placement "GroupName=my-cluster-pg,Strategy=cluster" \
  --network-interfaces "NetworkCardIndex=0,DeviceIndex=0,Groups=[sg-xxx],SubnetId=subnet-xxx" \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=gpu-node-0}]'

# 使用 Spot Instance 降低成本
aws ec2 request-spot-instances \
  --spot-price "50.00" \
  --instance-count 4 \
  --type "one-time" \
  --launch-specification '{
    "InstanceType": "p5.48xlarge",
    "ImageId": "ami-xxxx"
  }'
```

---

<a id="s08"></a>

## 08 · GPU 监控与成本优化

### nvidia-smi：基础监控

```bash
# 基础 GPU 状态查看
nvidia-smi

# 持续监控（每 1 秒刷新）
nvidia-smi -l 1

# 查询特定指标
nvidia-smi --query-gpu=index,name,temperature.gpu,utilization.gpu,\
utilization.memory,memory.total,memory.used,memory.free,power.draw \
--format=csv,noheader,nounits

# 输出示例:
# 0, NVIDIA H100 SXM, 45, 87, 62, 81920, 65200, 16720, 410
# 1, NVIDIA H100 SXM, 43, 92, 71, 81920, 72000, 9920, 425

# 查看 GPU 进程
nvidia-smi pmon -i 0 -s um -d 1

# 查看 NVLink 状态和带宽
nvidia-smi nvlink -s -i 0
nvidia-smi nvlink -gt d -i 0
```

### DCGM（Data Center GPU Manager）：企业级监控

```bash
# 安装 DCGM
sudo apt-get install -y datacenter-gpu-manager

# 启动 DCGM 服务
sudo systemctl start nvidia-dcgm
sudo systemctl enable nvidia-dcgm

# 查看 GPU 健康状态
dcgmi health -c -g 0

# 运行诊断
dcgmi diag -r 3 -g 0  # Level 3 深度诊断

# 查看详细指标
dcgmi dmon -e 155,156,203,204,1001,1002,1003,1004 -d 1000
# 155: SM 利用率
# 156: 内存利用率
# 203: GPU 温度
# 204: 功耗
# 1001-1004: NVLink 吞吐
```

### Prometheus + Grafana 集成

```yaml
# DCGM Exporter 部署（通常由 GPU Operator 自动部署）
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: dcgm-exporter
  namespace: gpu-operator
spec:
  selector:
    matchLabels:
      app: dcgm-exporter
  template:
    metadata:
      labels:
        app: dcgm-exporter
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9400"
    spec:
      containers:
      - name: dcgm-exporter
        image: nvcr.io/nvidia/k8s/dcgm-exporter:3.3.5-3.4.1-ubuntu22.04
        ports:
        - containerPort: 9400
          name: metrics
        securityContext:
          privileged: true
        volumeMounts:
        - name: device-dir
          mountPath: /dev
      volumes:
      - name: device-dir
        hostPath:
          path: /dev
---
# Prometheus ServiceMonitor
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dcgm-exporter
spec:
  selector:
    matchLabels:
      app: dcgm-exporter
  endpoints:
  - port: metrics
    interval: 15s
```

**关键监控指标**：

| Prometheus 指标 | 含义 | 告警阈值 |
|----------------|------|---------|
| `DCGM_FI_DEV_GPU_UTIL` | GPU 计算利用率 | < 30% 预警（浪费） |
| `DCGM_FI_DEV_FB_USED` | 显存使用量 | > 95% 预警（OOM 风险） |
| `DCGM_FI_DEV_GPU_TEMP` | GPU 温度 | > 83°C 告警 |
| `DCGM_FI_DEV_POWER_USAGE` | GPU 功耗 | > 700W 告警（H100） |
| `DCGM_FI_DEV_MEM_CLOCK` | 显存频率 | 下降表示降频 |
| `DCGM_FI_DEV_ECC_DBE_VOL` | ECC 双位错误 | > 0 立即告警 |
| `DCGM_FI_DEV_NVLINK_CRC_FLIT_ERROR` | NVLink CRC 错误 | > 0 告警 |
| `DCGM_FI_DEV_XID_ERRORS` | XID 错误 | 特定 XID 需处理 |

```python
# Grafana Dashboard 的 PromQL 查询示例

# GPU 利用率（按节点聚合）
avg by (node) (DCGM_FI_DEV_GPU_UTIL{pod=~".*"})

# 显存使用率
DCGM_FI_DEV_FB_USED / DCGM_FI_DEV_FB_FREE * 100

# GPU 功耗热力图
DCGM_FI_DEV_POWER_USAGE{gpu=~".*"}

# 推理吞吐（结合 vLLM 指标）
rate(vllm:num_generation_tokens_total[5m])

# 排队请求数
vllm:num_requests_waiting
```

### 成本优化策略

```
GPU 成本优化策略全景:

┌─────────────────────────────────────────────────────────┐
│                    模型层优化                             │
│  ┌─────────────┐ ┌──────────────┐ ┌──────────────────┐  │
│  │ 量化         │ │ 蒸馏          │ │ 稀疏化 / 剪枝    │  │
│  │ FP16→INT8   │ │ 大模型→小模型  │ │ 减少计算量       │  │
│  │ GPU 需求 ↓50%│ │ GPU 需求 ↓80%│ │ GPU 需求 ↓30-50%│  │
│  └─────────────┘ └──────────────┘ └──────────────────┘  │
├─────────────────────────────────────────────────────────┤
│                    服务层优化                             │
│  ┌─────────────┐ ┌──────────────┐ ┌──────────────────┐  │
│  │ Batch 优化   │ │ 前缀缓存      │ │ PD 分离          │  │
│  │ 连续批处理    │ │ 减少重复计算   │ │ 硬件利用率 ↑     │  │
│  │ 吞吐 ↑3-5x  │ │ TTFT ↓50%    │ │ GPU 利用率 ↑40% │  │
│  └─────────────┘ └──────────────┘ └──────────────────┘  │
├─────────────────────────────────────────────────────────┤
│                    基础设施层优化                          │
│  ┌─────────────┐ ┌──────────────┐ ┌──────────────────┐  │
│  │ 自动扩缩容   │ │ Spot Instance│ │ MIG / 共享       │  │
│  │ 低峰缩容     │ │ 成本 ↓50-70% │ │ 提高利用率       │  │
│  │ 避免浪费     │ │ 容忍中断     │ │ 小任务不独占      │  │
│  └─────────────┘ └──────────────┘ └──────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

```python
# 量化对 GPU 需求的影响
def quantization_impact():
    """不同量化精度对 GPU 资源需求的对比"""
    model_params = 70  # 70B 参数

    configs = [
        ("FP32",  4.0,  "需要多卡"),
        ("FP16",  2.0,  "2×H100 或 1×H200"),
        ("BF16",  2.0,  "同 FP16"),
        ("INT8",  1.0,  "1×H100"),
        ("FP8",   1.0,  "1×H100（Tensor Core 加速）"),
        ("INT4",  0.5,  "1×A100-80GB"),
        ("FP4",   0.5,  "1×A100-80GB（B200 加速）"),
    ]

    print(f"{'精度':<8} {'每参数字节':<12} {'模型大小':<12} {'推荐硬件'}")
    print("-" * 60)
    for precision, bytes_per_param, hardware in configs:
        model_size = model_params * bytes_per_param
        print(f"{precision:<8} {bytes_per_param:<12.1f} {model_size:<12.0f}GB {hardware}")

quantization_impact()
# 输出:
# 精度     每参数字节     模型大小      推荐硬件
# ------------------------------------------------------------
# FP32     4.0          280         GB 需要多卡
# FP16     2.0          140         GB 2×H100 或 1×H200
# BF16     2.0          140         GB 同 FP16
# INT8     1.0          70          GB 1×H100
# FP8      1.0          70          GB 1×H100（Tensor Core 加速）
# INT4     0.5          35          GB 1×A100-80GB
# FP4      0.5          35          GB 1×A100-80GB（B200 加速）
```

### GPU 故障排查

```bash
# 常见 XID 错误及处理
# XID 31: GPU 内存页错误 → 通常需要重启
# XID 43: GPU 已从总线上掉落 → 硬件问题，需更换
# XID 48: 双位 ECC 错误 → 显存硬件故障
# XID 63: ECC 页面退休过多 → 需更换 GPU
# XID 79: GPU 已从总线上掉落（软件恢复失败） → 重启节点

# 检查 GPU 错误
nvidia-smi -q -d ECC,RETIRED_PAGES,TEMPERATURE

# 查看 dmesg 中的 GPU 相关错误
dmesg | grep -i "nvidia\|nvrm\|xid"

# GPU 重置（尝试恢复）
sudo nvidia-smi -r -i 0

# 检查 PCIe 链路状态
sudo lspci -vvv -s $(nvidia-smi --query-gpu=pci.bus_id --format=csv,noheader | head -1) | grep -i "lnksta\|width\|speed"
```

---

<a id="s09"></a>

## 09 · 知识图谱

```
GPU 基础设施与集群编排 知识体系:

                        GPU 基础设施
                            │
            ┌───────────────┼───────────────┐
            │               │               │
        硬件架构          互联技术        软件栈
            │               │               │
    ┌───────┼───────┐   ┌───┼───┐     ┌─────┼─────┐
    │       │       │   │   │   │     │     │     │
  CUDA    Tensor   HBM  NV  IB  RoCE  驱动  CUDA  容器
  Core    Core          Link            ↓   Runtime
    │       │       │   │   │         GPU
    │   ┌───┴───┐   │   │   │       Operator
    │   │精度类型│   │   │   │         │
    │   FP16/FP8│   │   │   │     ┌───┴───┐
    │   BF16/FP4│   │   │   │   Device  DCGM
    │   └───────┘   │   │   │   Plugin  Exporter
    │               │   │   │
    ▼               ▼   ▼   ▼
  GPU 代际演进                集群编排
  A100→H100→H200→B200        │
                        ┌─────┼──────┐
                        │     │      │
                      K8s    Dynamo  llm-d
                      调度    编排    K8s原生
                        │     │      │
                    ┌───┤   ┌─┤    ┌─┤
                    │   │   │ │    │ │
                  独占 MIG  PD KV$  EPP HPA
                  时分      分离    Gateway
                  复用      路由    API
                            EP

                    ┌─────────────┐
                    │ 运维与优化    │
                    ├─────────────┤
                    │ 云 vs 自建   │
                    │ 混合策略     │
                    │ 成本分析     │
                    │ 量化优化     │
                    │ 监控告警     │
                    │ 故障排查     │
                    └─────────────┘
```

---

> **22.06 核心要点回顾**：
> 1. GPU 算力由 **CUDA Core（通用计算）+ Tensor Core（矩阵加速）** 构成，HBM 带宽决定推理上限
> 2. GPU 代际从 A100→H100→H200→B200 演进，**每代在带宽/显存/精度/互联上全面升级**
> 3. **NVLink 用于节点内 GPU 互联，InfiniBand 用于节点间**，TP 必须走 NVLink
> 4. K8s 通过 **GPU Operator + Device Plugin** 管理 GPU，支持独占/MIG/时分复用三种模式
> 5. **Dynamo 是分布式推理编排层**，核心能力：PD 分离、智能路由、KV Cache 分层、Wide EP
> 6. **llm-d 将 Dynamo 能力融入 K8s 原生体系**，基于 Gateway API + 自定义 EPP
> 7. 自建 vs 云 GPU 的最佳实践是**混合策略**：常驻自建 + 峰值上云
> 8. GPU 监控以 **DCGM + Prometheus + Grafana** 为核心，关注利用率/温度/ECC/功耗

---

[← 上一篇 · 分布式训练与参数高效微调](Day05-分布式训练与参数高效微调.md) · [本单元目录](../../CATALOG.md#unit-22) · [下一篇 · LLMOps 与边缘部署 →](Day07-LLMOps生产运维与边缘部署.md)
