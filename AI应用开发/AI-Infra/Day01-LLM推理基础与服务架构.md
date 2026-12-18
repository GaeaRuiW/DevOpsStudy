# 大模型推理服务架构

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [22 AI 基础设施与平台设计](../../CATALOG.md#unit-22) · 第 01 课

> **学习目标**　怎样把请求路由、推理执行和流式输出分配给不同组件？

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · 为什么需要关注 LLM 推理](#s01)
- [02 · Transformer 架构速览](#s02)
- [03 · LLM 推理两阶段：Prefill 与 Decode](#s03)
- [04 · 核心性能指标](#s04)
- [05 · Continuous Batching（连续批处理）](#s05)
- [06 · KV Cache 基础](#s06)
- [07 · 模型并行基础 (Parallelism Primer)](#s07)
- [08 · LLM 服务架构模式](#s08)
- [09 · 主流推理框架速览](#s09)
- [10 · 完整代码示例](#s10)
- [11 · 知识图谱](#s11)

</details>

<a id="s01"></a>

## 01 · 为什么需要关注 LLM 推理

### LLM 推理 vs 传统模型推理

传统的深度学习推理（图像分类、目标检测等）与 LLM 推理有本质不同：

| 维度 | 传统模型推理 | LLM 推理 |
|------|-------------|----------|
| 输出形式 | 固定维度向量/矩阵 | 变长 token 序列 |
| 生成方式 | 单次前向传播 | 自回归逐 token 生成 |
| 延迟特征 | 固定延迟 | 延迟随输出长度线性增长 |
| 内存模式 | 与 batch 线性相关 | KV Cache 随序列长度爆炸增长 |
| 计算瓶颈 | 通常 compute-bound | Prefill compute-bound + Decode memory-bound |
| 模型规模 | 百万~十亿参数 | 数十亿~万亿参数 |
| 单次推理成本 | < $0.001 | $0.01 ~ $0.10 |

> **核心认知**: 传统推理是"一次算完"，LLM 推理是"边算边输出"。这一本质差异决定了 LLM 推理需要完全不同的系统设计。

### 推理成本在 AI 应用中的占比

```
┌─────────────────────────────────────────────────────┐
│           AI 应用全生命周期成本分布                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  训练 (Training)     ████░░░░░░░░░░░░░░░░  ~5-10%   │
│  推理 (Inference)    ████████████████████  ~85-90%   │
│  数据/其他            ██░░░░░░░░░░░░░░░░░░  ~5%      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

以 GPT-4 级别模型为例：
- 训练一次: ~$100M（一次性投入）
- 推理服务: 每天数百万请求，每月 GPU 成本可达 $10M+
- **推理成本占 AI 应用总 TCO 的 90% 以上**

> **工程启示**: 推理优化每降低 10% 的成本，对于大规模服务意味着每年节省数百万美元。这就是为什么 vLLM、SGLang 等推理框架如此重要。

### 自回归生成机制 (Autoregressive Generation)

LLM（如 GPT、Llama）基于 Transformer Decoder 架构，生成过程是严格的自回归：

```
输入: "今天天气"

Step 1: model("今天天气")      → "真"     (Prefill: 处理全部输入)
Step 2: model("今天天气真")     → "不"     (Decode: 基于 KV Cache)
Step 3: model("今天天气真不")   → "错"     (Decode: 基于 KV Cache)
Step 4: model("今天天气真不错") → "<EOS>"  (Decode: 生成结束)

输出: "真不错"
```

```python
# 自回归生成的简化伪代码
def autoregressive_generate(model, input_tokens, max_new_tokens):
    """
    LLM 自回归生成的核心逻辑
    """
    # Phase 1: Prefill — 并行处理所有输入 token
    logits, kv_cache = model.forward(input_tokens)   # 一次前向传播
    next_token = sample(logits[:, -1, :])             # 取最后一个位置的 logits
    output_tokens = [next_token]

    # Phase 2: Decode — 逐 token 生成
    for step in range(max_new_tokens - 1):
        # 每次只输入 1 个 token，复用 KV Cache
        logits, kv_cache = model.forward(
            next_token.unsqueeze(0),
            past_kv_cache=kv_cache
        )
        next_token = sample(logits[:, -1, :])

        if next_token == EOS_TOKEN:
            break

        output_tokens.append(next_token)

    return output_tokens
```

> **关键约束**: 每个 token 的生成都依赖于前面所有 token 的结果，**无法并行化 decode 阶段的各个 step**。这是 LLM 推理延迟的根本原因。

---

<a id="s02"></a>

## 02 · Transformer 架构速览

在深入推理优化之前，我们需要先理解 Transformer 架构的核心组件。当前主流 LLM（GPT、LLaMA、Qwen、Mistral 等）都基于 **Transformer Decoder-Only** 架构，但在具体实现上各有创新。本节系统梳理这些关键模块。

### Self-Attention 核心公式

Self-Attention 是 Transformer 的灵魂。给定输入序列，模型通过三个线性投影得到 Query (Q)、Key (K)、Value (V)：

- **Q (Query)**: 当前 token 想要"查询"的信息表示
- **K (Key)**: 每个 token 提供的"索引"表示，用于与 Q 计算相关性
- **V (Value)**: 每个 token 提供的"内容"表示，根据相关性加权聚合

核心计算公式：

```
Attention(Q, K, V) = softmax(Q · K^T / √d_k) · V

其中:
  Q = X · W_Q    # (n, d_k)
  K = X · W_K    # (n, d_k)
  V = X · W_V    # (n, d_v)
  d_k = 每个 head 的维度
  n   = 序列长度
```

**复杂度分析**:
- `Q · K^T` 的计算复杂度为 **O(n² · d_k)**，即序列长度的平方
- 这就是为什么长序列推理代价极高的根本原因
- 后续的 FlashAttention、稀疏注意力等优化都是在解决这个 O(n²) 问题

**Multi-Head Attention (MHA)**:

```
MultiHead(Q, K, V) = Concat(head_1, ..., head_h) · W_O

其中每个 head_i = Attention(Q · W_Qi, K · W_Ki, V · W_Vi)
h = head 数量, 每个 head 维度 d_k = d_model / h
```

多头机制让模型能同时关注不同子空间的信息（如语法关系、语义关系等）。

### 位置编码演进

Transformer 本身是置换不变的（permutation invariant），没有位置编码就无法区分 token 顺序。位置编码的演进直接影响模型的长序列外推能力。

**Absolute Position Encoding (Sinusoidal)**

原始 Transformer (Vaswani et al., 2017) 使用正弦/余弦函数：

```
PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

- 优点: 简单，可推广到任意长度
- 缺点: 无法真正捕捉相对位置关系，外推能力弱

**RoPE (Rotary Position Embedding)**

LLaMA / Qwen / Mistral 等主流模型采用。核心思想是通过旋转矩阵编码相对位置：

```
RoPE 将位置信息编码为向量的旋转角度:
  q_m = R(m) · q    # 对位置 m 的 query 施加旋转
  k_n = R(n) · k    # 对位置 n 的 key 施加旋转

则内积 q_m^T · k_n 自然只依赖相对位置 (m - n)
```

- 优点: 天然编码相对位置，长序列外推能力强，兼容 KV Cache
- 被 NTK-aware Scaling、YaRN 等方法进一步增强以支持超长上下文

**ALiBi (Attention with Linear Biases)**

BLOOM / MPT 采用。不修改 Q/K 的 embedding，而是在注意力得分上加线性偏置：

```
Attention Score = Q · K^T / √d_k + bias

bias[i][j] = -m · |i - j|    # m 是每个 head 的斜率, 距离越远惩罚越大
```

- 优点: 实现简单，零额外参数，外推能力好
- 缺点: 线性衰减假设可能过于简化

**位置编码对比表**:

| 特性 | Absolute (Sinusoidal) | RoPE | ALiBi |
|------|----------------------|------|-------|
| 编码类型 | 绝对位置 | 相对位置 (旋转) | 相对位置 (偏置) |
| 额外参数 | 无 (固定函数) | 无 (固定旋转矩阵) | 无 (固定斜率) |
| 作用位置 | 加到输入 embedding | 作用于 Q, K | 加到 attention score |
| 长序列外推 | 弱 | 强 (配合扩展方法) | 强 |
| 代表模型 | 原始 Transformer | LLaMA, Qwen, Mistral | BLOOM, MPT |
| 当前主流度 | 已淘汰 | ★★★★★ 主流 | ★★★ 部分使用 |

### Normalization 技术

归一化层对训练稳定性和推理性能至关重要。

**LayerNorm (原始 Transformer)**:

```
LayerNorm(x) = γ · (x - μ) / √(σ² + ε) + β

其中 μ = mean(x), σ² = var(x), γ 和 β 是可学习参数
```

**RMSNorm (LLaMA 系列采用)**:

```
RMSNorm(x) = γ · x / √(mean(x²) + ε)

对比 LayerNorm:
  - 去掉了均值偏移 (centering), 去掉了偏置 β
  - 只用均方根 (Root Mean Square) 做缩放
  - 计算量减少约 10-15%, 效果持平或更好
```

**Pre-Norm vs Post-Norm**:

```
Post-Norm (原始 Transformer):          Pre-Norm (LLaMA 等现代模型):
  x → Attention → Add → LayerNorm       x → RMSNorm → Attention → Add
  x → FFN       → Add → LayerNorm       x → RMSNorm → FFN       → Add
```

- **Post-Norm**: 梯度流经残差连接后再归一化，深层网络训练不稳定
- **Pre-Norm**: 先归一化再计算，梯度更稳定，允许更大学习率，已成为主流选择

### 激活函数

FFN (Feed-Forward Network) 层的激活函数也在持续演进：

**演进路线: ReLU → GELU → SwiGLU**

```
ReLU(x)  = max(0, x)                          # 简单但有"死神经元"问题
GELU(x)  = x · Φ(x)                           # 高斯误差加权, GPT/BERT 使用
Swish(x) = x · sigmoid(βx)                    # 平滑版 ReLU
SwiGLU(x, W₁, W₂) = Swish(x · W₁) ⊗ (x · W₂)  # 门控线性单元
```

**SwiGLU 详解** (LLaMA / PaLM 使用):

```
标准 FFN:     FFN(x) = ReLU(x · W₁) · W₂
SwiGLU FFN:   FFN(x) = (Swish(x · W_gate) ⊗ (x · W_up)) · W_down

⊗ 表示逐元素乘法 (element-wise multiplication)
```

- **门控机制**: `Swish(x · W_gate)` 作为门控信号，控制 `x · W_up` 中哪些信息通过
- **效果**: 相比 ReLU/GELU，在同等参数量下表现更好（Google PaLM 论文验证）
- **代价**: 引入第三个权重矩阵 `W_gate`，FFN 隐层维度通常调整为 `(2/3) × 4d` 以保持总参数量不变

### Decoder-Only 架构

当前主流 LLM 几乎全部采用 Decoder-Only 架构（GPT、LLaMA、Qwen、Mistral 等）。

**Causal Attention Mask (因果注意力掩码)**:

```
Attention Mask (4 个 token 的示例):

     t1  t2  t3  t4
t1 [  1   0   0   0 ]    t1 只能看到自己
t2 [  1   1   0   0 ]    t2 能看到 t1, t2
t3 [  1   1   1   0 ]    t3 能看到 t1, t2, t3
t4 [  1   1   1   1 ]    t4 能看到所有 token

0 的位置在 softmax 之前设为 -∞, 从而使得注意力权重为 0
```

这保证了生成第 i 个 token 时，只能看到前 i-1 个 token，维持自回归特性。

**三种架构对比**:

| 架构 | 代表模型 | Attention 方式 | 典型任务 |
|------|---------|---------------|---------|
| Encoder-Only | BERT | 双向 (Bidirectional) | 文本分类、NER、语义理解 |
| Encoder-Decoder | T5, BART | 交叉注意力 (Cross-Attention) | 翻译、摘要、Seq2Seq |
| **Decoder-Only** | **GPT, LLaMA** | **单向因果 (Causal)** | **文本生成 (通用)** |

**为什么 GPT 系列都选 Decoder-Only?**

1. **统一范式**: 所有任务都统一为"给定前文，预测下一个 token"，无需为不同任务设计不同架构
2. **Scaling Law 友好**: 参数量、数据量增加时性能提升最可预测
3. **生成效率**: 因果注意力天然适配 KV Cache，推理时已计算的 KV 可以复用
4. **训练简单**: 每个位置都可以作为预测目标，数据利用率高

### Transformer Decoder Block 结构图

一个完整的 Decoder Block（以 LLaMA 架构为例）:

```
输入 x (token embeddings + RoPE)
  │
  ├──────────────────────────┐
  │                          │ (残差连接)
  ▼                          │
┌──────────────┐             │
│   RMSNorm    │  ← Pre-Norm│
└──────┬───────┘             │
       ▼                     │
┌──────────────┐             │
│  GQA / MHA   │  ← Causal Masked Self-Attention
│  (Q, K, V)   │    + RoPE on Q, K
└──────┬───────┘             │
       ▼                     │
     (+) ◄───────────────────┘  ← Add (残差)
       │
       ├──────────────────────┐
       │                      │ (残差连接)
       ▼                      │
┌──────────────┐              │
│   RMSNorm    │  ← Pre-Norm │
└──────┬───────┘              │
       ▼                      │
┌──────────────┐              │
│   FFN        │              │
│  (SwiGLU)    │  ← gate + up + down 三个线性层
└──────┬───────┘              │
       ▼                      │
     (+) ◄────────────────────┘  ← Add (残差)
       │
       ▼
输出 (送入下一个 Decoder Block)
```

### LLaMA 架构创新总结

LLaMA 系列相对于原始 Transformer 做了多项工程化改进，这些改进已成为后续开源模型的标准配置：

| 组件 | 原始 Transformer (2017) | LLaMA (2023) | 改进原因 |
|------|------------------------|-------------|---------|
| Normalization | LayerNorm (Post-Norm) | RMSNorm (Pre-Norm) | 训练更稳定，计算更快 |
| 位置编码 | Sinusoidal (绝对) | RoPE (旋转相对) | 更好的长序列外推能力 |
| 激活函数 | ReLU | SwiGLU | 门控机制，同参数量效果更好 |
| 注意力机制 | MHA (Multi-Head) | GQA (Grouped-Query) | KV 头共享，推理显存大幅降低 |
| 词表 | BPE (固定) | SentencePiece BPE | 多语言支持更好 |
| FFN 隐层维度 | 4 × d_model | (2/3) × 4 × d_model | 配合 SwiGLU 的三矩阵结构 |

> **理解这些架构细节的意义**: 后续章节讨论的 KV Cache 优化（GQA 减少 KV 头数）、长序列推理（RoPE 外推）、量化部署（RMSNorm 更利于量化）等，都直接依赖对这些组件的理解。掌握"模型是什么"，才能真正理解"推理怎么优化"。

---

<a id="s03"></a>

## 03 · LLM 推理两阶段：Prefill 与 Decode

这是理解 LLM 推理优化的最核心概念，所有后续的 KV Cache、Continuous Batching、PD 分离等技术都建立在这个基础之上。

### Prefill 阶段（预填充）

**核心任务**: 处理完整的 input prompt，生成第一个输出 token 和初始 KV Cache。

```
┌──────────────────────────────────────────────────────────┐
│                    Prefill 阶段                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Input Tokens: [T1, T2, T3, ..., Tn]  (n 个 token)       │
│                  │   │   │        │                       │
│                  ▼   ▼   ▼        ▼                       │
│            ┌─────────────────────────┐                   │
│            │   Transformer Layers    │  ← 并行处理        │
│            │   (所有 token 同时计算)   │    所有 input      │
│            └─────────┬───────────────┘    tokens          │
│                      │                                    │
│              ┌───────┴───────┐                            │
│              ▼               ▼                            │
│        KV Cache 生成    First Token 输出                   │
│        (存储中间状态)    (第一个生成的 token)                │
│                                                          │
│  特征: compute-bound (计算密集型)                          │
│  瓶颈: GPU FLOPS                                         │
│  GPU 利用率: 高 (大量矩阵乘法可并行)                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**Prefill 计算量估算**:

```
Prefill FLOPS ≈ 2 * P * N

其中:
  P = 模型参数量 (e.g., 70B = 7 × 10^10)
  N = input token 数量
  2 = 每个参数在矩阵乘法中贡献 2 次浮点运算 (乘 + 加)

示例: Llama-3-70B, input = 2048 tokens
  FLOPS ≈ 2 × 70 × 10^9 × 2048 ≈ 2.87 × 10^14 = 287 TFLOPS
  A100 (BF16 峰值 312 TFLOPS) → 理论最小耗时 ≈ 0.92s
  实际耗时 (考虑效率 ~60%): ≈ 1.5s
```

### Decode 阶段（解码）

**核心任务**: 逐 token 自回归生成，每步只处理 1 个新 token，利用已缓存的 KV Cache。

```
┌──────────────────────────────────────────────────────────┐
│                    Decode 阶段                            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Step k: 输入 1 个 token [Tk]                             │
│                  │                                        │
│                  ▼                                        │
│         ┌────────────────┐     ┌──────────────┐          │
│         │  Transformer   │◄────│  KV Cache    │          │
│         │  Forward Pass  │     │  (已缓存的    │          │
│         │  (仅 1 token)  │     │   K,V 向量)  │          │
│         └───────┬────────┘     └──────────────┘          │
│                 │                                         │
│          ┌──────┴──────┐                                  │
│          ▼             ▼                                  │
│    更新 KV Cache   输出 Token [Tk+1]                      │
│                                                          │
│  特征: memory-bound (内存带宽密集型)                       │
│  瓶颈: GPU 内存带宽 (HBM bandwidth)                      │
│  GPU 利用率: 极低 (大量时间花在读 KV Cache)                │
│                                                          │
│  每一步重复上述过程，直到生成 EOS 或达到 max_length         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**Decode 单步计算量估算**:

```
Decode FLOPS per step ≈ 2 * P * 1 = 2P

示例: Llama-3-70B
  FLOPS per step ≈ 2 × 70 × 10^9 = 140 GFLOPS
  A100 峰值 312 TFLOPS → 理论只需 0.45ms
  但实际需要加载全部权重 (70B × 2 bytes = 140 GB)
  A100 HBM 带宽 2 TB/s → 加载时间 ≈ 70ms
  实际耗时受 **内存带宽** 限制，而非计算能力
```

### 两阶段对比全景图

```
时间轴 ──────────────────────────────────────────────────────►

请求到达
  │
  ▼
  ┌──────────────────┐  ┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐
  │    Prefill        │  │D1││D2││D3││D4││D5││D6││D7││D8│
  │  (处理 prompt)    │  │  ││  ││  ││  ││  ││  ││  ││  │
  │  compute-bound    │  │  ││  ││  ││  ││  ││  ││  ││  │
  └──────────────────┘  └──┘└──┘└──┘└──┘└──┘└──┘└──┘└──┘
  │                     │         Decode 阶段              │
  │◄──── TTFT ─────────►│◄─────  memory-bound  ──────────►│
  │                     │         逐 token 生成             │
                        │◄ TPOT ►│
```

| 维度 | Prefill 阶段 | Decode 阶段 |
|------|-------------|-------------|
| 处理 token 数 | N 个 (整个 prompt) | 每步 1 个 |
| 计算量 | 2PN (大) | 2P (小) |
| 计算特征 | Compute-bound | Memory-bound |
| 瓶颈资源 | GPU FLOPS | HBM 带宽 |
| GPU 计算利用率 | 高 (50-70%) | 极低 (<5%) |
| 耗时占比 | 10-30% | 70-90% |
| 优化方向 | FlashAttention, 量化 | Batching, KV Cache 优化 |

> **核心洞见**: Prefill 是"把 GPU 算力喂饱"的过程，Decode 是"不断从内存搬数据"的过程。两者的优化策略完全不同，这就是为什么后来出现了 PD 分离架构。

---

<a id="s04"></a>

## 04 · 核心性能指标

### 指标定义与公式

掌握以下指标是评估和优化 LLM 推理系统的基础：

| 指标 | 全称 | 定义 | 公式 | 典型值 (70B 模型, A100) |
|------|------|------|------|------------------------|
| TTFT | Time To First Token | 从请求到达到第一个 token 返回的时间 | TTFT = Prefill 时间 | 500ms - 3s |
| TPOT | Time Per Output Token | 生成每个输出 token 的平均时间 | TPOT = (总时间 - TTFT) / output_tokens | 30ms - 100ms |
| ITL | Inter-Token Latency | 相邻两个 token 之间的延迟 | ITL = t(token_i+1) - t(token_i) | 30ms - 100ms |
| Throughput | 吞吐量 | 系统每秒生成的总 token 数 | tokens/s = total_tokens / time | 1000-5000 tok/s |
| QPS | Queries Per Second | 每秒处理的请求数 | requests/s | 10-100 req/s |
| E2E Latency | 端到端延迟 | 完整请求的总耗时 | TTFT + TPOT × output_length | 3s - 30s |

### TTFT vs TPOT：不同场景的优先级

```python
# 不同应用场景对指标的侧重

scenarios = {
    "实时聊天 (ChatGPT-like)": {
        "priority": "TTFT > TPOT",
        "reason": "用户期望快速看到第一个字，流式输出可以掩盖 TPOT",
        "TTFT_SLO": "< 500ms (P95)",
        "TPOT_SLO": "< 80ms",
    },
    "代码生成 (Copilot)": {
        "priority": "TTFT 最重要",
        "reason": "用户在编辑器中等待补全，必须极快响应",
        "TTFT_SLO": "< 200ms (P95)",
        "TPOT_SLO": "< 50ms",
    },
    "批量文档处理": {
        "priority": "Throughput > Latency",
        "reason": "不需要实时返回，最大化吞吐降低单位成本",
        "Throughput_SLO": "> 5000 tokens/s",
    },
    "RAG 知识问答": {
        "priority": "TTFT + E2E Latency",
        "reason": "长 prompt (检索结果) + 短输出",
        "TTFT_SLO": "< 1s",
        "TPOT_SLO": "< 60ms",
    },
}
```

### Latency vs Throughput 的权衡

```
                     Latency vs Throughput 权衡曲线

  Latency (ms)
       │
  200  │  *
       │    *
  150  │      *
       │        *
  100  │          * * *
       │                * *
   80  │                    * * *
       │                          * * * * *
   60  │                                    *────── Throughput 饱和
       │                                           延迟急剧上升
   50  │
       └──────────────────────────────────────── Throughput (tok/s)
           500   1000  1500  2000  2500  3000

  策略:
    ● 在线服务: 在 SLO 约束内最大化 throughput
    ● 离线批处理: 最大化 throughput，放宽 latency
```

### SLO (Service Level Objectives) 定义

```python
# 生产环境典型 SLO 配置示例
class InferenceSLO:
    """LLM 推理服务 SLO 定义"""

    # 延迟类 SLO (通常使用 P95/P99 百分位)
    ttft_p95_ms: float = 500.0          # 首 token 延迟 P95 < 500ms
    ttft_p99_ms: float = 1000.0         # 首 token 延迟 P99 < 1s
    tpot_p95_ms: float = 80.0           # 每 token 延迟 P95 < 80ms
    e2e_latency_p95_s: float = 10.0     # 端到端延迟 P95 < 10s

    # 吞吐类 SLO
    min_throughput_tokens_per_s: float = 2000.0   # 最小吞吐量
    max_batch_queue_time_ms: float = 100.0         # 最大排队时间

    # 可用性 SLO
    availability_percent: float = 99.9              # 可用性 99.9%
    error_rate_percent: float = 0.1                  # 错误率 < 0.1%
```

> **工程经验**: 在设置 SLO 时，TTFT 和 TPOT 的 **P99** 值比平均值更重要。用户体验由最差情况决定，一次长尾延迟就可能导致用户流失。

---

<a id="s05"></a>

## 05 · Continuous Batching（连续批处理）

### Static Batching 的问题

传统的 Static Batching 方式会导致严重的 GPU 浪费：

```
Static Batching (传统方式):

时间 ──────────────────────────────────────────────────────►

请求A: ████████████████████████████████████████  (200 tokens)
请求B: ████████████████░░░░░░░░░░░░░░░░░░░░░░░░  (80 tokens, 补齐等待)
请求C: ████████████████████████░░░░░░░░░░░░░░░░  (120 tokens, 补齐等待)
请求D: ████████████████████████████░░░░░░░░░░░░  (140 tokens, 补齐等待)

       ░ = GPU 空闲等待 (浪费!)
       整个 batch 必须等最长的请求 A 完成后才能处理新请求

问题:
  1. 短请求完成后 GPU 空闲等待
  2. 新请求必须等整个 batch 结束
  3. GPU 利用率极低 (可能只有 30-50%)
```

### Continuous Batching 原理

Continuous Batching（也叫 Iteration-level Scheduling）的核心思想：**以 decode iteration 为调度粒度，而非以 request 为粒度**。

```
Continuous Batching (连续批处理):

时间 ──────────────────────────────────────────────────────►

请求A: ████████████████████████████████████████  (200 tokens)
请求B: ████████████████│→ 请求E 加入 ████████████████████
请求C: ████████████████████████│→ 请求F 加入 ████████████
请求D: ████████████████████████████│→ 请求G 加入 ██████████

       │→ = 请求完成，新请求立即补位
       每次 decode iteration 后检查：有完成的就踢出，有等待的就加入
       GPU 始终保持满载工作
```

> **Orca 论文 (OSDI 2022)**: 首次提出 iteration-level scheduling，将 batching 粒度从"请求级"细化到"迭代级"，开创性地解决了 LLM 推理中的 GPU 利用率问题。后续 vLLM、TGI 等框架均采用此思想。

### Continuous Batching 调度伪代码

```python
class ContinuousBatchingScheduler:
    """连续批处理调度器的简化实现"""

    def __init__(self, model, max_batch_size: int = 64):
        self.model = model
        self.max_batch_size = max_batch_size
        self.waiting_queue = []      # 等待队列
        self.running_batch = []      # 正在运行的请求
        self.kv_cache_pool = KVCachePool()  # KV Cache 内存池

    def add_request(self, request):
        """新请求加入等待队列"""
        self.waiting_queue.append(request)

    def schedule_step(self):
        """每个 decode iteration 执行一次调度"""

        # Step 1: 移除已完成的请求 (生成了 EOS 或达到 max_length)
        finished = []
        for req in self.running_batch:
            if req.is_finished():
                finished.append(req)
                self.kv_cache_pool.free(req.cache_blocks)  # 释放 KV Cache

        for req in finished:
            self.running_batch.remove(req)
            req.complete()  # 返回结果给客户端

        # Step 2: 从等待队列中取新请求填充空位
        available_slots = self.max_batch_size - len(self.running_batch)
        while available_slots > 0 and self.waiting_queue:
            new_req = self.waiting_queue.pop(0)

            # 检查是否有足够的 KV Cache 内存
            if self.kv_cache_pool.can_allocate(new_req.estimated_length):
                new_req.cache_blocks = self.kv_cache_pool.allocate(new_req)
                new_req.needs_prefill = True   # 标记需要 prefill
                self.running_batch.append(new_req)
                available_slots -= 1
            else:
                self.waiting_queue.insert(0, new_req)  # 放回队首
                break  # 内存不足，停止调度

        return self.running_batch

    def run_iteration(self):
        """执行一次 decode iteration"""

        batch = self.schedule_step()
        if not batch:
            return

        # 分离需要 prefill 和 decode 的请求
        prefill_requests = [r for r in batch if r.needs_prefill]
        decode_requests = [r for r in batch if not r.needs_prefill]

        # 执行 prefill (可能 chunked)
        for req in prefill_requests:
            output = self.model.prefill(req.input_tokens, req.cache_blocks)
            req.append_token(output.token)
            req.needs_prefill = False

        # 执行 decode (batch forward)
        if decode_requests:
            outputs = self.model.decode_batch(
                tokens=[r.last_token for r in decode_requests],
                cache_blocks=[r.cache_blocks for r in decode_requests]
            )
            for req, output in zip(decode_requests, outputs):
                req.append_token(output.token)

    def serve(self):
        """主服务循环"""
        while True:
            self.run_iteration()
```

### 性能提升数据

| 场景 | Static Batching | Continuous Batching | 提升 |
|------|----------------|--------------------| -----|
| 吞吐量 (tokens/s) | 1,200 | 3,800 | **3.2x** |
| GPU 利用率 | 35% | 85% | **2.4x** |
| 平均延迟 | 8.5s | 3.2s | **2.7x** |
| P99 延迟 | 25s | 6.5s | **3.8x** |

> **工程要点**: Continuous Batching 是现代 LLM 推理框架的标配功能。vLLM、SGLang、TGI 等框架都默认启用。如果你还在用朴素的逐请求推理，吞吐量可能差 3-5 倍。

---

<a id="s06"></a>

## 06 · KV Cache 基础

### 什么是 KV Cache

在 Transformer 的 Self-Attention 计算中，每个 token 需要与之前所有 token 的 Key 和 Value 向量做注意力计算。如果不缓存，每次生成新 token 都要重新计算所有历史 token 的 K、V，这是极大的计算浪费。

```
Self-Attention 计算:

  Attention(Q, K, V) = softmax(QK^T / sqrt(d_k)) × V

  没有 KV Cache (每步重复计算):
  Step 1: Q=[q1], K=[k1], V=[v1]           → 计算 1 次
  Step 2: Q=[q1,q2], K=[k1,k2], V=[v1,v2]  → 重复计算 k1,v1
  Step 3: Q=[q1,q2,q3], K=[k1,k2,k3], ...  → 重复计算 k1,v1,k2,v2
  ...
  Step n: 重复计算前 n-1 步所有的 K, V      → O(n^2) 总计算量!

  有 KV Cache (只计算新 token):
  Step 1: Q=[q1], K=[k1], V=[v1]            → 缓存 k1, v1
  Step 2: Q=[q2], K_cache+=[k2], V_cache+=[v2] → 只计算 k2, v2
  Step 3: Q=[q3], K_cache+=[k3], V_cache+=[v3] → 只计算 k3, v3
  ...
  Step n: 只计算新 token 的 K, V            → O(n) 总计算量

  节省的计算量: 从 O(n^2) 降至 O(n)，代价是需要存储 KV Cache
```

### KV Cache 内存计算公式

```
KV Cache 内存 = 2 × n_layers × d_model × seq_len × batch_size × precision_bytes

其中:
  2         = Key 和 Value 两部分
  n_layers  = Transformer 层数
  d_model   = 隐藏维度 (= n_heads × d_head)
  seq_len   = 序列长度 (input + generated tokens)
  batch_size = 并发请求数
  precision_bytes = 数据精度 (FP16=2, FP8=1, INT8=1)
```

### 主流模型 KV Cache 内存占用

```python
def calc_kv_cache_memory_gb(
    n_layers: int,
    d_model: int,
    seq_len: int,
    batch_size: int,
    precision_bytes: int = 2,  # FP16
    n_kv_heads: int = None,    # GQA 时的 KV head 数
    d_head: int = 128,
) -> float:
    """计算 KV Cache 内存占用 (GB)"""
    if n_kv_heads is not None:
        # GQA (Grouped-Query Attention): KV heads < Q heads
        kv_dim = n_kv_heads * d_head
    else:
        kv_dim = d_model

    memory_bytes = 2 * n_layers * kv_dim * seq_len * batch_size * precision_bytes
    return memory_bytes / (1024 ** 3)


# 各模型 KV Cache 计算示例 (FP16, batch_size=1)
models = {
    "Llama-3-8B": {
        "n_layers": 32, "d_model": 4096,
        "n_kv_heads": 8, "d_head": 128  # GQA: 8 KV heads
    },
    "Llama-3-70B": {
        "n_layers": 80, "d_model": 8192,
        "n_kv_heads": 8, "d_head": 128  # GQA: 8 KV heads
    },
    "Llama-3-405B": {
        "n_layers": 126, "d_model": 16384,
        "n_kv_heads": 8, "d_head": 128
    },
}
```

以 **Llama-3-70B** (GQA, 8 KV heads, d_head=128) 为例：

| 序列长度 | Batch=1 | Batch=8 | Batch=32 | Batch=128 |
|---------|---------|---------|----------|-----------|
| 2K | 0.31 GB | 2.5 GB | 10.0 GB | 40.0 GB |
| 4K | 0.63 GB | 5.0 GB | 20.0 GB | 80.0 GB |
| 8K | 1.25 GB | 10.0 GB | 40.0 GB | 160.0 GB |
| 32K | 5.0 GB | 40.0 GB | 160.0 GB | 640.0 GB |
| 128K | 20.0 GB | 160.0 GB | 640.0 GB | 2560.0 GB |

> **震撼数据**: Llama-3-70B 模型权重 (FP16) 约 140 GB。但当 batch=128, seq_len=128K 时，KV Cache 需要 **2560 GB**——是模型权重的 18 倍！KV Cache 才是推理服务的内存瓶颈。

### KV Cache 优化方向

```
KV Cache 优化技术概览:

┌───────────────────────────────────────────────────────┐
│                 KV Cache 优化                          │
├────────────┬──────────────┬───────────────┬───────────┤
│  减少大小   │  高效管理     │  共享复用      │  压缩量化  │
├────────────┼──────────────┼───────────────┼───────────┤
│ GQA/MQA    │ PagedAttention│ Prefix Caching │ KV 量化  │
│ (模型层面)  │ (vLLM)       │ (相同前缀共享)  │ (INT8/FP8)│
│            │              │               │           │
│ 滑动窗口   │ Token-level   │ RadixAttention│ KV 蒸馏   │
│ Attention  │ 调度          │ (SGLang)      │           │
└────────────┴──────────────┴───────────────┴───────────┘
```

> **GQA (Grouped-Query Attention)**: Llama-3 等新模型采用 GQA，将 KV heads 数量从 64 减少到 8，KV Cache 直接缩小 **8 倍**。这是模型架构层面的优化。

---

<a id="s07"></a>

## 07 · 模型并行基础 (Parallelism Primer)

当单张 GPU 无法容纳完整模型时，需要使用模型并行技术。

### 四种并行策略

#### Tensor Parallelism (TP) — 张量并行

将单个层的权重矩阵切分到多张 GPU 上，每张 GPU 计算一部分，然后通过 AllReduce 汇总。

```
Tensor Parallelism (TP=4):

Layer 的权重矩阵 W [d_model × d_model]
          ┌─────────────────────────┐
          │     W (完整权重)         │
          │  [8192 × 8192]          │
          └────────┬────────────────┘
                   │ 按列切分
     ┌─────────────┼─────────────┐
     ▼             ▼             ▼             ▼
  ┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐
  │GPU 0 │    │GPU 1 │    │GPU 2 │    │GPU 3 │
  │W[:,   │    │W[:,   │    │W[:,   │    │W[:,   │
  │ :2048]│    │2048:  │    │4096:  │    │6144:  │
  │       │    │ 4096] │    │ 6144] │    │ 8192] │
  └──┬────┘    └──┬────┘    └──┬────┘    └──┬────┘
     │             │             │             │
     └──────────── AllReduce ─────────────────┘
                   │
                   ▼
            汇总输出结果

特点:
  - 需要高速 GPU 互联 (NVLink, 900 GB/s)
  - 每层都需要通信，通信频率高
  - 适合单机多卡 (如 8× A100/H100)
  - TP 度一般 = 单机 GPU 数
```

#### Pipeline Parallelism (PP) — 流水线并行

将模型的不同层分配到不同 GPU 上，数据按流水线方式通过。

```
Pipeline Parallelism (PP=4):

         Layer 0-19    Layer 20-39   Layer 40-59   Layer 60-79
        ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
Input──►│  GPU 0   │─►│  GPU 1   │─►│  GPU 2   │─►│  GPU 3   │──►Output
        │ Stage 0  │  │ Stage 1  │  │ Stage 2  │  │ Stage 3  │
        └──────────┘  └──────────┘  └──────────┘  └──────────┘

特点:
  - 通信量小 (只在层间传递 activations)
  - 适合跨机并行 (只需要普通网络带宽)
  - 存在 pipeline bubble (流水线气泡)
  - PP 度一般 = 机器数
```

#### Data Parallelism (DP) — 数据并行

多个完整的模型副本处理不同的请求。

```
Data Parallelism (DP=2):

               ┌──────────────────────┐
  请求 1,3,5──►│  Model Replica 0     │──► 输出
               │  (GPU 0-3, TP=4)     │
               └──────────────────────┘

               ┌──────────────────────┐
  请求 2,4,6──►│  Model Replica 1     │──► 输出
               │  (GPU 4-7, TP=4)     │
               └──────────────────────┘

特点:
  - 最简单的扩展方式
  - 线性提升吞吐量
  - 需要负载均衡器分发请求
  - 每个副本独立，无通信开销
```

#### Expert Parallelism (EP) — 专家并行

MoE (Mixture of Experts) 模型专属，将不同的 Expert 分配到不同 GPU。

```
Expert Parallelism (EP=4, MoE with 8 experts):

Token ──► Router ──► 选择 Top-2 Experts

  GPU 0: Expert 0, 1    ←── 接收被路由到 Expert 0/1 的 tokens
  GPU 1: Expert 2, 3    ←── 接收被路由到 Expert 2/3 的 tokens
  GPU 2: Expert 4, 5    ←── 接收被路由到 Expert 4/5 的 tokens
  GPU 3: Expert 6, 7    ←── 接收被路由到 Expert 6/7 的 tokens

需要 All-to-All 通信: 每个 GPU 把 token 发送到对应的 Expert 所在 GPU
```

### 并行策略选择指南

| 并行策略 | 解决的问题 | 通信需求 | 适用范围 | 典型配置 |
|---------|-----------|---------|---------|---------|
| TP | 单层太大，单 GPU 放不下 | 高 (NVLink) | 单机内 | TP=8 (单机 8 卡) |
| PP | 层数太多，单机放不下 | 中 (跨机网络) | 跨机 | PP=2-8 |
| DP | 吞吐不够，需要多副本 | 无 (副本独立) | 任意 | DP=2-N |
| EP | MoE 专家数太多 | 高 (All-to-All) | MoE 模型 | EP=4-8 |

### 常见部署配置示例

```python
# 典型的并行配置方案

deployment_configs = {
    "Llama-3-8B": {
        "model_size_fp16": "16 GB",
        "min_gpus": 1,
        "recommended": "1× A100-80GB (TP=1)",
        "high_throughput": "2× A100-80GB (TP=2) 或 DP=2",
    },
    "Llama-3-70B": {
        "model_size_fp16": "140 GB",
        "min_gpus": 2,  # 2× A100-80GB
        "recommended": "4× A100-80GB (TP=4)",
        "high_throughput": "8× A100-80GB (TP=8) 或 2 节点 TP=4,PP=2",
    },
    "Llama-3-405B": {
        "model_size_fp16": "810 GB",
        "min_gpus": 16,  # 16× A100-80GB
        "recommended": "2 节点, TP=8, PP=2",
        "high_throughput": "4 节点, TP=8, PP=2, DP=2",
    },
    "DeepSeek-V3 (MoE-671B)": {
        "model_size_fp16": "~1.3 TB (稀疏)",
        "active_params": "37B per token",
        "recommended": "8× H100 (TP=8, EP=8)",
    },
}
```

> **实战经验**: 推理场景下，优先使用 TP 把模型放到单机内（利用 NVLink 高带宽），然后通过 DP 横向扩展吞吐量。PP 通常只在模型太大单机放不下时才使用，因为 pipeline bubble 会增加延迟。

---

<a id="s08"></a>

## 08 · LLM 服务架构模式

### 架构演进路线

```
LLM 服务架构演进:

  Level 1              Level 2                 Level 3
  开发测试             中等规模                 大规模生产

  ┌──────┐          ┌──────────────┐        ┌─────────────────────┐
  │单实例 │   ──►    │ 多副本 + LB  │  ──►   │ Prefill-Decode 分离 │
  │      │          │              │        │ + 智能调度           │
  └──────┘          └──────────────┘        └─────────────────────┘

  1 GPU               4-16 GPUs               32+ GPUs
  QPS < 5             QPS < 50                QPS > 100
```

### Level 1: 单实例服务

```
┌─────────────────────────────────────────┐
│              单实例架构                    │
│                                         │
│  Client ──► API Server ──► LLM Engine   │
│                            (1-8 GPUs)   │
│                                         │
│  适用: 开发、测试、POC                    │
│  工具: vLLM, Ollama, llama.cpp          │
└─────────────────────────────────────────┘
```

### Level 2: 多副本 + 负载均衡

```
┌──────────────────────────────────────────────────────┐
│                 多副本 + 负载均衡架构                    │
│                                                      │
│                   ┌──────────┐                        │
│  Clients ────────►│   Load   │                        │
│                   │ Balancer │                        │
│                   │ (Nginx/  │                        │
│                   │  K8s Svc)│                        │
│                   └────┬─────┘                        │
│              ┌─────────┼─────────┐                    │
│              ▼         ▼         ▼                    │
│         ┌────────┐ ┌────────┐ ┌────────┐             │
│         │Replica │ │Replica │ │Replica │             │
│         │   0    │ │   1    │ │   2    │             │
│         │(TP=4)  │ │(TP=4)  │ │(TP=4)  │             │
│         │4× GPU  │ │4× GPU  │ │4× GPU  │             │
│         └────────┘ └────────┘ └────────┘             │
│                                                      │
│  负载均衡策略:                                         │
│    - 轮询 (Round Robin) — 简单但不感知负载              │
│    - 最少连接 (Least Connections) — 更均匀              │
│    - 队列感知 (Queue-Aware) — 根据每个副本排队长度分发   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Level 3: Prefill-Decode 分离架构 (PD Disaggregation)

这是 2024 年最热门的推理架构优化方向。核心思想：**既然 Prefill 是 compute-bound，Decode 是 memory-bound，为什么要让它们在同一组 GPU 上竞争资源？**

```
┌──────────────────────────────────────────────────────────────────┐
│              Prefill-Decode 分离架构 (PD Disaggregation)          │
│                                                                  │
│                         ┌──────────┐                             │
│  Clients ──────────────►│  Router  │                             │
│                         │ / 调度器  │                             │
│                         └────┬─────┘                             │
│                    ┌─────────┴──────────┐                        │
│                    ▼                    ▼                         │
│           ┌────────────────┐   ┌────────────────┐                │
│           │  Prefill Pool  │   │  Decode Pool   │                │
│           │                │   │                │                │
│           │ ┌────┐ ┌────┐  │   │ ┌────┐ ┌────┐  │                │
│           │ │ P0 │ │ P1 │  │   │ │ D0 │ │ D1 │  │                │
│           │ │GPU │ │GPU │  │   │ │GPU │ │GPU │  │                │
│           │ │H100│ │H100│  │   │ │A100│ │A100│  │                │
│           │ └────┘ └────┘  │   │ └────┘ └────┘  │                │
│           │                │   │ ┌────┐ ┌────┐  │                │
│           │  compute-bound │   │ │ D2 │ │ D3 │  │                │
│           │  高算力 GPU     │   │ │GPU │ │GPU │  │                │
│           │                │   │ └────┘ └────┘  │                │
│           └───────┬────────┘   │                │                │
│                   │            │  memory-bound   │                │
│                   │            │  大内存 GPU      │                │
│                   │            └───────┬─────────┘                │
│                   │    KV Cache        │                         │
│                   └───── Transfer ─────┘                         │
│                   (通过高速网络传输 KV Cache)                      │
│                                                                  │
│  工作流程:                                                        │
│  1. 请求到达 Router                                               │
│  2. Router 将请求发送到 Prefill 节点                               │
│  3. Prefill 节点处理 prompt，生成 KV Cache                        │
│  4. KV Cache 通过网络传输到 Decode 节点                            │
│  5. Decode 节点基于 KV Cache 自回归生成                            │
│  6. 生成的 token 流式返回给 Client                                │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

#### PD 分离的核心优势

```python
# PD 分离 vs 统一部署的对比分析

comparison = {
    "统一部署 (Colocated)": {
        "问题1": "Prefill 抢占 GPU 算力 → Decode 的 TPOT 飙升",
        "问题2": "Decode 占用 KV Cache 内存 → Prefill 无法进入新请求",
        "问题3": "无法根据 P/D 比例独立扩缩容",
        "典型表现": "高负载下 TTFT 和 TPOT 互相干扰",
    },
    "PD 分离 (Disaggregated)": {
        "优势1": "Prefill 节点: 追求高 FLOPS 利用率, 优化 TTFT",
        "优势2": "Decode 节点: 追求高内存带宽利用, 优化 TPOT",
        "优势3": "P/D 节点可独立扩缩容，资源利用更精细",
        "优势4": "可以使用不同规格 GPU (P 用高算力, D 用大内存)",
        "挑战": "KV Cache 传输引入额外网络开销",
    },
}
```

> **DistServe (OSDI 2024)**: 在 TTFT SLO = 200ms, TPOT SLO = 50ms 约束下，PD 分离相比统一部署可实现 **7.4x** 的吞吐量提升。核心原因：消除了 Prefill 和 Decode 之间的资源干扰。

#### KV Cache 传输挑战

```
KV Cache 传输带宽需求估算:

Llama-3-70B, prompt=2048 tokens, GQA (8 KV heads):
  KV Cache 大小 ≈ 2 × 80 × (8 × 128) × 2048 × 2 bytes
               = 2 × 80 × 1024 × 2048 × 2
               ≈ 0.63 GB

要求 TTFT < 500ms, 传输时间预算 < 100ms:
  所需带宽 > 0.63 GB / 0.1s = 6.3 GB/s ≈ 50 Gbps

解决方案:
  - InfiniBand (200-400 Gbps): 充裕
  - RoCE (100 Gbps): 可行
  - 普通以太网 (25 Gbps): 瓶颈! 需要压缩
```

---

<a id="s09"></a>

## 09 · 主流推理框架速览

### 框架全景对比

| 框架 | 核心特性 | 易用性 | 性能 | 硬件支持 | 适用场景 |
|------|---------|-------|------|---------|---------|
| **vLLM** | PagedAttention, Continuous Batching | ★★★★★ | ★★★★ | NVIDIA, AMD, TPU | 通用生产部署 |
| **SGLang** | RadixAttention, 前缀缓存 | ★★★★ | ★★★★★ | NVIDIA, AMD | 多轮对话、Agent |
| **TensorRT-LLM** | 编译优化, FP8 量化 | ★★★ | ★★★★★ | 仅 NVIDIA | 极致性能 |
| **Triton Server** | 多模型服务, 模型编排 | ★★★ | ★★★★ | NVIDIA | 多模型管理 |
| **Ollama** | 一键部署, 模型管理 | ★★★★★ | ★★★ | CPU, NVIDIA, Apple | 本地开发 |
| **llama.cpp** | CPU/Metal 推理, GGUF 量化 | ★★★★ | ★★★ | CPU, Apple Metal | 端侧/笔记本 |
| **NVIDIA Dynamo** | 分布式推理编排, PD 分离 | ★★★ | ★★★★★ | NVIDIA | 大规模集群 |

### vLLM 核心特性

```
vLLM 架构概览:

┌─────────────────────────────────────────────────┐
│                    vLLM                          │
│                                                  │
│  ┌─────────────────────────────────────────────┐ │
│  │          OpenAI-Compatible API Server        │ │
│  └──────────────────┬──────────────────────────┘ │
│                     │                            │
│  ┌──────────────────▼──────────────────────────┐ │
│  │              LLM Engine                      │ │
│  │  ┌────────────┐  ┌─────────────────────┐    │ │
│  │  │ Scheduler  │  │  PagedAttention      │    │ │
│  │  │ (Continuous│  │  (虚拟内存管理       │    │ │
│  │  │  Batching) │  │   KV Cache)          │    │ │
│  │  └────────────┘  └─────────────────────┘    │ │
│  │  ┌────────────┐  ┌─────────────────────┐    │ │
│  │  │ Tokenizer  │  │  Model Executor     │    │ │
│  │  │            │  │  (TP/PP 并行执行)    │    │ │
│  │  └────────────┘  └─────────────────────┘    │ │
│  └─────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘

核心创新 — PagedAttention:
  借鉴 OS 虚拟内存分页机制管理 KV Cache
  - KV Cache 按固定大小的 block 分配 (类似内存页)
  - 消除内存碎片，KV Cache 利用率从 ~50% 提升到 ~95%
  - 支持 Copy-on-Write 实现 beam search 等共享
```

### SGLang 核心特性

```
SGLang 核心优势:

1. RadixAttention — 基于 Radix Tree 的前缀缓存
   ┌─────────────────────────────────────────────┐
   │          Radix Tree (前缀树)                  │
   │                                              │
   │              [System Prompt]                  │
   │              /            \                   │
   │     [User: 问题1]      [User: 问题2]          │
   │        /      \            |                  │
   │  [Assistant]  [Tool]   [Assistant]            │
   │                                              │
   │  相同前缀的 KV Cache 只存一份，自动复用         │
   │  多轮对话场景下 Prefill 时间减少 50-80%        │
   └─────────────────────────────────────────────┘

2. 适用场景:
   - 多轮对话 (相同 system prompt 复用)
   - Agent / Tool-use (多次调用共享上下文)
   - Few-shot prompting (相同示例前缀)
```

### NVIDIA Dynamo 核心特性

```
NVIDIA Dynamo — 分布式推理编排框架:

┌──────────────────────────────────────────────────────┐
│                  NVIDIA Dynamo                        │
│                                                      │
│  ┌────────────┐   ┌────────────┐   ┌──────────────┐ │
│  │  Planner   │   │ Processor  │   │  Worker      │ │
│  │ (全局调度)  │──►│ (请求路由)  │──►│ (GPU 执行)   │ │
│  └────────────┘   └────────────┘   └──────────────┘ │
│                                                      │
│  核心能力:                                            │
│  - PD Disaggregation 原生支持                         │
│  - 多实例 KV Cache 路由                               │
│  - 自动扩缩容                                         │
│  - 与 vLLM/SGLang/TRT-LLM 后端集成                   │
└──────────────────────────────────────────────────────┘
```

---

<a id="s10"></a>

## 10 · 完整代码示例

### 使用 vLLM 部署 LLM 服务

```python
# ============================================================
# 方式 1: Python API 直接调用
# ============================================================
from vllm import LLM, SamplingParams

# 初始化模型 (自动检测 GPU 数量, 使用 TP)
llm = LLM(
    model="meta-llama/Llama-3.1-8B-Instruct",
    tensor_parallel_size=1,        # 单 GPU
    gpu_memory_utilization=0.90,   # GPU 内存使用率
    max_model_len=8192,            # 最大序列长度
    dtype="auto",                  # 自动选择精度
)

# 定义采样参数
sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.9,
    max_tokens=512,
    repetition_penalty=1.1,
)

# 批量推理
prompts = [
    "解释什么是 KV Cache，用简单的语言",
    "Continuous Batching 的核心原理是什么？",
    "为什么 LLM 推理的 Decode 阶段是 memory-bound？",
]

outputs = llm.generate(prompts, sampling_params)

for output in outputs:
    prompt = output.prompt
    generated = output.outputs[0].text
    print(f"Prompt: {prompt[:50]}...")
    print(f"Output: {generated[:200]}...")
    print(f"Tokens generated: {len(output.outputs[0].token_ids)}")
    print("---")
```

```bash
# ============================================================
# 方式 2: 启动 OpenAI-Compatible API Server
# ============================================================

# 基础启动
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3.1-8B-Instruct \
    --host 0.0.0.0 \
    --port 8000 \
    --tensor-parallel-size 1 \
    --gpu-memory-utilization 0.90 \
    --max-model-len 8192 \
    --dtype auto

# 生产环境推荐配置 (70B 模型, 4× A100)
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3.1-70B-Instruct \
    --host 0.0.0.0 \
    --port 8000 \
    --tensor-parallel-size 4 \
    --gpu-memory-utilization 0.92 \
    --max-model-len 16384 \
    --max-num-seqs 128 \
    --enable-chunked-prefill \
    --disable-log-requests \
    --dtype bfloat16
```

```python
# ============================================================
# 方式 3: 客户端调用 (兼容 OpenAI SDK)
# ============================================================
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed",  # vLLM 不需要 API key
)

# 非流式调用
response = client.chat.completions.create(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[
        {"role": "system", "content": "你是一个 AI 基础设施专家。"},
        {"role": "user", "content": "解释 Prefill 和 Decode 的区别"},
    ],
    temperature=0.7,
    max_tokens=512,
)
print(response.choices[0].message.content)

# 流式调用 (Streaming)
stream = client.chat.completions.create(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[
        {"role": "user", "content": "什么是 PagedAttention？"},
    ],
    stream=True,
    max_tokens=256,
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
print()
```

### 基本 Benchmark 脚本

```python
#!/usr/bin/env python3
"""
LLM 推理基准测试脚本
测量 TTFT, TPOT, Throughput 等核心指标
"""

import time
import asyncio
import aiohttp
import json
import statistics
from dataclasses import dataclass, field
from typing import List


@dataclass
class RequestMetrics:
    """单个请求的性能指标"""
    ttft: float = 0.0           # Time To First Token (ms)
    total_time: float = 0.0     # 总耗时 (ms)
    output_tokens: int = 0      # 输出 token 数
    tpot: float = 0.0           # Time Per Output Token (ms)
    itl_list: List[float] = field(default_factory=list)  # 各 token 间延迟


async def benchmark_single_request(
    session: aiohttp.ClientSession,
    url: str,
    prompt: str,
    max_tokens: int = 128,
) -> RequestMetrics:
    """发送单个流式请求并测量指标"""

    metrics = RequestMetrics()
    payload = {
        "model": "meta-llama/Llama-3.1-8B-Instruct",
        "messages": [{"role": "user", "content": prompt}],
        "max_tokens": max_tokens,
        "temperature": 0.0,  # 确定性输出便于对比
        "stream": True,
    }

    start_time = time.perf_counter()
    first_token_time = None
    last_token_time = start_time
    token_count = 0

    async with session.post(
        f"{url}/v1/chat/completions",
        json=payload,
        headers={"Content-Type": "application/json"},
    ) as resp:
        async for line in resp.content:
            line = line.decode("utf-8").strip()
            if not line.startswith("data: ") or line == "data: [DONE]":
                continue

            data = json.loads(line[6:])
            delta = data["choices"][0]["delta"]

            if "content" in delta and delta["content"]:
                current_time = time.perf_counter()
                token_count += 1

                if first_token_time is None:
                    first_token_time = current_time
                    metrics.ttft = (first_token_time - start_time) * 1000
                else:
                    itl = (current_time - last_token_time) * 1000
                    metrics.itl_list.append(itl)

                last_token_time = current_time

    end_time = time.perf_counter()
    metrics.total_time = (end_time - start_time) * 1000
    metrics.output_tokens = token_count
    if token_count > 1:
        metrics.tpot = (end_time - first_token_time) * 1000 / (token_count - 1)

    return metrics


async def run_benchmark(
    url: str = "http://localhost:8000",
    num_requests: int = 20,
    concurrency: int = 4,
    prompt: str = "写一段关于人工智能的介绍，大约200字。",
    max_tokens: int = 256,
):
    """运行完整基准测试"""

    print(f"=" * 60)
    print(f"LLM Inference Benchmark")
    print(f"URL: {url}")
    print(f"Requests: {num_requests}, Concurrency: {concurrency}")
    print(f"=" * 60)

    semaphore = asyncio.Semaphore(concurrency)
    all_metrics: List[RequestMetrics] = []

    async def bounded_request(session, i):
        async with semaphore:
            print(f"  Sending request {i+1}/{num_requests}...")
            m = await benchmark_single_request(session, url, prompt, max_tokens)
            all_metrics.append(m)
            return m

    connector = aiohttp.TCPConnector(limit=concurrency)
    async with aiohttp.ClientSession(connector=connector) as session:
        bench_start = time.perf_counter()
        tasks = [bounded_request(session, i) for i in range(num_requests)]
        await asyncio.gather(*tasks)
        bench_end = time.perf_counter()

    # 汇总统计
    total_time_s = bench_end - bench_start
    ttft_list = [m.ttft for m in all_metrics]
    tpot_list = [m.tpot for m in all_metrics if m.tpot > 0]
    total_tokens = sum(m.output_tokens for m in all_metrics)
    all_itl = [itl for m in all_metrics for itl in m.itl_list]

    print(f"\n{'=' * 60}")
    print(f"Results Summary")
    print(f"{'=' * 60}")
    print(f"Total time:           {total_time_s:.2f}s")
    print(f"Successful requests:  {len(all_metrics)}")
    print(f"Total output tokens:  {total_tokens}")
    print(f"")
    print(f"--- TTFT (ms) ---")
    print(f"  Mean:   {statistics.mean(ttft_list):.1f}")
    print(f"  Median: {statistics.median(ttft_list):.1f}")
    print(f"  P95:    {sorted(ttft_list)[int(len(ttft_list)*0.95)]:.1f}")
    print(f"  P99:    {sorted(ttft_list)[int(len(ttft_list)*0.99)]:.1f}")
    print(f"")
    print(f"--- TPOT (ms) ---")
    if tpot_list:
        print(f"  Mean:   {statistics.mean(tpot_list):.1f}")
        print(f"  Median: {statistics.median(tpot_list):.1f}")
    print(f"")
    print(f"--- ITL (ms) ---")
    if all_itl:
        print(f"  Mean:   {statistics.mean(all_itl):.1f}")
        print(f"  P95:    {sorted(all_itl)[int(len(all_itl)*0.95)]:.1f}")
    print(f"")
    print(f"--- Throughput ---")
    print(f"  Total:  {total_tokens / total_time_s:.1f} tokens/s")
    print(f"  QPS:    {len(all_metrics) / total_time_s:.2f} requests/s")
    print(f"{'=' * 60}")


if __name__ == "__main__":
    asyncio.run(run_benchmark())
```

### Docker 部署示例

```yaml
# docker-compose.yml — vLLM 服务部署
version: "3.8"

services:
  vllm-server:
    image: vllm/vllm-openai:latest
    runtime: nvidia
    ports:
      - "8000:8000"
    volumes:
      - ~/.cache/huggingface:/root/.cache/huggingface  # 模型缓存
    environment:
      - HUGGING_FACE_HUB_TOKEN=${HF_TOKEN}
      - CUDA_VISIBLE_DEVICES=0,1,2,3
    command: >
      --model meta-llama/Llama-3.1-70B-Instruct
      --host 0.0.0.0
      --port 8000
      --tensor-parallel-size 4
      --gpu-memory-utilization 0.92
      --max-model-len 16384
      --max-num-seqs 128
      --enable-chunked-prefill
      --dtype bfloat16
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 4
              capabilities: [gpu]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 300s  # 模型加载需要较长时间

  # 可选: Prometheus 监控
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  # 可选: Grafana 仪表板
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
```

```yaml
# prometheus.yml — 监控 vLLM 指标
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "vllm"
    static_configs:
      - targets: ["vllm-server:8000"]
    metrics_path: /metrics
```

```bash
# 启动服务
docker compose up -d

# 查看日志
docker compose logs -f vllm-server

# 测试服务
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "meta-llama/Llama-3.1-70B-Instruct",
    "messages": [{"role": "user", "content": "你好"}],
    "max_tokens": 100
  }'

# 查看指标
curl http://localhost:8000/metrics | grep vllm
```

---

<a id="s11"></a>

## 11 · 知识图谱

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    22.01: LLM 推理基础与服务架构 知识图谱                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                        ┌───────────────┐                                │
│                        │   LLM 推理     │                                │
│                        │  (Inference)   │                                │
│                        └───────┬───────┘                                │
│                    ┌───────────┼───────────┐                            │
│                    ▼           ▼           ▼                            │
│             ┌──────────┐ ┌──────────┐ ┌──────────┐                     │
│             │ 两阶段    │ │ 性能指标  │ │ 服务架构  │                     │
│             │ 机制      │ │          │ │          │                     │
│             └────┬─────┘ └────┬─────┘ └────┬─────┘                     │
│            ┌─────┴─────┐     │        ┌────┴──────┐                    │
│            ▼           ▼     ▼        ▼           ▼                    │
│       ┌────────┐  ┌────────┐    ┌────────┐  ┌──────────┐              │
│       │Prefill │  │Decode  │    │ 单实例  │  │ PD 分离   │              │
│       │Compute │  │Memory  │    │ 多副本  │  │架构       │              │
│       │-bound  │  │-bound  │    └────────┘  └──────────┘              │
│       └────┬───┘  └────┬───┘                                          │
│            │           │                                               │
│            ▼           ▼         ┌───────────┐                         │
│       ┌────────────────────┐    │ 性能指标   │                         │
│       │    KV Cache        │    ├───────────┤                         │
│       │  (核心瓶颈)        │    │ TTFT      │                         │
│       ├────────────────────┤    │ TPOT      │                         │
│       │ 内存公式           │    │ ITL       │                         │
│       │ PagedAttention     │    │ Throughput│                         │
│       │ Prefix Caching     │    │ SLO       │                         │
│       └────────────────────┘    └───────────┘                         │
│                                                                        │
│  ┌──────────────────────────────────────────────────────────┐          │
│  │                    核心优化技术                            │          │
│  ├──────────────┬──────────────┬──────────────┬─────────────┤          │
│  │ Continuous   │ KV Cache     │ 模型并行      │ 推理框架     │          │
│  │ Batching     │ 管理         │              │             │          │
│  ├──────────────┼──────────────┼──────────────┼─────────────┤          │
│  │ Orca (2022)  │ PagedAttn    │ TP (张量)     │ vLLM        │          │
│  │ iteration级  │ Prefix Cache │ PP (流水线)   │ SGLang      │          │
│  │ 调度         │ GQA/MQA      │ DP (数据)     │ TRT-LLM     │          │
│  │              │ KV 量化      │ EP (专家)     │ Dynamo      │          │
│  └──────────────┴──────────────┴──────────────┴─────────────┘          │
│                                                                        │
│  关键论文: Orca (OSDI'22) → vLLM/PagedAttention (SOSP'23)              │
│           → DistServe (OSDI'24) → SGLang (2024)                       │
│                                                                        │
│                                                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

---

> **22.01 总结**: LLM 推理的核心在于理解 Prefill (compute-bound) 和 Decode (memory-bound) 两阶段的本质差异。所有推理优化技术——Continuous Batching、KV Cache 管理、模型并行、PD 分离架构——都是围绕这一差异展开的。掌握 TTFT/TPOT/Throughput 等指标及其权衡，是做好 LLM 推理系统工程的基础。

---

[← 上一篇 · 推理服务监控与 SLA](../../AI推理/Day14-推理可观测性与SLA.md) · [本单元目录](../../CATALOG.md#unit-22) · [下一篇 · vLLM、SGLang 与 TensorRT-LLM 选型 →](Day02-推理引擎对比-vLLM-SGLang-TensorRT-LLM.md)
