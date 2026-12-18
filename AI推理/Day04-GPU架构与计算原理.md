# GPU 计算单元与显存带宽

[首页](../README.md) / [课程目录](../CATALOG.md) / [20 大模型推理原理](../CATALOG.md#unit-20) · 第 04 课

> **学习目标**　为什么有时算力没有用满，生成速度仍然上不去？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 为什么推理工程师需要理解 GPU 架构](#s01)
- [02 · GPU vs CPU：为什么 GPU 快 300 倍](#s02)
- [03 · GPU 硬件架构（以 NVIDIA 为主）](#s03)
- [04 · GPU 显存层级：速度与容量的金字塔](#s04)
- [05 · Compute-bound vs Memory-bound（核心中的核心）](#s05)
- [06 · Tensor Core：矩阵乘法的专用硬件](#s06)
- [07 · NVLink 与多卡通信](#s07)
- [08 · nvidia-smi 指标解读](#s08)
- [09 · 和推理部署的连接](#s09)
- [10 · 本章小结](#s10)

</details>

<a id="s01"></a>

## 01 · 为什么推理工程师需要理解 GPU 架构

你不需要写 CUDA 代码。推理引擎（vLLM、SGLang、TensorRT-LLM）已经帮你封装好了。但你必须理解 GPU 硬件的基本原理，否则遇到以下场景你会完全没有方向：

**场景 1**：`nvidia-smi` 显示 GPU 利用率只有 30%，老板问你"GPU 是不是浪费了"。
- 你需要知道：GPU Util 30% 不一定代表浪费。Decode 阶段是 memory-bound，GPU 在等数据从显存搬过来，计算单元空闲是正常的。

**场景 2**：TPOT（每 token 输出时间）偏高，你要判断是该换更强的 GPU 还是该做量化。
- 你需要知道：Decode 阶段是 memory-bandwidth 瓶颈，换一块算力更强但带宽没变的卡没用。量化可以减少搬运的数据量，反而更有效。

**场景 3**：用了 tensor_parallel_size=2 把模型拆到两张卡上，但速度只快了 20% 而不是 100%。
- 你需要知道：两张卡之间的通信走的是 PCIe 还是 NVLink，带宽差 10 倍以上。通信开销可能把并行收益吃掉了。

**类比**：你作为 K8s 工程师，不需要会写 Linux 内核代码，但你必须理解 [Cgroup](../DevOps/操作系统/Cgroup.md)、namespace、[调度器打分机制](../DevOps/kubernetes/Scheduler打分机制.md)。同理，推理工程师不需要写 GPU kernel，但必须理解 SM、显存层级、compute-bound vs memory-bound。

---

<a id="s02"></a>

## 02 · GPU vs CPU：为什么 GPU 快 300 倍

20.01 给了结论：A100 的 FP16 算力是 CPU 的 300 倍以上。这一节解释为什么。

**两种设计哲学**：

```
CPU（Intel Xeon 8380）                    GPU（NVIDIA A100）
┌─────────────────────────┐          ┌─────────────────────────┐
│ 分支预测 | 乱序执行 | 大缓存 │          │ SM SM SM SM SM SM SM SM │
│ ┌─────┐ ┌──────┐ ┌────┐ │          │ SM SM SM SM SM SM SM SM │
│ │复杂  │ │复杂   │ │30MB│ │          │ SM SM SM SM SM SM SM SM │
│ │控制  │ │流水线 │ │ L3 │ │          │ ... 共 108 个 SM ...     │
│ └─────┘ └──────┘ └────┘ │          │ 每 SM: 64 CUDA Core     │
│ 核心数：40                │          │ 总计 6912 CUDA + 432    │
│ 每个核心极强，适合复杂逻辑  │          │ Tensor Core，数量碾压    │
└─────────────────────────┘          └─────────────────────────┘
  大量晶体管 → 控制逻辑、缓存           大量晶体管 → 算力单元
  少量核心，每个都"聪明"                大量核心，每个都"简单"
```

**类比**：

```
CPU = 4 个米其林大厨
  - 每个人能独立完成任何复杂菜品
  - 松露、分子料理、创意菜都能做
  - 但一次只能做 4 道菜

GPU = 3000 个流水线工人
  - 每个人只会做一个简单动作（切菜/装盘/浇汁）
  - 但 3000 个人同时干，一小时出 3000 份标准套餐
  - 让他们做创意菜？不行，只能做标准化流程
```

**为什么矩阵乘法天然适合 GPU**：

回顾 20.01：推理 = 矩阵乘法。矩阵 C = A x B 中，C 的每个元素的计算互不依赖：

```
C[0][0] = A第0行 · B第0列    ← 可以同时算
C[0][1] = A第0行 · B第1列    ← 可以同时算
C[1][0] = A第1行 · B第0列    ← 可以同时算
C[1][1] = A第1行 · B第1列    ← 可以同时算
...
```

如果结果矩阵有 4096 x 4096 = 1600 万个元素，GPU 可以同时算几千个，CPU 同时只能算几十个。这就是 300 倍差距的来源。

**SIMT 执行模型**：

GPU 采用 SIMT（Single Instruction, Multiple Threads）模式——一条指令，成千上万个线程同时执行，每个线程处理不同的数据。这和 CPU 的 SIMD（一条指令处理一小批数据）类似，但规模大得多。

**代价**：GPU 核心不擅长分支和顺序逻辑。如果代码里大量 if-else，不同线程走不同分支，GPU 效率急剧下降。好在矩阵乘法几乎没有分支。

---

<a id="s03"></a>

## 03 · GPU 硬件架构（以 NVIDIA 为主）

理解 GPU 的层级结构，才能理解"SM 利用率""共享内存""warp 调度"这些概念。

**整体层级**：

```
GPU 芯片
├── GPC (Graphics Processing Cluster) × N
│   ├── TPC (Texture Processing Cluster) × M
│   │   ├── SM (Streaming Multiprocessor)    ← 核心计算单元
│   │   └── SM
│   └── TPC
│       ├── SM
│       └── SM
├── L2 Cache（全局共享）
├── HBM 控制器（连接显存）
└── NVLink / PCIe 接口（连接其他 GPU 或 CPU）
```

GPC 和 TPC 是中间的组织层级，作为部署工程师你只需要关注两个层面：**SM（计算单元）** 和 **显存层级**。

**SM（Streaming Multiprocessor）—— 最核心的计算单元**：

```
一个 SM 的内部结构（以 A100 为例）
┌──────────────────────────────────────────┐
│                  SM                       │
│  ┌────────────────────────────────────┐  │
│  │ CUDA Cores × 64 (FP32/INT32 运算)  │  │
│  ├────────────────────────────────────┤  │
│  │ Tensor Cores × 4 (矩阵乘累加)      │  │
│  ├────────────────────────────────────┤  │
│  │ Shared Memory / L1 Cache  192 KB   │  │
│  ├────────────────────────────────────┤  │
│  │ Register File  256 KB (线程私有)    │  │
│  ├────────────────────────────────────┤  │
│  │ Warp Scheduler × 4 (32线程/warp)   │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

各组件的作用：

| 组件 | 作用 | 类比 |
|------|------|------|
| CUDA Cores | 执行单个浮点运算（加/乘） | 工厂里的一个工位 |
| Tensor Cores | 执行矩阵乘累加（一次算一整块） | 工厂里的自动化生产线 |
| Shared Memory | SM 内线程共享的高速缓存 | 工位旁的工具架 |
| Register File | 每个线程私有的最快存储 | 工人手里正在操作的零件 |
| Warp Scheduler | 调度 32 个线程为一组执行 | 车间主任分配任务 |

**Warp 的概念**：GPU 不是一个线程一个线程调度的，而是 32 个线程编成一组（Warp），同时执行同一条指令。这就是 SIMT 的含义。如果 32 个线程中有的走 if 分支，有的走 else 分支，GPU 必须把两个分支都执行一遍（warp divergence），效率减半。

**主流推理 GPU 规格对比**：

| GPU | 架构 | SM 数 | CUDA Cores | Tensor Cores | 显存 | 显存带宽 | FP16 TFLOPS |
|-----|------|-------|------------|-------------|------|---------|-------------|
| A100 80GB | Ampere | 108 | 6912 | 432 | 80 GB HBM2e | 2039 GB/s | 312 |
| H100 80GB | Hopper | 132 | 16896 | 528 | 80 GB HBM3 | 3352 GB/s | 989 |
| H200 | Hopper | 132 | 16896 | 528 | 141 GB HBM3e | 4800 GB/s | 989 |
| L40S | Ada | 142 | 18176 | 568 | 48 GB GDDR6X | 864 GB/s | 366 |
| A10 | Ampere | 72 | 9216 | 288 | 24 GB GDDR6 | 600 GB/s | 125 |

**读表技巧**：

- **显存容量**决定能装多大的模型（权重 + KV Cache）
- **显存带宽**决定 decode 阶段的速度上限（后面第五节详解）
- **FP16 TFLOPS**决定 prefill 阶段的速度上限
- H100 相比 A100：算力涨了 3.2 倍，带宽涨了 1.6 倍。这意味着 H100 在 decode 阶段的提升没有数字上看起来那么大
- H200 相比 H100：算力没变，但显存从 80 GB 涨到 141 GB，带宽从 3352 涨到 4800 GB/s——专门为 LLM 推理优化的卡
- L40S 和 A10 的带宽远低于 A100/H100，decode 速度会慢很多，但价格也低很多

---

<a id="s04"></a>

## 04 · GPU 显存层级：速度与容量的金字塔

和 Linux 的内存层级一模一样的思路：越快的存储越贵、容量越小，越慢的存储越便宜、容量越大。

```
                    /\
                   /  \
                  / 寄 \          最快 ~TB/s 级别
                 / 存器 \         每线程几 KB
                /________\
               /          \
              / Shared Mem \      ~100 TB/s（聚合）
             /  / L1 Cache  \     每 SM 128-256 KB
            /______________\
           /                \
          /    L2 Cache      \    ~10 TB/s
         /   40-60 MB 全局共享  \
        /____________________\
       /                      \
      /     HBM（主显存）        \   600-4800 GB/s
     /     24-141 GB            \   模型权重、KV Cache 存这里
    /__________________________\
   /                            \
  /   系统内存 / CPU RAM           \  ~64 GB/s (PCIe)
 /   通过 PCIe 连接，极慢            \
/________________________________\
```

**对应 Linux 内存层级**：

| GPU 层级 | Linux 类比 | 延迟量级 | 典型容量 |
|---------|-----------|---------|---------|
| 寄存器 | CPU 寄存器 | ~1 周期 | KB 级 |
| Shared Mem / L1 | CPU L1 Cache | ~10 周期 | 128-256 KB/SM |
| L2 Cache | CPU L2/L3 Cache | ~100 周期 | 40-60 MB |
| HBM | 系统内存 (RAM) | ~300 周期 | 24-141 GB |
| 系统内存 (通过 PCIe) | 磁盘 (SSD) | ~10000 周期 | 数百 GB-TB |

**核心洞察**：

GPU 的计算速度快到"无聊"的程度。A100 每秒可以做 312 万亿次 FP16 运算，但 HBM 每秒只能搬运 2039 GB 数据。对于 LLM 推理的 decode 阶段，GPU 大部分时间在**等数据从 HBM 搬到 SM 里**，计算单元是空闲的。

这就好比你有一个超级快的厨师（GPU 计算单元），但食材（模型权重）放在冷库（HBM）里，厨师做菜只要 1 秒，但跑去冷库取食材要 100 秒。瓶颈不在厨艺，在跑腿。

**所以**：对 LLM 推理（尤其是 decode 阶段），**HBM 带宽是最重要的硬件指标，不是 TFLOPS**。

---

<a id="s05"></a>

## 05 · Compute-bound vs Memory-bound（核心中的核心）

这是整篇笔记最重要的概念。搞不清这个，后面学量化、batching、多卡并行全是知其然不知其所以然。

**基本定义**：

```
一个计算任务有两个时间：

    计算时间 = 需要的浮点运算次数 / GPU 算力 (FLOPS)
    搬运时间 = 需要从显存读取的字节数 / HBM 带宽 (GB/s)

如果 搬运时间 > 计算时间 → Memory-bound（瓶颈在搬数据）
如果 计算时间 > 搬运时间 → Compute-bound（瓶颈在做运算）
```

**Arithmetic Intensity（算术强度）**：

```
算术强度 = 浮点运算次数 / 搬运的字节数
单位：FLOPs/Byte
```

这个值越大，说明每搬一个字节的数据，能做的计算越多——更倾向 compute-bound。
这个值越小，说明搬了很多数据但做的计算很少——更倾向 memory-bound。

**Roofline 模型（屋顶线模型）**：

这是理解 GPU 性能极限的经典工具。用 ASCII 画出来：

```
达到的性能
(TFLOPS)
    |
312 |                          __________________________ ← 算力天花板 (A100 FP16: 312 TFLOPS)
    |                         /
    |                        /
    |                       /    compute-bound 区域
    |                      /     （受算力限制）
    |                     /
    |                    /
    |                   /
    |                  / ← 拐点：算术强度 = 312T / 2039G ≈ 153 FLOPs/Byte
    |                 /
    |                /
    |               /   memory-bound 区域
    |              /    （受带宽限制）
    |             /
    |            /
    |           /  ← 斜率 = HBM 带宽 (2039 GB/s)
    |          /
    |_________/________________________________________________
    0                                                  算术强度
                                                    (FLOPs/Byte)
```

- 左侧斜坡区域：memory-bound。增加算力没用，性能被带宽卡住
- 右侧平坦区域：compute-bound。增加带宽没用，性能被算力卡住
- 拐点：对 A100 来说，算术强度约 153 FLOPs/Byte。低于这个值就是 memory-bound

**LLM 推理的两个阶段落在哪里**：

```
        Roofline 上的位置

   memory-bound         compute-bound
   ←───────────────|────────────────→
                   |
       Decode ✕    |        ✕ Prefill (大 batch)
       (单 token)  |
                   |
              拐点 ~153
```

**为什么 Prefill 是 Compute-bound**：

Prefill 阶段处理整个 prompt（可能几百到几千个 token），做一个大矩阵乘法。比如 prompt 有 1024 个 token，隐藏维度 4096：
- 矩阵 A：(1024 x 4096)，矩阵 B 是权重 (4096 x 4096)
- 运算次数：1024 x 4096 x 4096 x 2 ≈ 340 亿次 FLOPs
- 搬运数据：权重矩阵 4096 x 4096 x 2 bytes = 33.5 MB + 输入数据
- 算术强度很高 → 计算单元忙不过来 → compute-bound

**为什么 Decode 是 Memory-bound**：

Decode 阶段每一步只生成 1 个 token。每步必须读取所有模型权重，但只做很少的计算：
- 矩阵 A：(1 x 4096)——就一个向量，矩阵 B 是权重 (4096 x 4096)
- 运算次数：1 x 4096 x 4096 x 2 ≈ 3300 万次 FLOPs
- 搬运数据：还是要读整个权重矩阵 4096 x 4096 x 2 bytes = 33.5 MB
- 算术强度极低 → GPU 在等数据搬运，计算单元大部分时间空闲 → memory-bound

**用 Llama-2-7B 的具体数字来感受**：

在 A100 80GB 上用 FP16 跑 Llama-2-7B 的单 token decode：

```
第 1 步：算数据搬运时间
  模型权重大小：7B x 2 bytes = 14 GB
  每个 decode step 必须读一遍所有权重
  HBM 带宽：2039 GB/s
  搬运时间：14 GB / 2039 GB/s ≈ 6.9 ms

第 2 步：算计算时间
  每个 decode step 的浮点运算：约 14 GFLOPs（每个参数约 2 次运算）
  A100 FP16 算力：312 TFLOPS
  计算时间：14 GFLOPs / 312 TFLOPS ≈ 0.045 ms

第 3 步：对比
  搬运时间：6.9 ms
  计算时间：0.045 ms
  搬运时间是计算时间的 153 倍!

结论：GPU 99.4% 的时间在等数据，0.6% 的时间在算
      这就是 memory-bound 的极端体现
```

**这个计算的部署意义极其重要**：

| 优化手段 | 对 decode 有没有用 | 原因 |
|---------|-------------------|------|
| 换更高算力的卡 | 几乎没用 | 计算不是瓶颈 |
| 换更高带宽的卡 | 有用 | 带宽是瓶颈。H100 带宽 3352 vs A100 的 2039，提速约 1.6 倍 |
| 量化到 INT8 | 有用 | 权重从 14 GB 减到 7 GB，搬运时间减半 |
| 量化到 INT4 | 更有用 | 权重从 14 GB 减到 3.5 GB，搬运时间降到四分之一 |
| 增大 batch size | 有用 | 权重搬一次，算多个请求的 token，分摊搬运成本 |

**这就是 20.05（量化）和 20.08（batching）的核心动机**：不是为了省钱，而是因为 decode 阶段是 memory-bound，减少数据搬运量或增加每次搬运的计算复用率，才能真正提速。

---

<a id="s06"></a>

## 06 · Tensor Core：矩阵乘法的专用硬件

CUDA Core 和 Tensor Core 的区别，是理解 GPU 规格表里为什么有两套 TFLOPS 数值的关键。

**CUDA Core（通用计算核心）**：

```
CUDA Core 做一次运算：

  输入: a, b, c
  输出: a × b + c

  一个时钟周期，一次乘加操作
  处理的是标量（单个数字）
```

**Tensor Core（矩阵计算专用核心）**：

```
Tensor Core 做一次运算：

  输入: 矩阵 A (4×4), 矩阵 B (4×4), 矩阵 C (4×4)
  输出: A × B + C = D (4×4)

  一个时钟周期（或几个周期），完成整个矩阵乘累加
  处理的是矩阵（一次算 64 个乘加）
```

对比：

```
要做一个 4×4 矩阵乘法：

CUDA Core 方式：
  需要 4×4×4 = 64 次乘法 + 64 次加法
  即使有 64 个 CUDA Core 并行，也需要多个周期

Tensor Core 方式：
  一次搞定（MMA - Matrix Multiply Accumulate）
```

这就是为什么同一块 GPU 的 Tensor Core TFLOPS 远高于 CUDA Core TFLOPS：

| GPU | CUDA Core FP16 TFLOPS | Tensor Core FP16 TFLOPS | 倍数 |
|-----|----------------------|------------------------|------|
| A100 | 78 | 312 | 4x |
| H100 | 267 | 989 | 3.7x |

LLM 推理引擎在做 Attention 和 FFN 层的矩阵乘法时，全部使用 Tensor Core，不会傻傻用 CUDA Core。所以平时说的"A100 312 TFLOPS"指的是 Tensor Core 的算力。

**Tensor Core 支持的精度模式**：

| 精度 | A100 (Ampere) | H100 (Hopper) | 部署场景 |
|------|-------------|-------------|---------|
| FP16 | 支持 | 支持 | 通用推理 |
| BF16 | 支持 | 支持 | 通用推理（训练更常用） |
| TF32 | 支持 | 支持 | 不常用于推理 |
| INT8 | 支持 | 支持 | 量化推理 |
| FP8 | 不支持 | 支持 | H100 新增，量化推理 |
| INT4 | 支持 | 支持 | 极端量化 |

**部署影响**：

- 你在 vLLM 里设 `--dtype float16` 或 `--dtype bfloat16`，决定了 Tensor Core 用哪种模式
- H100 支持 FP8，使得 FP8 量化推理成为可能（A100 不支持）
- 不同精度模式的 Tensor Core 吞吐不同，INT8 通常是 FP16 的 2 倍

---

<a id="s07"></a>

## 07 · NVLink 与多卡通信

20.01 提到：70B 模型 FP16 需要 140 GB 显存，单卡放不下。必须拆分到多张 GPU 上（tensor parallel）。多卡推理的性能瓶颈往往不在计算，而在 GPU 之间的通信。

**通信方式对比**：

```
方式 1：PCIe（像走普通公路）
┌──────┐                    ┌──────┐
│ GPU 0 │◄──── PCIe 5.0 ───►│ GPU 1 │
└──────┘    ~64 GB/s 双向    └──────┘

方式 2：NVLink（像走高速公路）
┌──────┐                    ┌──────┐
│ GPU 0 │◄──── NVLink ─────►│ GPU 1 │
└──────┘    600-900 GB/s    └──────┘
            双向聚合带宽

方式 3：NVSwitch（像高速公路收费站互联网络）
┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
│ GPU 0 │  │ GPU 1 │  │ GPU 2 │  │ GPU 3 │
└──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘
   │         │         │         │
   └─────────┴─────────┴─────────┘
              NVSwitch
   任意两卡之间全带宽直连
```

**各代 NVLink 带宽**：

| 连接方式 | 双向带宽 | 典型场景 |
|---------|---------|---------|
| PCIe 4.0 | ~32 GB/s | 消费级、入门服务器 |
| PCIe 5.0 | ~64 GB/s | 主流服务器 |
| NVLink (A100) | 600 GB/s | DGX A100 (8卡) |
| NVLink (H100) | 900 GB/s | DGX H100 (8卡) |
| NVSwitch | 全互联全带宽 | 同一台 DGX 内的 8 卡 |

**Tensor Parallel 时通信的影响**：

使用 tensor parallel 切分模型时，每层计算完需要在卡间做 AllReduce 通信同步结果。通信量大约等于每层激活值的大小。

```
TP=2 一层的执行流程：

GPU 0: 算前半部分权重的矩阵乘法 ──┐
                                  ├──► AllReduce（求和）──► 继续下一层
GPU 1: 算后半部分权重的矩阵乘法 ──┘

AllReduce 的耗时 = 数据量 / 卡间带宽

如果走 PCIe: 通信耗时 = 数据量 / 64 GB/s
如果走 NVLink: 通信耗时 = 数据量 / 600 GB/s
差距接近 10 倍!
```

**真实影响**：

- DGX A100（8 卡 NVLink 互联）：TP=8 运行 70B 模型，通信开销约 10-15%
- 普通服务器（8 卡 PCIe 互联）：TP=8 运行同一个模型，通信开销可达 50-60%
- 所以两块 PCIe 相连的卡做 TP=2，可能只比单卡快 30% 而不是 100%

**查看 GPU 拓扑**：

```bash
nvidia-smi topo -m

        GPU0  GPU1  GPU2  GPU3  ...
GPU0     X    NV12  NV12  NV12       ← NV12 = NVLink 第4代，12条链路
GPU1    NV12   X    NV12  NV12
GPU2    NV12  NV12   X    NV12
GPU3    NV12  NV12  NV12   X

# 如果看到 PHB 或 SYS 而不是 NV，说明走的是 PCIe
# PHB = 通过 PCIe Host Bridge
# SYS = 跨 NUMA 节点的 PCIe
```

**部署决策**：

- 设 `tensor_parallel_size` 时，先用 `nvidia-smi topo -m` 看拓扑
- 卡间有 NVLink：放心用大 TP
- 卡间只有 PCIe：尽量减少 TP，考虑量化来降低单卡显存需求
- 跨机器的卡间通信更慢（走 InfiniBand/[RoCE](../DevOps/网络/RDMA与RoCEv2.md)），一般用 Pipeline Parallel 而不是 Tensor Parallel

---

<a id="s08"></a>

## 08 · nvidia-smi 指标解读

作为部署工程师，`nvidia-smi` 是你每天都要看的工具（更全面的 GPU 监控参见 [DCGM与GPU可观测](../DevOps/可观测性/DCGM与GPU可观测.md)）。但很多指标容易误读。

**典型 nvidia-smi 输出**：

```
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 535.129.03   Driver Version: 535.129.03   CUDA Version: 12.2                 |
|--------------------------------------------+--------------------+----------------------+
| GPU  Name                 Persistence-M    | Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap    |         Memory-Usage | GPU-Util  Compute M. |
|============================================+====================+======================|
|  0   NVIDIA A100-SXM4-80GB  On             | 00000000:07:00.0 Off |                    0 |
| N/A   45C    P0              72W / 400W     |  72345MiB / 81920MiB |     32%      Default |
+--------------------------------------------+--------------------+----------------------+
```

**逐个指标解读**：

| 指标 | 示例值 | 含义 | 常见误解 |
|------|--------|------|---------|
| GPU-Util | 32% | SM 在时间维度上的繁忙比例 | 不是"只用了 32% 算力" |
| Memory-Usage | 72345/81920 MiB | 已分配的 HBM | 不代表实际活跃使用量 |
| Temp | 45C | GPU 核心温度 | 超过 83-85C 会降频 |
| Pwr:Usage/Cap | 72W/400W | 当前功耗/功耗上限 | 功耗低可能说明不忙 |
| Perf | P0 | 性能状态(P0最高) | P2以下说明被降频了 |

**GPU-Util 的真正含义**：

GPU-Util 是过去采样周期内，至少有一个 SM 内核在执行的时间占比。

```
时间线：
|===|   |===|   |===|   |      |===|
 运算  等数据  运算  等数据  运算  空闲   运算

如果采样周期内，运算占 32% 时间，等数据和空闲占 68%
→ GPU-Util = 32%
```

关键误解澄清：

- GPU-Util = 30% + 内存带宽跑满 → 正常！说明是 memory-bound，GPU 在等数据
- GPU-Util = 30% + 内存带宽也很低 → 可能真的没喂饱 GPU，考虑增大 batch
- GPU-Util = 100% → 不代表达到了最大吞吐。可能每个 SM 利用率不高，batching 优化后吞吐还能提升
- GPU-Util = 0% → GPU 完全空闲，没有在执行推理任务

**常用监控命令**：

```bash
# 持续监控（每秒刷新）—— 最常用
nvidia-smi dmon -s pucvmet -d 1
# 输出: gpu  pwr gtemp mtemp  sm  mem  enc  dec   fb  bar1
#         0   72    45    42  32   68    0    0 72345    4
# sm = SM 利用率(%), mem = 显存控制器利用率(%)
# mem 接近 100% 而 sm 很低 → 典型的 memory-bound

# 查看多卡拓扑
nvidia-smi topo -m

# 查看时钟频率
nvidia-smi -q -d CLOCK
```

**类比**：`nvidia-smi` 之于 GPU 推理，就像 `top` + `iostat` 之于 Linux 服务。GPU-Util 类似 CPU 使用率，Memory-Usage 类似 RSS，显存带宽利用率类似磁盘 IO 利用率。CPU 使用率低但 iowait 高说明 IO 瓶颈——同理，GPU-Util 低但显存带宽跑满就是 memory-bandwidth 瓶颈。

---

<a id="s09"></a>

## 09 · 和推理部署的连接

把这一章学到的硬件知识，直接映射到部署决策上。

**选卡指南**：

```
你的工作负载是什么样的？

                    小模型 (7B-14B)           大模型 (70B+)
                 ┌───────────────────┐  ┌───────────────────┐
  长 prompt      │ A10/L40S 可能够用   │  │ 必须多卡 H100/H200 │
  (prefill 重)   │ 关注 TFLOPS         │  │ 关注 TFLOPS + 带宽  │
                 ├───────────────────┤  ├───────────────────┤
  长输出         │ A100 性价比高       │  │ H200 (141GB + 高BW)│
  (decode 重)    │ 关注带宽！          │  │ 关注带宽！          │
                 └───────────────────┘  └───────────────────┘
```

| 场景 | 推荐 GPU | 理由 |
|------|---------|------|
| 7B 模型，低成本部署 | A10 (24GB) | 权重 14GB FP16 放得下，剩余给 KV Cache |
| 7B 模型，高吞吐 | A100 (80GB) | 大显存允许更多并发和更长上下文 |
| 14B 模型，性价比优先 | L40S (48GB) | 权重 28GB 放得下，带宽够用 |
| 70B 模型 | 2-4 x A100 或 H100 | 必须多卡 TP，需要 NVLink |
| 70B 模型，极致延迟 | 4-8 x H200 | 最高带宽 + 最大显存 |
| 批量离线推理 | A100 | 高吞吐 + 成熟生态 + 性价比 |

**vLLM/SGLang 参数与硬件的对应**：

| 参数 | 涉及的硬件知识 | 怎么调 |
|------|--------------|--------|
| `--gpu-memory-utilization` | HBM 总量 | 控制多少 HBM 分给 KV Cache。设 0.9 = 90% 可用显存给引擎 |
| `--tensor-parallel-size` | NVLink vs PCIe | 先看拓扑。NVLink 相连可放心增大；PCIe 相连慎用 |
| `--max-model-len` | HBM 容量 | 上下文越长，KV Cache 占用越大，显存可能不够 |
| `--dtype` | Tensor Core 精度模式 | float16/bfloat16 用不同的 Tensor Core 通道 |
| `--quantization` | HBM 带宽 + Tensor Core | 量化减少权重体积，加速 decode（减少搬运量） |
| `--max-num-seqs` | HBM 容量 | 并发请求越多，KV Cache 越大。受显存约束 |
| `--enforce-eager` | SM 利用率 | 禁用 CUDA Graph，调试时用。生产环境关闭以提升利用率 |

**一个完整的排障思路**：

```
问题：TPOT（每 token 输出时间）比预期高

第 1 步：判断是 compute-bound 还是 memory-bound
  └─ 看 nvidia-smi dmon 的 sm 和 mem 指标
     ├─ sm 高 + mem 低 → compute-bound → 考虑增大 TP 或换更强的卡
     └─ sm 低 + mem 高 → memory-bound（大概率）
                          ├─ 权重太大？→ 考虑量化 (INT8/INT4)
                          ├─ batch 太小？→ 增大 max_num_seqs
                          └─ 带宽不够？→ 换更高带宽的卡 (H100/H200)

第 2 步：如果是多卡，检查通信开销
  └─ nvidia-smi topo -m 看互联方式
     ├─ NVLink → 通信不太可能是瓶颈
     └─ PCIe → 考虑减少 TP 或换 NVLink 机器

第 3 步：检查是否有其他瓶颈
  └─ 温度是否触发降频？(Temp > 83C, Perf != P0)
  └─ 是否有 GPU 显存 OOM 导致 preemption？
  └─ tokenizer/网络 IO 是否拖慢了整体流程？
```

---

<a id="s10"></a>

## 10 · 本章小结

**一句话总结**：LLM 推理的 decode 阶段是 memory-bandwidth-bound，不是 compute-bound。GPU 大部分时间在等数据从显存搬到计算单元，而不是在算。理解这一点，才能做对硬件选型、量化决策和参数调优。

**关键数字速记**：

| 记住这些 | A100 80GB | H100 80GB | H200 141GB |
|---------|-----------|-----------|------------|
| HBM 带宽 | 2039 GB/s | 3352 GB/s | 4800 GB/s |
| FP16 算力 (Tensor Core) | 312 TFLOPS | 989 TFLOPS | 989 TFLOPS |
| NVLink 带宽 | 600 GB/s | 900 GB/s | 900 GB/s |
| 显存容量 | 80 GB | 80 GB | 141 GB |

**核心认知清单**：

- GPU 用数千简单核心做并行计算，天然适合矩阵乘法
- SM 是 GPU 的基本计算单元，内含 CUDA Core、Tensor Core、共享内存
- Tensor Core 做矩阵运算比 CUDA Core 快数倍
- 显存层级：寄存器 > Shared Mem > L2 > HBM > CPU RAM，速度差距数量级
- Decode 阶段：搬运时间是计算时间的 100 倍以上 → memory-bound
- Prefill 阶段：大矩阵运算 → compute-bound
- 量化的本质价值：减少显存搬运量，加速 decode
- 多卡通信：NVLink 比 PCIe 快近 10 倍，直接影响 TP 效果
- GPU-Util 低不一定是浪费，可能是 memory-bound 的正常表现

---

[← 上一篇 · 从分词到流式生成](Day03-LLM推理全链路.md) · [本单元目录](../CATALOG.md#unit-20) · [下一篇 · 模型精度与量化取舍 →](Day05-模型精度与量化.md)
