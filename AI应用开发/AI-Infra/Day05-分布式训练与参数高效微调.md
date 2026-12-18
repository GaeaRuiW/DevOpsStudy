# 分布式训练与参数高效微调

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [22 AI 基础设施与平台设计](../../CATALOG.md#unit-22) · 第 05 课

> **学习目标**　区分降低训练状态占用和减少可训练参数的方案。

<details>
<summary>本篇目录 · 13 节</summary>

- [01 · 分布式训练概述](#s01)
- [02 · 数据并行 (Data Parallelism)](#s02)
- [03 · 模型并行](#s03)
- [04 · DeepSpeed ZeRO](#s04)
- [05 · LoRA: 低秩适配](#s05)
- [06 · QLoRA: 量化基座 + LoRA](#s06)
- [07 · Unsloth: 2x 加速微调](#s07)
- [08 · PEFT 方法全景](#s08)
- [09 · 微调数据准备与训练流程](#s09)
- [10 · 分布式训练通信原语](#s10)
- [11 · 对齐技术: RLHF / DPO / PPO / KTO](#s11)
- [12 · LLaMA-Factory: 一站式微调平台](#s12)
- [13 · 知识图谱](#s13)

</details>

<a id="s01"></a>

## 01 · 分布式训练概述

### 为什么需要分布式训练

大模型时代, 模型参数量从百亿到万亿级别急剧增长:

| 模型 | 参数量 | 发布时间 |
|------|--------|---------|
| GPT-2 | 1.5B | 2019 |
| GPT-3 | 175B | 2020 |
| Llama-3-8B | 8B | 2024 |
| Llama-3-70B | 70B | 2024 |
| Llama-3.1-405B | 405B | 2024 |
| DeepSeek-V3 | 671B (MoE) | 2024 |

> **核心矛盾**: 模型参数爆炸式增长 vs 单 GPU 显存有限 (A100 80GB, H100 80GB)

### 训练内存分析

训练时 GPU 显存中需要存放的内容远不止模型参数本身:

```
训练时显存占用 = 模型参数 + 梯度 + 优化器状态 + 激活值
```

以 **FP32 + Adam 优化器** 为例, 每个参数的显存开销:

| 组件 | 每参数字节数 | 说明 |
|------|------------|------|
| 模型参数 (FP32) | 4 Bytes | float32 权重 |
| 梯度 (FP32) | 4 Bytes | 反向传播梯度 |
| Adam 一阶动量 (m) | 4 Bytes | 梯度的指数移动平均 |
| Adam 二阶动量 (v) | 4 Bytes | 梯度平方的指数移动平均 |
| **合计** | **16 Bytes** | 每个参数 16 字节 |

**Llama-3-8B 全精度训练内存估算**:

```
模型参数: 8B × 4 Bytes = 32 GB
梯度:     8B × 4 Bytes = 32 GB
优化器:   8B × 8 Bytes = 64 GB
-----------------------------------
合计 (不含激活): 8B × 16 = 128 GB
激活值 (取决于 batch/seq): ~20-60 GB
-----------------------------------
总计: ~150-190 GB  ← 远超单张 A100 80GB
```

> **结论**: 即使是 "只有" 8B 参数的 Llama-3, 全精度训练也需要 2-3 张 A100。
> 对于 70B/405B 模型, 需要几十甚至上百张 GPU 协同工作。

### 混合精度训练 (Mixed Precision)

在进入分布式之前, 先了解混合精度——它是降低显存的第一步:

```
+---------------------------------------------+
|         Mixed Precision Training             |
|                                              |
|  FP32 Master Weights (优化器中保留)           |
|       ↓ cast to BF16                         |
|  BF16 Forward Pass  →  BF16 Loss             |
|       ↓                                      |
|  BF16 Backward Pass → BF16 Gradients         |
|       ↓ cast to FP32                         |
|  FP32 Optimizer Step → 更新 FP32 Weights      |
+---------------------------------------------+
```

- **BF16 (bfloat16)**: 相比 FP16 有更大的动态范围, 不容易溢出, 是当前大模型训练的主流精度
- 显存节省: 激活值和梯度用 BF16 存储, 约省 30-40%

### 三大并行策略总览

```
                    分布式训练并行策略
                         |
         +---------------+---------------+
         |               |               |
    数据并行 (DP)    张量并行 (TP)    流水线并行 (PP)
         |               |               |
    DDP / FSDP      切分单层权重      切分不同层
    每 GPU 不同数据   单 OP 多 GPU    不同层不同 GPU
    梯度同步         需要高带宽       Micro-batching
                    (NVLink)        减少 Bubble
```

| 并行策略 | 切分维度 | 通信模式 | 适用场景 |
|----------|---------|---------|---------|
| 数据并行 (DP) | 数据 batch | AllReduce (梯度) | 模型能装入单卡 |
| 张量并行 (TP) | 层内权重矩阵 | AllReduce / AllGather | 单节点多 GPU (NVLink) |
| 流水线并行 (PP) | 模型不同层 | P2P 点对点 | 跨节点 |
| 专家并行 (EP) | MoE experts | All-to-All | MoE 模型 |

---

<a id="s02"></a>

## 02 · 数据并行 (Data Parallelism)

### DDP: Distributed Data Parallel

DDP 是最基础的数据并行方案, PyTorch 原生支持:

```
+------------------+    +------------------+    +------------------+
|     GPU 0        |    |     GPU 1        |    |     GPU 2        |
| 完整模型副本 W    |    | 完整模型副本 W    |    | 完整模型副本 W    |
| Batch 0 → Loss 0 |    | Batch 1 → Loss 1 |    | Batch 2 → Loss 2 |
| Grad 0           |    | Grad 1           |    | Grad 2           |
+--------+---------+    +--------+---------+    +--------+---------+
         |                       |                       |
         +------------- AllReduce (平均梯度) -------------+
         |                       |                       |
   更新 W (相同)          更新 W (相同)          更新 W (相同)
```

**DDP 工作流程**:
1. 每个 GPU 持有完整的模型副本
2. 每个 GPU 处理不同的 mini-batch 数据
3. 反向传播后, 通过 **AllReduce** 同步所有 GPU 的梯度 (取平均)
4. 每个 GPU 用相同的平均梯度更新参数 → 参数保持一致

```python
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

# 初始化分布式环境
dist.init_process_group(backend="nccl")
local_rank = int(os.environ["LOCAL_RANK"])
torch.cuda.set_device(local_rank)

# 模型移到对应 GPU
model = MyModel().to(local_rank)
model = DDP(model, device_ids=[local_rank])

# 使用 DistributedSampler 确保每个 GPU 拿到不同数据
sampler = torch.utils.data.distributed.DistributedSampler(dataset)
dataloader = DataLoader(dataset, sampler=sampler, batch_size=32)

# 训练循环 (与单卡几乎一致, 梯度同步自动完成)
for batch in dataloader:
    loss = model(batch)
    loss.backward()       # 自动触发 AllReduce
    optimizer.step()
    optimizer.zero_grad()
```

**DDP 的局限**:

> 每个 GPU 必须存储完整的模型副本 (参数 + 梯度 + 优化器状态)。
> 当模型本身就超过单 GPU 显存时, DDP 无能为力。

### FSDP: Fully Sharded Data Parallel

FSDP 是 ZeRO-3 的 PyTorch 原生实现, 解决了 DDP 的内存瓶颈:

```
DDP (每个 GPU 存全量):
+----------+  +----------+  +----------+  +----------+
| W  G  O  |  | W  G  O  |  | W  G  O  |  | W  G  O  |
| 全  全  全 |  | 全  全  全 |  | 全  全  全 |  | 全  全  全 |
+----------+  +----------+  +----------+  +----------+
  GPU 0         GPU 1         GPU 2         GPU 3

FSDP (每个 GPU 存分片):
+----------+  +----------+  +----------+  +----------+
| W0 G0 O0 |  | W1 G1 O1 |  | W2 G2 O2 |  | W3 G3 O3 |
| 1/4 1/4 1/4| | 1/4 1/4 1/4| | 1/4 1/4 1/4| | 1/4 1/4 1/4|
+----------+  +----------+  +----------+  +----------+
  GPU 0         GPU 1         GPU 2         GPU 3
```

**FSDP 核心流程**:

```
Forward Pass:
  ① all-gather: 收集完整参数 → 前向计算
  ② 计算完成后丢弃非本地分片 (释放显存)

Backward Pass:
  ③ all-gather: 再次收集完整参数 → 反向计算
  ④ reduce-scatter: 梯度分片归约
  ⑤ 每个 GPU 只更新自己那份分片的参数
```

**内存节省对比 (4 GPU)**:

| 组件 | DDP (每 GPU) | FSDP (每 GPU) |
|------|-------------|--------------|
| 模型参数 | 100% | 25% |
| 梯度 | 100% | 25% |
| 优化器状态 | 100% | 25% |
| **总计** | **100%** | **~25%** |

> **FSDP 的代价**: 用通信换内存。每次 forward/backward 都需要 all-gather 通信,
> 但在 NVLink/NVSwitch 高带宽互联下, 通信开销可接受。

### FSDP2: PyTorch 2.x 最新一代

FSDP2 是基于 **DTensor** 重写的下一代 FSDP, 解决了 FSDP1 的多项架构缺陷:

| 特性 | FSDP1 | FSDP2 |
|------|-------|-------|
| 参数表示 | FlatParameter (多参数打平拼接) | Per-parameter sharding (DTensor) |
| 与 TP/PP 组合 | 困难, 需要 hack | 原生支持, 组合性好 |
| Float8 训练 | 不支持 | 支持 Float8 all-gather |
| 细粒度混合精度 | 有限 | MixedPrecisionPolicy 灵活 |
| 参数冻结 | 冻结后仍通信 | 正确跳过冻结参数 |
| Meta device 初始化 | 部分支持 | 完全支持 |
| API 风格 | 包装 (wrap) 式 | 函数调用 (fully_shard) 式 |

**FSDP2 使用示例**:

```python
import torch
from torch.distributed.fsdp import fully_shard, MixedPrecisionPolicy

# 定义混合精度策略
mp_policy = MixedPrecisionPolicy(
    param_dtype=torch.bfloat16,    # 参数存储和计算用 bfloat16
    reduce_dtype=torch.float32     # 梯度归约用 float32 保持精度
)

# 自底向上 apply fully_shard
# 每个 transformer layer 作为一个 FSDP 单元
for layer in model.layers:
    fully_shard(layer, mp_policy=mp_policy)

# 根模型也要 shard
fully_shard(model, mp_policy=mp_policy)  # root

# 后续训练代码与单卡一致
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-5)

for batch in dataloader:
    loss = model(batch)
    loss.backward()
    optimizer.step()
    optimizer.zero_grad()
```

**FSDP2 的 per-parameter sharding 优势**:

```
FSDP1 FlatParameter:
  [param_a | param_b | param_c]  → 打平成一个大 tensor
  问题: 冻结 param_b 时, 整个 flat tensor 仍需通信

FSDP2 Per-Parameter (DTensor):
  param_a → DTensor (sharded across GPUs)
  param_b → DTensor (sharded, 可独立冻结/跳过)
  param_c → DTensor (sharded across GPUs)
  优势: 每个参数独立管理, LoRA 冻结参数时零通信开销
```

> **为什么 FSDP2 对微调特别重要?**
> 在 LoRA 微调中, 99%+ 的参数是冻结的。FSDP1 依然会对冻结参数做 all-gather,
> FSDP2 可以正确跳过, 大幅减少通信量。

---

<a id="s03"></a>

## 03 · 模型并行

### 张量并行 (Tensor Parallelism, TP)

张量并行将单个层的权重矩阵切分到多个 GPU 上, 实现层内并行:

**列并行 (Column Parallel Linear)**:

```
输入 X: [batch, d_in]
权重 W: [d_in, d_out]  → 按列切分

GPU 0: W_0 = W[:, :d_out/2]     GPU 1: W_1 = W[:, d_out/2:]

     X ──────────┬─────────────────┐
                 │                 │
            ┌────▼────┐      ┌────▼────┐
            │  X·W_0  │      │  X·W_1  │
            │ GPU 0   │      │ GPU 1   │
            └────┬────┘      └────┬────┘
                 │                 │
                 ▼                 ▼
         Y_0 = X·W_0       Y_1 = X·W_1
         [batch, d/2]       [batch, d/2]
```

**行并行 (Row Parallel Linear)**:

```
输入 X: [batch, d_in]  → 按列切分 (对应权重按行切)
权重 W: [d_in, d_out]  → 按行切分

GPU 0: X_0, W_0 = W[:d_in/2, :]    GPU 1: X_1, W_1 = W[d_in/2:, :]

   ┌──────────┐          ┌──────────┐
   │ X_0·W_0  │          │ X_1·W_1  │
   │  GPU 0   │          │  GPU 1   │
   └────┬─────┘          └────┬─────┘
        │                     │
        +---- AllReduce ------+
        │                     │
     Y = X_0·W_0 + X_1·W_1 (两个 GPU 结果相同)
```

**Transformer 中的 TP 应用**:

```
              Transformer Layer (TP=2)
┌──────────────────────────────────────────────┐
│                                              │
│  ┌──── Self-Attention ─────┐                 │
│  │  Q,K,V: Column Parallel │ ← 列并行投影    │
│  │  Attn 计算: 每 GPU 独立   │                │
│  │  Output: Row Parallel   │ ← 行并行, AllReduce │
│  └─────────────────────────┘                 │
│                                              │
│  ┌──── MLP (FFN) ──────────┐                 │
│  │  Gate/Up: Column Parallel│ ← 列并行       │
│  │  Down: Row Parallel     │ ← 行并行, AllReduce │
│  └─────────────────────────┘                 │
│                                              │
└──────────────────────────────────────────────┘

每个 Transformer Layer 需要 2 次 AllReduce (Attention 1 次 + MLP 1 次)
```

> **TP 适用场景**: 单节点内多 GPU, 因为需要频繁的 AllReduce 通信,
> 必须依赖 NVLink (900 GB/s on H100) 提供的超高带宽。
> 跨节点网络 (即使 400Gbps InfiniBand ≈ 50 GB/s) 远不够。

### 流水线并行 (Pipeline Parallelism, PP)

流水线并行将模型的不同层放在不同 GPU 上:

```
简单切分 (朴素流水线) — 严重的 "bubble" 问题:

时间 →→→→→→→→→→→→→→→→→→→→→→→→→→→→
GPU 0 (Layer 0-7):  [F]                         [B]
GPU 1 (Layer 8-15):     [F]                 [B]
GPU 2 (Layer 16-23):        [F]         [B]
GPU 3 (Layer 24-31):            [F] [B]

F = Forward, B = Backward
空白部分 = GPU 空闲 (bubble), 利用率极低!
```

**1F1B (One Forward One Backward) 调度**:

```
Micro-batching: 将一个大 batch 拆成多个 micro-batch

时间 →→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→
GPU 0: [F1][F2][F3][F4]    [B1][B2][B3][B4]
GPU 1:     [F1][F2][F3][F4][B1][B2][B3][B4]
GPU 2:         [F1][F2][F3][B1][F4][B2][B3][B4]
GPU 3:             [F1][F2][B1][F3][B2][F4][B3][B4]

1F1B 稳态阶段: 交替执行 forward 和 backward
bubble 比例: (PP_size - 1) / num_micro_batches
→ micro-batch 越多, bubble 越小
```

> **PP 适用场景**: 跨节点通信。相比 TP, PP 只在层与层之间做 P2P 通信,
> 通信量小得多, 对带宽要求低, 适合节点间通信。

### 专家并行 (Expert Parallelism, EP)

专家并行是 **MoE (Mixture of Experts)** 模型专用的并行策略:

```
MoE Layer 结构:

输入 Token → Router (门控网络)
              │
    ┌─────────┼──────────┬──────────┐
    ▼         ▼          ▼          ▼
 Expert 0  Expert 1   Expert 2   Expert 3
 (GPU 0)   (GPU 1)    (GPU 2)    (GPU 3)
    │         │          │          │
    └─────────┼──────────┴──────────┘
              ▼
         加权求和 → 输出
```

**通信模式 — All-to-All**:

```
Step 1: 每个 GPU 根据 router 决定 token 发往哪个 expert
Step 2: All-to-All 通信, 将 token 发送到对应 expert 所在 GPU
Step 3: 各 expert 独立计算
Step 4: All-to-All 通信, 将结果返回给原始 GPU
```

**DeepSeek-V3 的并行策略**:
- 671B 参数, 256 个 routed experts + 1 个 shared expert
- 每次激活约 37B 参数 (Top-8 routing)
- 使用 EP 将 256 个 experts 分散到多节点
- 结合 DP + TP + PP + EP 四维并行

### 混合并行 (3D/4D Parallelism)

实际大规模训练中, 单一并行策略往往不够, 需要组合使用:

```
3D 并行 (DP × TP × PP):

假设 32 个 GPU, 4 个节点 (每节点 8 GPU)

节点内 (NVLink):
  TP = 4 (4 GPU 做张量并行, 切分每一层)

节点间 (InfiniBand):
  PP = 2 (2 组做流水线并行, 前/后半模型)

数据并行:
  DP = 32 / (TP × PP) = 32 / 8 = 4

总 GPU = DP × TP × PP = 4 × 4 × 2 = 32 ✓
```

```
4D 并行 (DP × TP × PP × EP), 用于 MoE 模型:

              ┌─────────────────────────────┐
              │        4D Parallelism        │
              │                             │
              │  DP: 数据并行 (不同 batch)    │
              │   └─ FSDP / ZeRO            │
              │  TP: 张量并行 (层内切分)      │
              │   └─ 节点内 NVLink           │
              │  PP: 流水线并行 (层间切分)    │
              │   └─ 跨节点 P2P             │
              │  EP: 专家并行 (expert 切分)   │
              │   └─ All-to-All             │
              └─────────────────────────────┘
```

**Megatron-LM**: NVIDIA 的大规模训练框架, 是 3D/4D 并行的标杆实现:

```python
# Megatron-LM 典型启动参数
torchrun --nproc_per_node=8 --nnodes=4 \
    pretrain_gpt.py \
    --tensor-model-parallel-size 4 \
    --pipeline-model-parallel-size 2 \
    --num-layers 32 \
    --hidden-size 4096 \
    --num-attention-heads 32 \
    --micro-batch-size 2 \
    --global-batch-size 256 \
    --seq-length 4096 \
    --bf16
```

---

<a id="s04"></a>

## 04 · DeepSpeed ZeRO

### ZeRO 三个阶段

DeepSpeed ZeRO (Zero Redundancy Optimizer) 通过分片消除数据并行中的冗余存储:

```
假设模型 M GB, N 个 GPU, 使用 FP32 Adam:
每 GPU 显存占用 = 参数 + 梯度 + 优化器 = 4M + 4M + 8M = 16M GB

                     每 GPU 存储        内存节省
┌─────────────────────────────────────────────────┐
│ 无 ZeRO (DDP):     16M               1x         │
│                                                 │
│ ZeRO Stage 1:      4M + 4M + 8M/N    ~4x        │
│   分片优化器状态     参数  梯度  优化器/N           │
│                                                 │
│ ZeRO Stage 2:      4M + 4M/N + 8M/N  ~8x        │
│   + 分片梯度        参数  梯度/N  优化器/N          │
│                                                 │
│ ZeRO Stage 3:      4M/N + 4M/N + 8M/N  ~N x     │
│   + 分片参数        参数/N 梯度/N 优化器/N  线性扩展 │
└─────────────────────────────────────────────────┘
```

**以 Llama-3-8B, 4 GPU 为例**:

| 阶段 | 每 GPU 显存 (不含激活) | vs 单卡 |
|------|---------------------|---------|
| 无 ZeRO | 128 GB | 1x |
| Stage 1 | 40 GB | 3.2x 节省 |
| Stage 2 | 24 GB | 5.3x 节省 |
| Stage 3 | 8 GB | 16x 节省 |

### ZeRO-Offload

当 GPU 显存不够时, 可以将部分数据卸载到 CPU 内存甚至 NVMe SSD:

```
┌──────────────────────────────────────────┐
│              ZeRO-Offload                │
│                                          │
│  GPU: 模型参数 (BF16) + 前向/反向计算      │
│         ↕ PCIe                           │
│  CPU: 优化器状态 (FP32) + 参数更新         │
│         ↕ NVMe                           │
│  SSD: 不常用的参数/优化器状态              │
│                                          │
│  优点: 极大扩展可训练模型规模              │
│  缺点: PCIe 带宽是瓶颈 (32-64 GB/s)      │
│        训练速度下降 30-50%                │
└──────────────────────────────────────────┘
```

### DeepSpeed 配置示例

```json
{
  "zero_optimization": {
    "stage": 3,
    "offload_optimizer": {
      "device": "cpu",
      "pin_memory": true
    },
    "offload_param": {
      "device": "cpu",
      "pin_memory": true
    },
    "overlap_comm": true,
    "contiguous_gradients": true,
    "reduce_bucket_size": 5e7,
    "stage3_prefetch_bucket_size": 5e7,
    "stage3_param_persistence_threshold": 1e5
  },
  "bf16": {
    "enabled": true
  },
  "train_batch_size": 32,
  "train_micro_batch_size_per_gpu": 4,
  "gradient_accumulation_steps": 4,
  "gradient_clipping": 1.0,
  "steps_per_print": 100,
  "wall_clock_breakdown": false
}
```

**配合 HuggingFace Trainer 使用**:

```python
from transformers import TrainingArguments, Trainer

training_args = TrainingArguments(
    output_dir="./output",
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    num_train_epochs=3,
    learning_rate=2e-5,
    bf16=True,
    deepspeed="ds_config.json",  # 指定 DeepSpeed 配置文件
    logging_steps=10,
    save_steps=500,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    tokenizer=tokenizer,
)
trainer.train()
```

### DeepSpeed vs FSDP2 对比

| 维度 | DeepSpeed ZeRO-3 | FSDP2 (PyTorch 原生) |
|------|------------------|---------------------|
| 开发方 | Microsoft | PyTorch (Meta) |
| ZeRO 分片 | Stage 1/2/3 | 等价于 ZeRO-3 |
| CPU/NVMe Offload | 原生支持 | 有限支持 |
| 与 TP/PP 组合 | 需要 Megatron-DeepSpeed | 原生 DTensor 支持 |
| Float8 训练 | 不支持 | 支持 Float8 all-gather |
| torch.compile | 兼容性差 | 原生支持 |
| 社区趋势 | HF 生态广泛使用 | PyTorch 官方方向 |
| 冻结参数通信 | 仍然通信 | 智能跳过 |
| 调试难度 | 配置项多, 复杂 | 相对简洁 |
| 成熟度 | 非常成熟 | 快速成熟中 |

> **选型建议**:
> - 使用 HuggingFace + 多节点训练 → DeepSpeed (生态完善)
> - 需要 TP+PP+FSDP 混合并行 → FSDP2 (组合性好)
> - 需要 CPU Offload 跑更大模型 → DeepSpeed (offload 更成熟)
> - 新项目 + 最新 PyTorch → FSDP2 (未来方向)

---

<a id="s05"></a>

## 05 · LoRA: 低秩适配

### 核心思想

> **论文**: "LoRA: Low-Rank Adaptation of Large Language Models"
> Hu et al., Microsoft, 2021

**核心观察**: 大模型在微调时, 权重的变化量 ΔW 往往是低秩的 (low-rank)。

```
全量微调:
  W' = W + ΔW          (ΔW 是 d×d 的矩阵, 参数量 = d²)

LoRA:
  W' = W + B·A          (B: d×r, A: r×d, r << d)
                        (可训练参数 = 2·d·r ≈ d² × 2r/d)

  冻结 W (不更新), 只训练 A 和 B
```

**LoRA 注入示意图**:

```
                    LoRA 注入到线性层
┌─────────────────────────────────────────────┐
│                                             │
│  输入 x ──────┬──────────────────┐          │
│               │                  │          │
│         ┌─────▼─────┐    ┌──────▼──────┐   │
│         │  W (冻结)  │    │ A (r × d_in)│   │
│         │ d_out×d_in │    │   可训练     │   │
│         └─────┬─────┘    └──────┬──────┘   │
│               │                  │          │
│               │           ┌──────▼──────┐   │
│               │           │ B (d_out × r)│  │
│               │           │   可训练     │   │
│               │           └──────┬──────┘   │
│               │                  │          │
│               │        × (alpha / r)       │
│               │                  │          │
│               └────────+ ────────┘          │
│                        │                    │
│                   输出 h = Wx + (α/r)·BAx   │
│                                             │
└─────────────────────────────────────────────┘
```

**参数量对比 (Llama-3-8B)**:

```
原始 Attention 层 (以 hidden_dim=4096 为例):
  q_proj: 4096 × 4096 = 16.7M
  k_proj: 4096 × 1024 = 4.2M  (GQA, 8 KV heads)
  v_proj: 4096 × 1024 = 4.2M
  o_proj: 4096 × 4096 = 16.7M

LoRA r=16 注入所有 4 个投影:
  每个投影: 2 × dim × r 参数
  q_proj LoRA: 2 × 4096 × 16 = 131K
  k_proj LoRA: 2 × min(4096,1024) × 16 ≈ 33K-131K
  v_proj LoRA: 2 × min(4096,1024) × 16 ≈ 33K-131K
  o_proj LoRA: 2 × 4096 × 16 = 131K

全模型 32 层, LoRA 约 20M 可训练参数
占全部 8B 参数的 0.26%
```

### 关键超参数

| 超参数 | 推荐值 | 说明 |
|--------|-------|------|
| `r` (rank) | 8-64 | 秩, 越大表达力越强但参数越多 |
| `lora_alpha` | 通常 2r | 缩放因子, 实际缩放 = alpha/r |
| `target_modules` | q,k,v,o + gate,up,down | 应用 LoRA 的层 |
| `lora_dropout` | 0.0-0.1 | 防过拟合 |
| `bias` | "none" | 是否训练 bias (一般不训练) |

**r 的选择经验**:
- `r=8`: 简单任务 (情感分类, 风格迁移), 参数最少
- `r=16`: 通用推荐, 大多数 SFT 任务够用
- `r=32-64`: 复杂任务 (代码生成, 数学推理), 或数据量大时
- `r > 64`: 接近全量微调, 通常没必要

> **alpha/r 缩放**: 当 alpha=2r 时, 缩放因子 = 2, 意味着 LoRA 分支的输出被放大 2 倍。
> 这个设计让更换 r 值时不需要重新调整学习率。

### 代码实现

```python
from peft import LoraConfig, get_peft_model, TaskType
from transformers import AutoModelForCausalLM, AutoTokenizer

# 加载基座模型
base_model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-8B-Instruct",
    torch_dtype=torch.bfloat16,
    device_map="auto"
)

# 配置 LoRA
config = LoraConfig(
    r=16,                   # 秩
    lora_alpha=32,          # 缩放因子 alpha (= 2r)
    target_modules=[        # 注入的层
        "q_proj", "v_proj", "k_proj", "o_proj",   # Attention
        "gate_proj", "up_proj", "down_proj"         # MLP
    ],
    lora_dropout=0.05,      # dropout 防过拟合
    bias="none",            # 不训练 bias
    task_type=TaskType.CAUSAL_LM
)

# 应用 LoRA
model = get_peft_model(base_model, config)

# 查看可训练参数
model.print_trainable_parameters()
# 输出: trainable params: 20,971,520 || all params: 8,030,261,248 || trainable%: 0.2611%
```

**LoRA 权重的合并与导出**:

```python
# 训练完成后, 可以将 LoRA 权重合并回基座模型
merged_model = model.merge_and_unload()

# 保存合并后的完整模型 (无需 PEFT 库加载)
merged_model.save_pretrained("./merged_model")
tokenizer.save_pretrained("./merged_model")

# 或者只保存 LoRA adapter (体积很小, 通常几十 MB)
model.save_pretrained("./lora_adapter")
# adapter 目录下只有 adapter_model.safetensors + adapter_config.json
```

---

<a id="s06"></a>

## 06 · QLoRA: 量化基座 + LoRA

### 核心思想

> **论文**: "QLoRA: Efficient Finetuning of Quantized LLMs"
> Dettmers et al., University of Washington, 2023

QLoRA 的核心创新是将基座模型量化到 **4-bit**, 同时保持 LoRA adapter 在 **16-bit**:

```
QLoRA 架构:
┌──────────────────────────────────────────────┐
│                                              │
│  基座模型 W: 4-bit NF4 量化 (冻结, 不训练)     │
│       ↓ dequantize to BF16 (计算时)           │
│       ↓                                      │
│  LoRA Adapter A, B: BF16 (可训练)             │
│       ↓                                      │
│  输出 h = dequant(W_4bit)·x + B·A·x          │
│                                              │
│  梯度只流过 A 和 B, W 不更新                  │
│  优化器状态只保存 A 和 B 的 (极小)             │
│                                              │
└──────────────────────────────────────────────┘
```

### 关键技术

**NF4 (NormalFloat 4-bit)**:

```
普通 INT4: 均匀量化, 16 个等间距值
  ████████████████
  0   4   8   12  15

NF4: 基于正态分布的非均匀量化
  权重分布通常接近正态分布 N(0, σ)
  NF4 在密度高的区域 (靠近 0) 分配更多量化点

  ████████████████████████
       ██████████████
    ███████████████████
  █████████████████████████
  -3σ  -2σ  -σ   0   σ   2σ   3σ

  → 相同 4-bit, NF4 量化误差更小
```

**双重量化 (Double Quantization)**:

```
普通量化:
  权重 (FP16) → 量化为 INT4 + 量化常数 (FP32, 每 64 个权重一个)
  量化常数的开销: 每 64 参数 32 bit = 0.5 bit/param

双重量化:
  权重 (FP16) → INT4 + 量化常数 (FP32)
  量化常数 (FP32) → 再量化为 FP8 + 二阶量化常数
  → 额外开销降低到 ~0.127 bit/param

  节省的显存看似不多, 但在大模型上积少成多
```

### 内存对比

| 方法 | Llama-3-8B 显存 | 可用 GPU |
|------|----------------|---------|
| 全量微调 (FP32) | ~128 GB | 2×A100 80G |
| 全量微调 (BF16) | ~60 GB | 1×A100 80G |
| LoRA (BF16 基座) | ~20 GB | 1×A100 40G |
| QLoRA (4-bit 基座) | **~6 GB** | **1×RTX 3090 24G** |

> **QLoRA 的革命性意义**: 让普通消费级 GPU 也能微调大模型!
> RTX 3090 (24GB) 甚至 RTX 4060 Ti (16GB) 都可以微调 8B 模型。

### 代码实现

```python
import torch
from transformers import (
    AutoModelForCausalLM, AutoTokenizer,
    BitsAndBytesConfig, TrainingArguments
)
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training

# ---- Step 1: 4-bit 量化配置 ----
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,                 # 启用 4-bit 量化
    bnb_4bit_quant_type="nf4",         # 使用 NF4 量化
    bnb_4bit_compute_dtype=torch.bfloat16,  # 计算时反量化到 BF16
    bnb_4bit_use_double_quant=True     # 启用双重量化
)

# ---- Step 2: 加载量化模型 ----
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-8B-Instruct",
    quantization_config=bnb_config,
    device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")

# ---- Step 3: 准备模型用于 k-bit 训练 ----
model = prepare_model_for_kbit_training(model)
# 这一步会:
# - 冻结所有量化层
# - 将 LayerNorm 转为 FP32 (保持稳定性)
# - 启用 gradient checkpointing

# ---- Step 4: 配置 LoRA ----
lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                    "gate_proj", "up_proj", "down_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)
model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# trainable params: 20,971,520 || all params: 4,531,961,856 || trainable%: 0.46%
# 注意: all params 变少了, 因为 4-bit 存储
```

---

<a id="s07"></a>

## 07 · Unsloth: 2x 加速微调

### 核心原理

Unsloth 通过自定义 **Triton kernel** 替换标准 PyTorch 算子, 在不改变训练逻辑的情况下实现加速:

```
标准 PyTorch 实现          vs          Unsloth Triton 实现
┌──────────────────┐           ┌──────────────────┐
│ Attention:       │           │ Attention:       │
│  多个小 kernel    │   →→→    │  融合为 1 个大     │
│  中间结果存显存   │           │  Triton kernel    │
│                  │           │  减少显存读写      │
├──────────────────┤           ├──────────────────┤
│ MLP:             │           │ MLP:             │
│  分步计算        │   →→→     │  SwiGLU 融合      │
│  gate → up → mul │           │  kernel          │
├──────────────────┤           ├──────────────────┤
│ Cross-Entropy:   │           │ Cross-Entropy:   │
│  logits 全部存储  │   →→→    │  分块计算, 不存   │
│  显存开销巨大     │           │  完整 logits      │
├──────────────────┤           ├──────────────────┤
│ RoPE:            │           │ RoPE:            │
│  标准实现        │   →→→     │  优化的旋转编码    │
│                  │           │  kernel          │
└──────────────────┘           └──────────────────┘
```

**核心优化点**:

| 优化 | 效果 |
|------|------|
| Fused Attention kernel | 减少 HBM 读写, 加速 ~1.5x |
| Fused SwiGLU MLP | 减少中间激活存储 |
| Chunked Cross-Entropy | 显存节省 ~50% (不需要 [batch, seq, vocab] 大矩阵) |
| 优化 RoPE | 减少冗余计算 |
| Gradient checkpointing 优化 | 更智能的重计算策略 |

> **总体效果**: 训练速度 2x, 显存节省 60%, 且**数学上等价** (不损失精度)。

### 使用示例

```python
from unsloth import FastLanguageModel
import torch

# ---- Step 1: 加载模型 (Unsloth 自动 4-bit 量化) ----
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/Llama-3.1-8B-Instruct",   # Unsloth 预打包模型
    max_seq_length=4096,
    dtype=None,              # 自动检测 (A100→BF16, 其他→FP16)
    load_in_4bit=True,       # 4-bit 量化
)

# ---- Step 2: 添加 LoRA adapter ----
model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    lora_alpha=32,
    target_modules=[
        "q_proj", "k_proj", "v_proj", "o_proj",
        "gate_proj", "up_proj", "down_proj"
    ],
    lora_dropout=0,           # Unsloth 推荐 dropout=0
    bias="none",
    use_gradient_checkpointing="unsloth",  # Unsloth 优化版
    random_state=42,
)

# ---- Step 3: 使用 SFTTrainer 训练 ----
from trl import SFTTrainer
from transformers import TrainingArguments

trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    args=TrainingArguments(
        per_device_train_batch_size=4,
        gradient_accumulation_steps=4,
        warmup_steps=10,
        num_train_epochs=3,
        learning_rate=2e-4,
        fp16=not torch.cuda.is_bf16_supported(),
        bf16=torch.cuda.is_bf16_supported(),
        output_dir="outputs",
        logging_steps=10,
    ),
    max_seq_length=4096,
)

trainer.train()
```

**Unsloth vs 标准 PEFT 性能对比**:

```
测试条件: Llama-3-8B, QLoRA r=16, RTX 3090 24GB

                     标准 PEFT    Unsloth     提升
训练速度 (samples/s):  1.2         3.1        2.6x
显存占用:              12.8 GB     5.2 GB     60% 节省
单 epoch 时间:         45 min      18 min     2.5x
```

---

<a id="s08"></a>

## 08 · PEFT 方法全景

### 方法对比总表

| 方法 | 可训练参数 | 内存 (8B 模型) | 训练速度 | 质量 | 适用场景 |
|------|----------|--------------|---------|------|---------|
| 全量微调 (BF16) | 100% | ~60 GB | 1x (基准) | 最佳 | 有充足 GPU 资源 |
| LoRA r=16 | 0.26% | ~20 GB | 2x | 很好 | 有 A100/H100 |
| QLoRA r=16 | 0.26% | ~6 GB | 1.5x | 好 | 消费级 GPU |
| QLoRA + Unsloth | 0.26% | ~5 GB | 3x | 好 | 消费级 GPU (推荐) |
| Prefix Tuning | <1% | ~18 GB | 1.5x | 一般 | 特定 NLU 任务 |
| P-Tuning v2 | <1% | ~18 GB | 1.5x | 一般 | 中文 NLU |
| LoRA-FA | 0.13% | ~15 GB | 2x | 很好 | 极端内存受限 |
| AdaLoRA | 自适应 | ~20 GB | 1.5x | 很好 | 自动调秩 |
| DoRA | 0.26% | ~20 GB | 1.8x | 更好 | 追求质量 |

### 其他 PEFT 方法简介

**Prefix Tuning**: 在输入前添加可训练的 "虚拟 token" 向量

```
原始输入:    [x1, x2, x3, ..., xn]
Prefix Tuning: [p1, p2, ..., pk, x1, x2, x3, ..., xn]
                 ↑ 可训练           ↑ 冻结
```

**LoRA-FA (Frozen-A)**: 只训练 B 矩阵, A 矩阵随机初始化后冻结

```
标准 LoRA: ΔW = B·A    (B 和 A 都训练)
LoRA-FA:   ΔW = B·A    (只训练 B, A 冻结)
→ 参数量减半, 激活值存储也减半, 效果损失很小
```

**DoRA (Weight-Decomposed Low-Rank Adaptation)**:

```
DoRA 将权重分解为方向和大小:
  W = m · (W_0 + B·A) / ||W_0 + B·A||

  m: 可训练的大小 (magnitude) 向量
  W_0: 冻结的原始权重
  B·A: LoRA 低秩更新 (训练方向)

→ 解耦方向和大小的学习, 效果优于标准 LoRA
```

### 如何选择 PEFT 方法

```
                   PEFT 方法选择决策树

                    需要微调 LLM?
                        │
              ┌─────────┴─────────┐
              │                   │
         GPU ≥ 40GB?         GPU < 24GB?
              │                   │
       ┌──────┴──────┐      QLoRA + Unsloth
       │             │      (4-bit 量化)
   追求最佳质量?   追求速度?
       │             │
   全量微调 or     LoRA r=16
   DoRA r=32       (BF16 基座)
```

---

<a id="s09"></a>

## 09 · 微调数据准备与训练流程

### 常用数据格式

**Alpaca 格式** (最常用的指令微调格式):

```json
[
  {
    "instruction": "将以下英文翻译成中文",
    "input": "Hello, how are you?",
    "output": "你好, 你好吗?"
  },
  {
    "instruction": "写一首关于春天的诗",
    "input": "",
    "output": "春风拂柳绿江南, 桃花灼灼映水边..."
  }
]
```

**ShareGPT 格式** (多轮对话):

```json
{
  "conversations": [
    {"from": "human", "value": "什么是机器学习?"},
    {"from": "gpt", "value": "机器学习是人工智能的一个分支..."},
    {"from": "human", "value": "能举个例子吗?"},
    {"from": "gpt", "value": "当然, 比如垃圾邮件过滤..."}
  ]
}
```

**ChatML 格式** (OpenAI 风格):

```
<|im_start|>system
你是一个有用的 AI 助手。<|im_end|>
<|im_start|>user
什么是机器学习?<|im_end|>
<|im_start|>assistant
机器学习是人工智能的一个分支...<|im_end|>
```

### 数据处理关键点

```python
def format_instruction(sample):
    """将 Alpaca 格式转为模型输入"""
    if sample["input"]:
        prompt = f"""### Instruction:
{sample["instruction"]}

### Input:
{sample["input"]}

### Response:
{sample["output"]}"""
    else:
        prompt = f"""### Instruction:
{sample["instruction"]}

### Response:
{sample["output"]}"""
    return {"text": prompt}

# 使用 datasets 加载和处理
from datasets import load_dataset

dataset = load_dataset("json", data_files="train_data.json")
dataset = dataset.map(format_instruction)
```

**关键注意事项**:

| 要点 | 说明 |
|------|------|
| Loss Masking | 只对 response 部分计算 loss, instruction 部分 mask 掉 |
| 序列长度 | 截断或填充到统一长度, 影响显存和效果 |
| 数据质量 | 质量 > 数量, 1000 条高质量数据可能优于 10000 条低质量 |
| 数据多样性 | 覆盖多种任务类型和难度 |
| 去重 | 移除重复和近似重复样本 |

### SFT 完整训练流程

```python
import torch
from datasets import load_dataset
from transformers import (
    AutoModelForCausalLM, AutoTokenizer,
    BitsAndBytesConfig, TrainingArguments
)
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
from trl import SFTTrainer

# ===== 1. 量化配置 =====
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,
)

# ===== 2. 加载模型和分词器 =====
model_id = "meta-llama/Llama-3.1-8B-Instruct"
model = AutoModelForCausalLM.from_pretrained(
    model_id, quantization_config=bnb_config, device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained(model_id)
tokenizer.pad_token = tokenizer.eos_token
tokenizer.padding_side = "right"

# ===== 3. 准备模型 =====
model = prepare_model_for_kbit_training(model)

# ===== 4. LoRA 配置 =====
lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                    "gate_proj", "up_proj", "down_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM",
)
model = get_peft_model(model, lora_config)

# ===== 5. 加载数据 =====
dataset = load_dataset("json", data_files="sft_data.json", split="train")

# ===== 6. 训练参数 =====
training_args = TrainingArguments(
    output_dir="./sft_output",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,       # 有效 batch = 4 × 4 = 16
    learning_rate=2e-4,
    warmup_ratio=0.03,
    lr_scheduler_type="cosine",
    bf16=True,
    logging_steps=10,
    save_steps=200,
    save_total_limit=3,
    gradient_checkpointing=True,         # 用计算换显存
    optim="paged_adamw_8bit",            # 8-bit Adam, 进一步省显存
    max_grad_norm=1.0,
    report_to="wandb",                   # 可选, 日志发送到 W&B
)

# ===== 7. SFTTrainer =====
trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    args=training_args,
    max_seq_length=2048,
    packing=True,                        # 多条短样本打包到一个序列
)

# ===== 8. 开始训练 =====
trainer.train()

# ===== 9. 保存 adapter =====
trainer.save_model("./sft_output/final_adapter")
tokenizer.save_pretrained("./sft_output/final_adapter")
```

### 评估指标

| 指标 | 说明 | 适用场景 |
|------|------|---------|
| Training Loss | 训练损失曲线 | 是否收敛 |
| Eval Loss | 验证集损失 | 过拟合检测 |
| Perplexity | 困惑度 (= exp(loss)) | 语言模型通用 |
| BLEU / ROUGE | N-gram 匹配 | 翻译/摘要 |
| Human Eval | 人工评测 | 最终效果 |
| MT-Bench | GPT-4 自动评分 | 对话能力 |
| MMLU / C-Eval | 多选题基准 | 知识能力 |

### 微调最佳实践

```
┌──────────────────────────────────────────────────────────┐
│                   微调最佳实践 Checklist                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  □ 数据准备                                               │
│    ├─ 数据清洗: 去重, 过滤低质量                            │
│    ├─ 数据量: SFT 通常 1K-100K 条                          │
│    ├─ 格式统一: Alpaca / ShareGPT / ChatML                │
│    └─ Train/Eval 划分: 90%/10%                            │
│                                                          │
│  □ 模型选择                                               │
│    ├─ 基座模型: Instruct 版本通常更适合 SFT                 │
│    ├─ 模型大小: 根据 GPU 显存选择                           │
│    └─ LoRA vs 全量: 数据少用 LoRA, 数据多可考虑全量          │
│                                                          │
│  □ 超参数                                                 │
│    ├─ 学习率: LoRA 用 1e-4 ~ 3e-4, 全量用 1e-5 ~ 5e-5     │
│    ├─ Epoch: 通常 1-5, 数据少时 3-5, 数据多时 1-2           │
│    ├─ Warmup: 3-10% steps                                │
│    ├─ Batch size: 尽量大 (梯度累积)                        │
│    └─ 序列长度: 根据数据分布, 通常 2048-4096               │
│                                                          │
│  □ 训练监控                                               │
│    ├─ Loss 曲线: 应平滑下降, 无震荡                        │
│    ├─ 梯度范数: 监控梯度爆炸                               │
│    ├─ 学习率曲线: warmup + cosine decay                   │
│    └─ 定期生成样本: 人工检查输出质量                        │
│                                                          │
│  □ 过拟合防范                                              │
│    ├─ 验证集 loss 上升 → 停止训练                          │
│    ├─ 减小 r, 增加 dropout                                │
│    ├─ 增加数据量或数据增强                                 │
│    └─ 减少 epoch                                          │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

<a id="s10"></a>

## 10 · 分布式训练通信原语

> 理解通信原语是理解分布式训练的基础。

### 核心通信操作

```
AllReduce (全归约):
  Before:  GPU0=[1,2]  GPU1=[3,4]  GPU2=[5,6]
  After:   GPU0=[9,12] GPU1=[9,12] GPU2=[9,12]    (sum)
  用途: DDP 梯度同步

AllGather (全收集):
  Before:  GPU0=[A]  GPU1=[B]  GPU2=[C]
  After:   GPU0=[A,B,C]  GPU1=[A,B,C]  GPU2=[A,B,C]
  用途: FSDP forward 收集完整参数

ReduceScatter (归约散射):
  Before:  GPU0=[1,2,3]  GPU1=[4,5,6]  GPU2=[7,8,9]
  After:   GPU0=[12]     GPU1=[15]     GPU2=[18]
  用途: FSDP backward 梯度归约并分片

All-to-All (全交换):
  Before:  GPU0=[A0,A1,A2]  GPU1=[B0,B1,B2]  GPU2=[C0,C1,C2]
  After:   GPU0=[A0,B0,C0]  GPU1=[A1,B1,C1]  GPU2=[A2,B2,C2]
  用途: MoE expert parallelism token 路由

Broadcast (广播):
  Before:  GPU0=[DATA]  GPU1=[?]  GPU2=[?]
  After:   GPU0=[DATA]  GPU1=[DATA]  GPU2=[DATA]
  用途: 初始化时同步模型参数
```

### 通信带宽层次

```
通信带宽层次 (决定并行策略选择):

┌────────────────────────────────┐
│ 同一 GPU 内 (HBM)              │  ~3 TB/s (H100)
├────────────────────────────────┤
│ 同节点 GPU 间 (NVLink/NVSwitch) │  ~900 GB/s (H100)
├────────────────────────────────┤
│ 跨节点 (InfiniBand 400Gbps)     │  ~50 GB/s
├────────────────────────────────┤
│ 跨节点 (RoCE 100Gbps)           │  ~12 GB/s
└────────────────────────────────┘

策略映射:
  NVLink → TP (通信密集)
  InfiniBand → PP, FSDP (通信相对稀疏)
```

---

<a id="s11"></a>

## 11 · 对齐技术: RLHF / DPO / PPO / KTO

### 为什么需要对齐 (Alignment)

大模型训练通常遵循三阶段流水线:

```
三阶段训练流程:

┌─────────────┐     ┌───────────────┐     ┌──────────────────┐
│  Pre-train   │────▶│  SFT (微调)    │────▶│  Alignment (对齐) │
│  海量语料     │     │  指令格式学习   │     │  人类偏好对齐      │
│  学会"语言"   │     │  学会"格式"     │     │  学会"价值观"      │
└─────────────┘     └───────────────┘     └──────────────────┘
```

**SFT 的局限性**:
- SFT 只教模型按指令格式输出, 但**不能区分好的回答和坏的回答**
- 模型可能生成格式正确但内容有害/不准确/啰嗦的回答
- SFT 的 loss (next token prediction) 无法编码人类偏好

**对齐解决的问题**:
- 有用性 (Helpful): 回答真正有帮助
- 无害性 (Harmless): 不生成有害/歧视/暴力内容
- 诚实性 (Honest): 不编造事实, 不自信地胡说
- 核心信号: **人类偏好** — 给定同一个问题, 哪个回答更好

### RLHF (Reinforcement Learning from Human Feedback)

RLHF 是最早被广泛使用的对齐方法 (InstructGPT / ChatGPT):

```
RLHF 三步流程:

Step 1: SFT Model
  基础模型 + 指令数据 → SFT 模型 (作为 PPO 的初始策略)

Step 2: Reward Model (RM) 训练
  prompt → SFT 模型生成多条回答 → 人工标注偏好排序
  数据格式: (prompt, chosen_response, rejected_response)
  训练目标: RM(chosen) > RM(rejected)

  Loss_RM = -log σ(r(x, y_w) - r(x, y_l))

  其中 y_w = chosen (好回答), y_l = rejected (差回答)

Step 3: PPO 优化策略模型
  目标: 最大化 Reward, 同时不偏离参考模型太远

  max_π  E[R(x, y)] - β × KL(π || π_ref)

  β 控制 KL 惩罚强度, 防止 reward hacking
```

**PPO 训练中的四个模型**:

```
PPO 训练时需要同时加载 4 个模型:

┌─────────────────────────────────────────────────┐
│  Actor (策略模型)      ← 被优化的模型              │
│  Critic (价值模型)     ← 估计状态价值, 辅助训练      │
│  Reference (参考模型)  ← 冻结的 SFT 模型, 算 KL     │
│  Reward (奖励模型)     ← 冻结, 给出奖励分数          │
└─────────────────────────────────────────────────┘

显存占用 (7B 模型): 4 × 7B ≈ 28B 参数 → ~56GB (BF16)
实际加上梯度+优化器: 需要 4-8 张 A100 80GB
```

**代码示例 (trl PPOTrainer)**:

```python
from trl import PPOTrainer, PPOConfig, AutoModelForCausalLMWithValueHead
from transformers import AutoTokenizer

# 加载模型
model = AutoModelForCausalLMWithValueHead.from_pretrained("sft-model-path")
ref_model = AutoModelForCausalLMWithValueHead.from_pretrained("sft-model-path")
tokenizer = AutoTokenizer.from_pretrained("sft-model-path")
reward_model = ...  # 预训练好的奖励模型

# PPO 配置
ppo_config = PPOConfig(
    batch_size=16,
    learning_rate=1e-5,
    ppo_epochs=4,            # 每批数据训练的 epoch 数
    init_kl_coef=0.2,        # KL 惩罚系数 β
    target_kl=6.0,           # 目标 KL 散度
    mini_batch_size=4,
)

# 训练循环
ppo_trainer = PPOTrainer(ppo_config, model, ref_model, tokenizer)

for batch in dataloader:
    query_tensors = tokenizer(batch["prompt"], return_tensors="pt").input_ids

    # Step 1: Actor 生成回答
    response_tensors = ppo_trainer.generate(query_tensors, max_new_tokens=256)

    # Step 2: Reward Model 打分
    rewards = reward_model.score(query_tensors, response_tensors)

    # Step 3: PPO 更新 (自动计算 KL 惩罚 + 策略梯度)
    stats = ppo_trainer.step(query_tensors, response_tensors, rewards)
```

**RLHF 的缺点**:
- 训练极不稳定: PPO 超参数敏感, 容易崩溃
- 显存需求巨大: 4 个模型同时在 GPU 上
- Reward Hacking: 策略模型学会欺骗奖励模型而非真正提升质量
- 工程复杂度高: 需要协调多个模型的训练和推理

### DPO (Direct Preference Optimization)

DPO 是 2023 年提出的突破性方法, 核心思想: **跳过 Reward Model, 直接从偏好数据优化策略**。

```
DPO 核心推导:

RLHF 目标:
  max_π  E[R(x,y)] - β × KL(π || π_ref)

该目标的最优解存在闭式解:
  π*(y|x) = π_ref(y|x) × exp(R(x,y) / β) / Z(x)

反推可得 (把 R 用 π 和 π_ref 表示):
  R(x,y) = β × log(π(y|x) / π_ref(y|x)) + β × log Z(x)

代入 Bradley-Terry 偏好模型, Z(x) 恰好消掉:
  P(y_w > y_l | x) = σ(R(x, y_w) - R(x, y_l))

最终 DPO Loss:
  L_DPO = -log σ( β × [log π(y_w|x)/π_ref(y_w|x)
                       - log π(y_l|x)/π_ref(y_l|x)] )

含义: 让模型对 chosen 的对数概率比提升, rejected 的降低
本质: 把 RL 问题变成了一个二分类 loss
```

**DPO 只需 2 个模型**:

```
DPO 训练:

┌──────────────────────────────────────────┐
│  Policy Model (策略模型)  ← 被优化         │
│  Reference Model (参考模型) ← 冻结的 SFT   │
└──────────────────────────────────────────┘

对比 RLHF: 不需要 Reward Model, 不需要 Critic Model
显存节省约 50%, 训练流程大幅简化
```

**代码示例 (trl DPOTrainer)** — 非常简洁:

```python
from trl import DPOConfig, DPOTrainer
from transformers import AutoModelForCausalLM, AutoTokenizer
from datasets import load_dataset

# 加载模型
model = AutoModelForCausalLM.from_pretrained("sft-model-path")
tokenizer = AutoTokenizer.from_pretrained("sft-model-path")
# reference model 会自动从 model 复制

# 偏好数据格式
# 每条数据: {"prompt": "...", "chosen": "好回答", "rejected": "差回答"}
dataset = load_dataset("preference-dataset")

# DPO 配置
dpo_config = DPOConfig(
    output_dir="dpo-output",
    beta=0.1,                   # 温度参数, 控制偏离 ref 的程度
    learning_rate=5e-7,
    per_device_train_batch_size=4,
    num_train_epochs=3,
    gradient_accumulation_steps=4,
    logging_steps=10,
    bf16=True,
)

# 训练 — 一行搞定
trainer = DPOTrainer(
    model=model,
    args=dpo_config,
    train_dataset=dataset["train"],
    tokenizer=tokenizer,
)
trainer.train()
```

**DPO 优缺点**:
- **优点**: 训练稳定 (标准梯度下降), 实现简单, 显存友好
- **缺点**: 对数据质量更敏感 (没有 RM 做缓冲), 偏好对的标注质量直接决定效果

### KTO (Kahneman-Tversky Optimization)

KTO 进一步降低了数据要求: **不需要配对偏好数据, 只需要二元标签 (好/坏)**。

```
KTO 数据格式对比:

DPO 需要配对数据:
  {"prompt": "...", "chosen": "好回答A", "rejected": "差回答B"}
  → 同一个 prompt 需要同时有好和坏的回答

KTO 只需要单条标签:
  {"prompt": "...", "response": "某回答", "label": true/false}
  → 每条数据独立标注好或坏, 不需要配对
```

**基于前景理论 (Prospect Theory)**:

```
Kahneman-Tversky 前景理论核心:
  "损失的痛苦 > 等量收益的快乐" (Loss Aversion)

KTO Loss 设计:
  好回答: L_good = 1 - σ(β × [log π(y|x)/π_ref(y|x) - KL_ref])
  坏回答: L_bad  = 1 - σ(β × [KL_ref - log π(y|x)/π_ref(y|x)])

  其中 KL_ref 是参要点 (类似前景理论的 reference point)
  对坏回答的惩罚权重 > 对好回答的奖励权重 (不对称)
```

**KTO 适用场景**:
- 标注资源有限: 只需标注 "好/坏", 不需要比较两个回答
- 现有数据复用: 很多场景天然有二元反馈 (点赞/踩, 采纳/忽略)
- 标注一致性: 二元标签的标注者间一致性远高于偏好排序

### GRPO (Group Relative Policy Optimization)

GRPO 是 DeepSeek-R1 使用的对齐方法, 进一步简化了 RLHF:

```
GRPO 核心思想:

传统 PPO: 需要 Critic 模型估计 baseline (价值函数)
GRPO: 用组内相对排序替代 Critic

流程:
1. 对同一个 prompt, 采样 G 个回答 {y_1, y_2, ..., y_G}
2. 用 Reward Model 给每个回答打分 {r_1, r_2, ..., r_G}
3. 在组内做标准化: advantage_i = (r_i - mean(r)) / std(r)
4. 用标准化后的 advantage 做策略梯度更新

优势:
  - 去掉 Critic 模型 → 省 1 个模型的显存
  - 组内相对比较 → 更鲁棒, 减少 reward scale 敏感性
  - 训练更稳定, 同时保持 RL 的探索能力
```

### 对齐方法对比

```
┌──────────────────┬──────────────┬──────────────┬──────────────┬──────────────┐
│ 维度              │ RLHF (PPO)   │ DPO          │ KTO          │ GRPO         │
├──────────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ 是否需要 RM       │ 是           │ 否           │ 否            │ 是           │
│ 是否需要 Critic   │ 是           │ 否           │ 否            │ 否           │
│ 数据格式          │ 偏好对        │ 偏好对       │ 二元标签       │ 偏好对       │
│ 训练模型数        │ 4            │ 2            │ 2             │ 3            │
│ 训练稳定性        │ 低           │ 高           │ 高            │ 中-高        │
│ 显存需求          │ 非常高       │ 中            │ 中            │ 高           │
│ 在线/离线         │ 在线 (采样)   │ 离线         │ 离线          │ 在线 (采样)  │
│ 代表应用          │ ChatGPT      │ Llama-3/     │ 研究前沿      │ DeepSeek-R1  │
│                  │              │ Zephyr       │              │              │
│ 2025 主流度       │ 下降         │ 主流          │ 上升          │ 上升         │
└──────────────────┴──────────────┴──────────────┴──────────────┴──────────────┘

选择建议:
  数据充足 + 偏好对完整 → DPO (简单高效)
  标注资源有限         → KTO (只需好/坏标签)
  需要在线探索能力      → GRPO (DeepSeek 验证有效)
  除非有特殊理由, 否则 2025 年不建议从零搭 RLHF PPO
```

---

<a id="s12"></a>

## 12 · LLaMA-Factory: 一站式微调平台

### 概述

LLaMA-Factory 是目前最流行的开源 LLM 微调框架, 提供从数据准备到模型导出的完整工具链:

```
LLaMA-Factory 定位:

┌──────────────────────────────────────────────────────────┐
│                   LLaMA-Factory                           │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ 100+ 模型 │  │ SFT/RLHF │  │ Web UI   │  │ 一键导出  │ │
│  │ 开箱即用   │  │ DPO/KTO  │  │ + CLI    │  │ 合并量化  │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
│                                                          │
│  GitHub: https://github.com/hiyouga/LLaMA-Factory         │
│  Stars: 40k+ (截至 2025)                                  │
└──────────────────────────────────────────────────────────┘
```

### 核心特性

**支持的模型** (100+):

```
主流模型全覆盖:
  - LLaMA 系列: LLaMA-2, LLaMA-3, LLaMA-3.1
  - Qwen 系列: Qwen-1.5, Qwen-2, Qwen-2.5
  - ChatGLM 系列: ChatGLM3, GLM-4
  - Mistral / Mixtral
  - DeepSeek 系列: DeepSeek-V2, DeepSeek-R1 (蒸馏版)
  - Gemma, Phi-3, Yi, Baichuan, InternLM 等
  - 多模态: LLaVA, Qwen-VL
```

**支持的训练方法**:

```
训练方法矩阵:

┌──────────────┬───────────┬───────────┬───────────┐
│ 阶段          │ Full      │ LoRA      │ QLoRA     │
├──────────────┼───────────┼───────────┼───────────┤
│ Pre-training │ ✓         │ ✓         │ ✓         │
│ SFT          │ ✓         │ ✓         │ ✓         │
│ RLHF (PPO)   │ ✓         │ ✓         │ ✓         │
│ DPO / ORPO   │ ✓         │ ✓         │ ✓         │
│ KTO          │ ✓         │ ✓         │ ✓         │
└──────────────┴───────────┴───────────┴───────────┘

加速支持: FlashAttention-2, Unsloth, DeepSpeed, FSDP
量化支持: GPTQ, AWQ, AQLM, bitsandbytes (4/8-bit)
```

**内置评估**:

```
评估基准:
  - MMLU (英文通用知识)
  - CMMLU / C-Eval (中文通用知识)
  - MT-Bench (多轮对话质量)
  - 自定义评估数据集
```

### 快速上手

**安装**:

```bash
# 克隆仓库
git clone --depth 1 https://github.com/hiyouga/LLaMA-Factory.git
cd LLaMA-Factory

# 安装依赖
pip install -e ".[torch,metrics]"

# 验证安装
llamafactory-cli version
```

**Web UI 启动** (零代码微调):

```bash
# 启动可视化界面, 支持数据预览、参数配置、训练监控、模型对话
llamafactory-cli webui

# 指定端口和地址
GRADIO_SERVER_NAME=0.0.0.0 GRADIO_SERVER_PORT=7860 llamafactory-cli webui
```

**CLI 训练**:

```bash
# 使用预定义配置文件
llamafactory-cli train examples/train_lora/llama3_lora_sft.yaml

# DPO 训练
llamafactory-cli train examples/train_lora/llama3_lora_dpo.yaml

# 推理对话
llamafactory-cli chat examples/inference/llama3_lora_sft.yaml

# 模型导出 (合并 LoRA 权重)
llamafactory-cli export examples/merge_lora/llama3_lora_sft.yaml
```

### YAML 配置示例

**LoRA SFT 训练配置**:

```yaml
# llama3_lora_sft.yaml
### 模型配置
model_name_or_path: meta-llama/Meta-Llama-3-8B-Instruct
trust_remote_code: true

### 训练方法
stage: sft                    # 阶段: pt / sft / rm / ppo / dpo / kto
do_train: true
finetuning_type: lora         # 微调类型: full / lora / freeze

### LoRA 配置
lora_rank: 16
lora_alpha: 32
lora_dropout: 0.05
lora_target: all              # 目标模块: all = 所有线性层

### 数据配置
dataset: alpaca_zh            # 数据集名称 (在 data/dataset_info.json 注册)
template: llama3              # 对话模板
cutoff_len: 2048              # 最大序列长度
preprocessing_num_workers: 16

### 训练超参数
per_device_train_batch_size: 4
gradient_accumulation_steps: 8
learning_rate: 2.0e-4
num_train_epochs: 3.0
lr_scheduler_type: cosine
warmup_ratio: 0.1
max_grad_norm: 1.0

### 精度与加速
bf16: true
flash_attn: fa2               # FlashAttention-2

### 输出
output_dir: saves/llama3-8b/lora/sft
logging_steps: 10
save_steps: 500
save_total_limit: 3
```

**DPO 训练配置**:

```yaml
# llama3_lora_dpo.yaml
### 模型配置
model_name_or_path: meta-llama/Meta-Llama-3-8B-Instruct
adapter_name_or_path: saves/llama3-8b/lora/sft    # 加载 SFT 阶段的 LoRA

### 训练方法
stage: dpo
do_train: true
finetuning_type: lora
pref_beta: 0.1                 # DPO 的 β 参数
pref_loss: sigmoid             # DPO loss 类型

### 数据配置
dataset: dpo_zh_demo           # 偏好数据集
template: llama3

### 训练超参数
per_device_train_batch_size: 2
gradient_accumulation_steps: 8
learning_rate: 5.0e-7          # DPO 学习率通常更小
num_train_epochs: 2.0
bf16: true

### 输出
output_dir: saves/llama3-8b/lora/dpo
```

### 自定义数据集注册

```json
// data/dataset_info.json 中添加自定义数据集
{
  "my_custom_sft": {
    "file_name": "my_data.json",
    "formatting": "alpaca",
    "columns": {
      "prompt": "instruction",
      "query": "input",
      "response": "output"
    }
  },
  "my_custom_dpo": {
    "file_name": "my_preference_data.json",
    "formatting": "alpaca",
    "ranking": true,
    "columns": {
      "prompt": "instruction",
      "chosen": "chosen_response",
      "rejected": "rejected_response"
    }
  }
}
```

### 典型工作流

```
LLaMA-Factory 完整工作流:

1. 准备数据
   └── 转换为 Alpaca/ShareGPT 格式 → 注册到 dataset_info.json

2. SFT 微调
   └── llamafactory-cli train sft_config.yaml
       ├── 自动加载模型 + 数据
       ├── 训练监控 (TensorBoard / WandB)
       └── 保存 LoRA adapter

3. 对齐训练 (可选)
   └── llamafactory-cli train dpo_config.yaml
       └── 加载 SFT adapter → DPO 继续训练

4. 评估
   └── llamafactory-cli eval eval_config.yaml
       └── MMLU / CMMLU 等基准测试

5. 导出部署
   └── llamafactory-cli export merge_config.yaml
       ├── 合并 LoRA 权重到基础模型
       └── 输出完整模型 → vLLM / TGI 部署
```

### 与其他微调工具对比

```
┌──────────────────┬────────────┬─────────────┬───────────┬──────────────────┐
│ 工具              │ 模型支持    │ 训练方法     │ 可视化     │ 核心优势          │
├──────────────────┼────────────┼─────────────┼───────────┼──────────────────┤
│ LLaMA-Factory    │ 100+       │ 全方法       │ Web UI    │ 开箱即用, 社区活跃  │
│ Unsloth          │ 20+        │ LoRA/QLoRA  │ 无        │ 训练速度最快       │
│ Swift (魔搭)      │ 50+        │ 全方法       │ Web UI    │ 阿里生态集成       │
│ XTuner           │ 20+        │ LoRA/QLoRA  │ 无        │ 轻量, 配置灵活     │
│ Axolotl          │ 30+        │ Full/LoRA   │ 无        │ 社区方案多         │
│ torchtune        │ 10+        │ Full/LoRA   │ 无        │ PyTorch 原生      │
└──────────────────┴────────────┴─────────────┴───────────┴──────────────────┘

选择建议:
  快速实验 / 不熟悉代码      → LLaMA-Factory (Web UI 点击即训)
  追求极致训练速度           → Unsloth
  阿里云 / 魔搭社区生态       → Swift
  PyTorch 原生 + 生产级      → torchtune
  需要 SFT + DPO 全流程      → LLaMA-Factory (一站式最方便)
```

---

<a id="s13"></a>

## 13 · 知识图谱

```
分布式训练与参数高效微调 (22.05)
│
├── 分布式训练基础
│   ├── 为什么需要 → 模型太大 (7B-405B), 单卡装不下
│   ├── 内存分析 → 参数 + 梯度 + 优化器 = 16 Bytes/param (FP32 Adam)
│   └── 混合精度 → BF16 训练, 节省激活/梯度显存
│
├── 数据并行
│   ├── DDP → 完整模型副本 + AllReduce 梯度同步
│   ├── FSDP → ZeRO-3 的 PyTorch 实现, 全分片
│   └── FSDP2 → DTensor 重写, per-param sharding, 支持混合并行
│
├── 模型并行
│   ├── TP (张量并行) → 层内切分, 需 NVLink, AllReduce
│   ├── PP (流水线并行) → 层间切分, 跨节点 P2P, 1F1B 调度
│   ├── EP (专家并行) → MoE 专用, All-to-All 通信
│   └── 混合并行 → 3D (DP+TP+PP), 4D (+EP), Megatron-LM
│
├── DeepSpeed ZeRO
│   ├── Stage 1 → 分片优化器 (~4x)
│   ├── Stage 2 → + 分片梯度 (~8x)
│   ├── Stage 3 → + 分片参数 (线性扩展)
│   └── ZeRO-Offload → CPU/NVMe 卸载
│
├── LoRA 低秩适配
│   ├── 原理 → W' = W + BA, 只训练 A/B
│   ├── 参数效率 → 0.26% 可训练 (8B 模型, r=16)
│   └── 超参数 → r (秩), alpha (缩放), target_modules
│
├── QLoRA
│   ├── NF4 量化 → 正态分布感知的 4-bit
│   ├── 双重量化 → 量化量化常数
│   └── 效果 → 8B 模型微调仅需 ~6GB 显存
│
├── Unsloth
│   ├── Triton kernel → 融合 Attention/MLP/CE/RoPE
│   └── 效果 → 2x 速度, 60% 显存节省
│
├── PEFT 全景
│   ├── LoRA / QLoRA / LoRA-FA / DoRA
│   ├── Prefix Tuning / P-Tuning v2
│   └── 选择策略 → 根据 GPU 显存和数据量
│
├── 对齐技术 (Alignment)
│   ├── RLHF → SFT + RM + PPO, 4 个模型, 训练复杂
│   ├── DPO → 跳过 RM, 偏好对直接优化, 简单稳定
│   ├── KTO → 只需好/坏二元标签, 前景理论
│   ├── GRPO → DeepSeek-R1, 组内相对排序, 去掉 Critic
│   └── 趋势 → DPO 主流, GRPO 上升, PPO 下降
│
├── LLaMA-Factory
│   ├── 定位 → 一站式微调平台, 100+ 模型, Web UI + CLI
│   ├── 训练方法 → SFT / DPO / KTO / RLHF / Full / LoRA / QLoRA
│   ├── 加速 → FlashAttention-2, Unsloth, DeepSpeed, FSDP
│   └── 工作流 → 数据 → SFT → 对齐 → 评估 → 导出
│
└── 微调实践
    ├── 数据格式 → Alpaca / ShareGPT / ChatML
    ├── 训练流程 → SFTTrainer (trl)
    ├── 评估 → Loss, Perplexity, MT-Bench
    └── 最佳实践 → 学习率, epoch, 过拟合防范
```

---

> **22.05 总结**: 分布式训练解决 "装不下" 的问题 (DP/TP/PP/EP),
> PEFT 解决 "训不起" 的问题 (LoRA/QLoRA/Unsloth),
> 对齐技术解决 "不听话" 的问题 (RLHF/DPO/KTO/GRPO),
> LLaMA-Factory 让全流程 "开箱即用"。
> 四者结合, 让从消费级 GPU 到千卡集群都能高效训练、微调和对齐大模型。

---

[← 上一篇 · KV Cache 复用与推理加速](Day04-KV-Cache优化与推理加速.md) · [本单元目录](../../CATALOG.md#unit-22) · [下一篇 · GPU 集群资源与工作负载编排 →](Day06-GPU基础设施与集群编排.md)
