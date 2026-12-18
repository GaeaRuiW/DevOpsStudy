# KV Cache 复用与推理加速

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [22 AI 基础设施与平台设计](../../CATALOG.md#unit-22) · 第 04 课

> **学习目标**　共享长前缀的请求怎样减少重复计算？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · Attention 机制回顾](#s01)
- [02 · FlashAttention: IO 感知的精确注意力](#s02)
- [03 · 注意力架构优化: MHA → MQA → GQA → MLA](#s03)
- [04 · DeepSeek 架构深度解析](#s04)
- [05 · KV Cache 优化技术](#s05)
- [06 · Speculative Decoding (投机解码)](#s06)
- [07 · Prefill-Decode 分离 (PD Disaggregation)](#s07)
- [08 · 长上下文优化](#s08)
- [09 · 综合实战: 优化配置参考](#s09)
- [10 · 知识图谱](#s10)

</details>

<a id="s01"></a>

## 01 · Attention 机制回顾

### Self-Attention 核心公式

标准 Scaled Dot-Product Attention 的数学表达：

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right) V
$$

其中：
- **Q** (Query): 查询矩阵，形状 `[seq_len, d_k]`
- **K** (Key): 键矩阵，形状 `[seq_len, d_k]`
- **V** (Value): 值矩阵，形状 `[seq_len, d_v]`
- **d_k**: Key 的维度，缩放因子 `√d_k` 防止点积过大导致 softmax 饱和

```python
import torch
import torch.nn.functional as F

def scaled_dot_product_attention(Q, K, V, mask=None):
    """标准 Scaled Dot-Product Attention 实现"""
    d_k = Q.size(-1)
    # Step 1: 计算注意力分数 QK^T / sqrt(d_k)
    scores = torch.matmul(Q, K.transpose(-2, -1)) / (d_k ** 0.5)
    # Step 2: 应用 mask (causal mask for decoder)
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float('-inf'))
    # Step 3: softmax 归一化
    attn_weights = F.softmax(scores, dim=-1)
    # Step 4: 加权求和
    output = torch.matmul(attn_weights, V)
    return output, attn_weights
```

### 计算复杂度分析

| 操作 | 计算复杂度 | 内存复杂度 | 说明 |
|------|-----------|-----------|------|
| QK^T | O(n²·d) | O(n²) | n = 序列长度, d = 维度 |
| softmax | O(n²) | O(n²) | 需要存储完整 attention 矩阵 |
| attn × V | O(n²·d) | O(n·d) | 输出矩阵 |
| **总计** | **O(n²·d)** | **O(n²)** | 序列长度的二次方增长 |

> **关键瓶颈**: 当序列长度 n = 128K 时，attention 矩阵大小为 128K × 128K ≈ 16G 个元素，
> 以 FP16 存储需要 ~32GB 显存。这就是为什么长上下文推理极其昂贵。

### 为什么 Attention 是推理瓶颈

```
┌─────────────────────────────────────────────────────┐
│           LLM 推理的两个阶段                          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Prefill (预填充):                                   │
│  ┌─────────────────────────────────────────────┐    │
│  │ 输入: "请解释量子计算的基本原理"                   │    │
│  │ 一次性处理所有 input tokens                     │    │
│  │ 特点: Compute-bound (大量矩阵乘法)              │    │
│  │ 瓶颈: GPU 算力                                 │    │
│  └─────────────────────────────────────────────┘    │
│                                                     │
│  Decode (解码):                                      │
│  ┌─────────────────────────────────────────────┐    │
│  │ 每步生成 1 个 token                              │    │
│  │ 需要访问所有历史 token 的 KV Cache                │    │
│  │ 特点: Memory-bound (大量内存读取)                │    │
│  │ 瓶颈: 显存带宽                                  │    │
│  └─────────────────────────────────────────────┘    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**KV Cache 的作用**: 在 Decode 阶段，每生成一个新 token 时，需要与所有历史 token 计算 attention。
为避免重复计算，将之前所有 token 的 K、V 向量缓存起来，这就是 **KV Cache**。

```python
# KV Cache 大小估算
def kv_cache_size_bytes(
    batch_size,
    seq_len,
    n_layers,
    n_kv_heads,
    d_head,
    dtype_bytes=2  # FP16 = 2 bytes
):
    """计算 KV Cache 占用的显存"""
    # 每层: K + V 各一个, 每个形状 [batch, n_kv_heads, seq_len, d_head]
    per_layer = 2 * batch_size * n_kv_heads * seq_len * d_head * dtype_bytes
    total = n_layers * per_layer
    return total

# Llama-3.1-70B 示例 (GQA: 8 kv_heads)
size = kv_cache_size_bytes(
    batch_size=1, seq_len=128_000,
    n_layers=80, n_kv_heads=8, d_head=128
)
print(f"KV Cache 大小: {size / 1e9:.1f} GB")
# 输出: KV Cache 大小: ~32.8 GB  (仅 KV Cache 就占巨大显存!)
```

---

<a id="s02"></a>

## 02 · FlashAttention: IO 感知的精确注意力

### GPU 内存层次结构

> 理解 FlashAttention 之前，必须先理解 GPU 的内存层级：

```
┌──────────────────────────────────────────────────────────┐
│                   GPU 内存层次结构                         │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────┐                                        │
│  │    寄存器     │  ← 最快, 每个线程私有                     │
│  │  (Registers) │    容量: ~256KB per SM                  │
│  └──────┬───────┘                                        │
│         │  ~TB/s                                         │
│  ┌──────▼───────┐                                        │
│  │    SRAM      │  ← 片上缓存, 非常快                      │
│  │ (Shared Mem) │    A100: 192KB per SM, 带宽 ~19 TB/s    │
│  └──────┬───────┘                                        │
│         │  ~2 TB/s (A100)                                │
│  ┌──────▼───────┐                                        │
│  │     HBM      │  ← 主显存, 容量大但相对慢                  │
│  │ (Global Mem) │    A100: 80GB, 带宽 2.0 TB/s            │
│  └──────┬───────┘                                        │
│         │  ~32 GB/s (PCIe) / ~600 GB/s (NVLink)          │
│  ┌──────▼───────┐                                        │
│  │   CPU DRAM   │  ← 主机内存, 最慢                        │
│  │              │    容量: 数百 GB ~ TB                    │
│  └──────────────┘                                        │
│                                                          │
│  关键: SRAM 比 HBM 快约 10x, 但容量小约 1000x             │
└──────────────────────────────────────────────────────────┘
```

### FlashAttention v1 (Dao et al., 2022)

**核心思想**: 标准 Attention 的瓶颈不是计算量，而是 **HBM ↔ SRAM 之间的数据搬运 (IO)**。

标准实现的问题：

```
标准 Attention 的 HBM 读写:

  HBM                          SRAM
  ┌─────────┐    读取 Q,K       ┌──────┐
  │  Q,K,V  │ ──────────────→  │ 计算  │
  │         │    写回 S=QK^T    │ QK^T │
  │  S矩阵  │ ←────────────── │      │  ← 需要 O(n²) 空间!
  │  (n×n)  │    读取 S        │      │
  │         │ ──────────────→  │ soft- │
  │  P矩阵  │ ←────────────── │ max  │  ← 又写回 O(n²)!
  │  (n×n)  │    读取 P,V      │      │
  │         │ ──────────────→  │ P×V  │
  │  O输出  │ ←────────────── │      │
  └─────────┘                  └──────┘

  总 HBM 读写: O(n²) — 巨大的内存带宽开销!
```

**FlashAttention 的解决方案 — Tiling + Online Softmax**:

```
FlashAttention: 分块计算, 避免写回中间矩阵

  HBM                          SRAM
  ┌─────────┐    读取 Q块,K块   ┌──────────────────┐
  │  Q,K,V  │ ──────────────→  │ 在 SRAM 中完成:   │
  │         │                  │ 1. S_block = Q·K^T│
  │  (无需  │                  │ 2. Online Softmax │
  │  存储   │                  │ 3. P_block × V块  │
  │  S/P    │                  │ 4. 累加到输出 O   │
  │  矩阵!) │    只写回最终 O   │                    │
  │  O输出  │ ←────────────── │ 全部在片上完成!    │
  └─────────┘                  └──────────────────┘

  总 HBM 读写: O(n²d²/M) — M 是 SRAM 大小, 大幅减少!
```

**Online Softmax 算法** — FlashAttention 的数学核心：

```python
def online_softmax_attention_block(Q_block, K_block, V_block,
                                     O_prev, l_prev, m_prev):
    """
    Online Softmax: 分块计算 softmax, 无需完整 attention 矩阵

    关键: 维护 running max (m) 和 running sum (l)
    每处理一个新块, 用新的 max 修正之前的结果
    """
    # 计算当前块的注意力分数
    S_block = Q_block @ K_block.T  # [block_q, block_k]

    # 当前块的最大值
    m_new = torch.max(m_prev, S_block.max(dim=-1).values)

    # 修正因子: 用新的 max 修正旧的累加结果
    correction = torch.exp(m_prev - m_new)

    # 当前块的 exp(scores - new_max)
    P_block = torch.exp(S_block - m_new.unsqueeze(-1))

    # 更新 running sum
    l_new = correction * l_prev + P_block.sum(dim=-1)

    # 更新输出: 修正旧输出 + 新贡献
    O_new = correction.unsqueeze(-1) * O_prev + P_block @ V_block

    return O_new, l_new, m_new

# 最终: O = O_new / l_new (归一化)
```

> **核心优势**: FlashAttention 是 **exact attention** — 数学结果与标准实现完全一致，
> 只是通过改变计算顺序 (tiling) 减少了内存访问，是纯粹的 IO 优化。

### FlashAttention v2 (2023)

FlashAttention v2 在 v1 基础上的关键改进：

| 改进点 | v1 | v2 | 效果 |
|--------|-----|-----|------|
| 非 matmul FLOPS 减少 | Online softmax 有冗余 | 优化 rescaling 操作 | ~2x fewer non-matmul |
| 并行策略 | 在 batch 和 heads 上并行 | 额外在 seq_len 维度并行 | 更好 GPU 利用率 |
| Warp 分配 | 4 warps 分担 QK^T 和 PV | 每个 warp 独立计算 | 减少 warp 间通信 |
| 前向速度 | ~0.5x 理论峰值 | ~0.7x 理论峰值 | A100 达 230 TFLOPS |

### FlashAttention v3 (2024)

针对 **NVIDIA Hopper 架构 (H100)** 的深度优化：

- **WGMMA (Warpgroup Matrix Multiply-Accumulate)**: 利用 Hopper 的新指令
- **TMA (Tensor Memory Accelerator)**: 异步数据加载，计算与IO重叠
- **FP8 支持**: 低精度 Attention 计算，进一步提升吞吐
- **Ping-pong 调度**: 交替使用寄存器组，隐藏延迟

```
FlashAttention 版本演进:

  v1 (2022)                v2 (2023)              v3 (2024)
  ┌──────────┐            ┌──────────┐           ┌──────────┐
  │ Tiling + │            │ 更好并行  │           │ Hopper   │
  │ Online   │  ───→      │ 优化 warp │  ───→    │ WGMMA +  │
  │ Softmax  │            │ 减少冗余  │           │ TMA + FP8│
  └──────────┘            └──────────┘           └──────────┘
   A100: ~0.5x             A100: ~0.7x            H100: ~0.75x
   理论峰值                理论峰值                理论峰值
```

### FlashInfer: 推理专用注意力 Kernel 库

**FlashInfer** 是专为 LLM 推理优化的注意力 kernel 库，被 **vLLM** 和 **SGLang** 使用。

核心特性：

```python
# FlashInfer 的核心优势:

# 1. Block-Sparse Attention: 稀疏注意力模式
#    - Ragged Tensor 支持: 不同请求不同长度, 无需 padding
#    - PagedKVCache 原生支持: 与 vLLM 的 PagedAttention 深度集成

# 2. JIT 编译: Just-In-Time 为特定配置编译最优 kernel
#    - 根据 head_dim, num_heads, dtype 等动态生成
#    - 避免通用 kernel 的性能损失

# 3. MLA (Multi-Latent Attention) 支持
#    - DeepSeek V2/V3 架构的高效实现
#    - 吸收式 (absorbed) MLA kernel

# 4. CUDAGraph 兼容
#    - 支持 CUDA Graph capture, 减少 kernel launch 开销

# 使用示例 (在 vLLM 中)
# vLLM 自动选择 FlashInfer 作为 attention backend:
# vllm serve model --attention-backend flashinfer
```

---

<a id="s03"></a>

## 03 · 注意力架构优化: MHA → MQA → GQA → MLA

### MHA (Multi-Head Attention) — 标准架构

```
Multi-Head Attention (MHA):
每个 head 有独立的 Q, K, V 投影

Input X ──→ ┌─── W_Q1 ──→ Q1 ───┐
            ├─── W_K1 ──→ K1 ───┤── Head 1: Attention(Q1,K1,V1)
            ├─── W_V1 ──→ V1 ───┘
            │
            ├─── W_Q2 ──→ Q2 ───┐
            ├─── W_K2 ──→ K2 ───┤── Head 2: Attention(Q2,K2,V2)
            ├─── W_V2 ──→ V2 ───┘
            │
            ├─── ...
            │
            ├─── W_Qh ──→ Qh ───┐
            ├─── W_Kh ──→ Kh ───┤── Head h: Attention(Qh,Kh,Vh)
            └─── W_Vh ──→ Vh ───┘

KV Cache 大小: 2 × n_layers × n_heads × seq_len × d_head
```

```python
class MultiHeadAttention(torch.nn.Module):
    """标准 Multi-Head Attention"""
    def __init__(self, d_model, n_heads):
        super().__init__()
        self.n_heads = n_heads
        self.d_head = d_model // n_heads

        # 每个 head 都有独立的 Q, K, V 投影
        self.W_q = torch.nn.Linear(d_model, n_heads * self.d_head)  # 独立 Q
        self.W_k = torch.nn.Linear(d_model, n_heads * self.d_head)  # 独立 K
        self.W_v = torch.nn.Linear(d_model, n_heads * self.d_head)  # 独立 V
        self.W_o = torch.nn.Linear(n_heads * self.d_head, d_model)

    def forward(self, x, kv_cache=None):
        B, L, _ = x.shape
        Q = self.W_q(x).view(B, L, self.n_heads, self.d_head)
        K = self.W_k(x).view(B, L, self.n_heads, self.d_head)
        V = self.W_v(x).view(B, L, self.n_heads, self.d_head)

        # KV Cache: 存储所有 n_heads 的 K, V → 内存占用最大
        if kv_cache is not None:
            K = torch.cat([kv_cache[0], K], dim=1)
            V = torch.cat([kv_cache[1], V], dim=1)

        # ... attention 计算 ...
        return output, (K, V)
```

### MQA (Multi-Query Attention) — 极致压缩

> **MQA** (Google, 2019): 所有 Query heads 共享同一组 K, V。

```
Multi-Query Attention (MQA):
所有 heads 共享 1 个 K 和 1 个 V

Input X ──→ ┌─── W_Q1 ──→ Q1 ───┐
            ├─── W_Q2 ──→ Q2 ───┤
            ├─── ...             ├── 共享 K, V
            ├─── W_Qh ──→ Qh ───┤
            │                    │
            ├─── W_K  ──→ K ────┘  ← 只有 1 个 K!
            └─── W_V  ──→ V ──────── 只有 1 个 V!

KV Cache 大小: 2 × n_layers × 1 × seq_len × d_head
              缩减为 MHA 的 1/n_heads !
```

```python
class MultiQueryAttention(torch.nn.Module):
    """Multi-Query Attention: 所有 heads 共享 K, V"""
    def __init__(self, d_model, n_heads):
        super().__init__()
        self.n_heads = n_heads
        self.d_head = d_model // n_heads

        self.W_q = torch.nn.Linear(d_model, n_heads * self.d_head)  # n_heads 个 Q
        self.W_k = torch.nn.Linear(d_model, self.d_head)            # 仅 1 个 K!
        self.W_v = torch.nn.Linear(d_model, self.d_head)            # 仅 1 个 V!
        self.W_o = torch.nn.Linear(n_heads * self.d_head, d_model)

    def forward(self, x, kv_cache=None):
        B, L, _ = x.shape
        Q = self.W_q(x).view(B, L, self.n_heads, self.d_head)
        K = self.W_k(x).view(B, L, 1, self.d_head)  # 仅 1 个 head
        V = self.W_v(x).view(B, L, 1, self.d_head)  # 仅 1 个 head

        # 广播 K, V 到所有 heads (无需额外存储)
        K = K.expand(-1, -1, self.n_heads, -1)
        V = V.expand(-1, -1, self.n_heads, -1)

        # KV Cache 只需存储 1 个 head 的 K, V → 极小!
        return output, (K[:, :, :1, :], V[:, :, :1, :])
```

代表模型: **PaLM**, **Falcon-40B/180B**, **StarCoder**

### GQA (Grouped-Query Attention) — 平衡之选

> **GQA** (Google, 2023): 将 Query heads 分组，每组共享一个 K, V head。

```
Grouped-Query Attention (GQA):
n_heads=8, n_kv_heads=2, group_size=4

Input X ──→ ┌─── W_Q1 ──→ Q1 ───┐
            ├─── W_Q2 ──→ Q2 ───┤── Group 1: 共享 K1, V1
            ├─── W_Q3 ──→ Q3 ───┤
            ├─── W_Q4 ──→ Q4 ───┘
            │
            ├─── W_K1 ──→ K1 ─────── Group 1 的 KV
            ├─── W_V1 ──→ V1 ───────
            │
            ├─── W_Q5 ──→ Q5 ───┐
            ├─── W_Q6 ──→ Q6 ───┤── Group 2: 共享 K2, V2
            ├─── W_Q7 ──→ Q7 ───┤
            ├─── W_Q8 ──→ Q8 ───┘
            │
            ├─── W_K2 ──→ K2 ─────── Group 2 的 KV
            └─── W_V2 ──→ V2 ───────

KV Cache 大小: 2 × n_layers × n_kv_heads × seq_len × d_head
              缩减为 MHA 的 n_kv_heads / n_heads
```

```python
class GroupedQueryAttention(torch.nn.Module):
    """Grouped-Query Attention (GQA): Llama 2/3, Mistral 使用"""
    def __init__(self, d_model, n_heads, n_kv_heads):
        super().__init__()
        self.n_heads = n_heads
        self.n_kv_heads = n_kv_heads
        self.n_groups = n_heads // n_kv_heads  # 每个 KV head 服务几个 Q head
        self.d_head = d_model // n_heads

        self.W_q = torch.nn.Linear(d_model, n_heads * self.d_head)
        self.W_k = torch.nn.Linear(d_model, n_kv_heads * self.d_head)  # 少于 n_heads
        self.W_v = torch.nn.Linear(d_model, n_kv_heads * self.d_head)  # 少于 n_heads
        self.W_o = torch.nn.Linear(n_heads * self.d_head, d_model)

    def forward(self, x, kv_cache=None):
        B, L, _ = x.shape
        Q = self.W_q(x).view(B, L, self.n_heads, self.d_head)
        K = self.W_k(x).view(B, L, self.n_kv_heads, self.d_head)
        V = self.W_v(x).view(B, L, self.n_kv_heads, self.d_head)

        # 关键: repeat K, V 以匹配 Q 的 head 数量
        # [B, L, n_kv_heads, d] → [B, L, n_heads, d]
        K = K.repeat_interleave(self.n_groups, dim=2)
        V = V.repeat_interleave(self.n_groups, dim=2)

        # 实际 KV Cache 只存 n_kv_heads 个 head
        return output, (K[:, :, ::self.n_groups, :], V[:, :, ::self.n_groups, :])

# Llama-3.1 配置:
# 8B:  n_heads=32, n_kv_heads=8   → KV Cache 减少 4x
# 70B: n_heads=64, n_kv_heads=8   → KV Cache 减少 8x
# 405B: n_heads=128, n_kv_heads=8 → KV Cache 减少 16x
```

### MLA (Multi-Latent Attention) — DeepSeek 创新

> **MLA** (DeepSeek V2, 2024): 通过低秩压缩将 KV 投影到低维潜在空间，
> 只需缓存极小的 latent vector，实现比 MQA 更小的 KV Cache 且不损失质量。

```
Multi-Latent Attention (MLA):
核心: KV 低秩压缩 → 缓存 latent vector

                    ┌──── d_model (e.g., 5120) ────┐
Input X ───────────→│                               │
                    └───────────────────────────────┘
                              │
                    ┌─────────▼──────────┐
                    │ 下投影 W_dkv        │  d_model → d_latent (e.g., 512)
                    │ (压缩)             │
                    └─────────┬──────────┘
                              │
                    ┌─────────▼──────────┐
                    │  c_kv (latent)      │  ← 只缓存这个! 极小!
                    │  维度: d_latent     │     d_latent << n_kv_heads × d_head
                    └────┬─────────┬─────┘
                         │         │
              ┌──────────▼─┐  ┌───▼──────────┐
              │ 上投影 W_uk │  │ 上投影 W_uv   │  d_latent → n_heads × d_head
              │ (还原 K)   │  │ (还原 V)      │
              └──────┬─────┘  └───┬───────────┘
                     │            │
                   K_full       V_full    ← 推理时实时还原, 不需缓存
```

```python
class MultiLatentAttention(torch.nn.Module):
    """Multi-Latent Attention (MLA): DeepSeek V2/V3 创新

    核心思想:
    1. 用低秩分解压缩 KV: X → c_kv (latent) → K, V
    2. KV Cache 只存 c_kv, 维度远小于 n_kv_heads * d_head
    3. 数学等价于在低维空间做 attention (吸收上投影到 Q 中)
    """
    def __init__(self, d_model, n_heads, d_head, d_latent):
        super().__init__()
        self.n_heads = n_heads
        self.d_head = d_head
        self.d_latent = d_latent  # 潜在空间维度, 远小于 n_heads * d_head

        # Q 投影 (正常)
        self.W_q = torch.nn.Linear(d_model, n_heads * d_head)

        # KV 下投影: d_model → d_latent (压缩)
        self.W_dkv = torch.nn.Linear(d_model, d_latent)

        # KV 上投影: d_latent → n_heads * d_head (还原)
        self.W_uk = torch.nn.Linear(d_latent, n_heads * d_head)
        self.W_uv = torch.nn.Linear(d_latent, n_heads * d_head)

    def forward(self, x, kv_cache=None):
        B, L, _ = x.shape

        Q = self.W_q(x)  # [B, L, n_heads * d_head]

        # KV 压缩: 只缓存 latent vector
        c_kv = self.W_dkv(x)  # [B, L, d_latent]  ← KV Cache 只存这个!

        if kv_cache is not None:
            c_kv = torch.cat([kv_cache, c_kv], dim=1)

        # 实时还原 K, V (不需缓存完整 K, V)
        K = self.W_uk(c_kv)  # [B, total_L, n_heads * d_head]
        V = self.W_uv(c_kv)  # [B, total_L, n_heads * d_head]

        # ... attention 计算 ...

        # 关键: KV Cache 只存 c_kv, 大小为 d_latent per token
        return output, c_kv

# DeepSeek V2 配置:
# d_model=5120, n_heads=128, d_head=128
# d_latent=512  → KV Cache = 512 per token per layer
# 对比 GQA (n_kv_heads=8): KV Cache = 2 × 8 × 128 = 2048 per token per layer
# MLA 进一步压缩了 4x!
```

### 架构对比总结

| 架构 | KV Cache / token / layer | 代表模型 | 特点 |
|------|-------------------------|---------|------|
| **MHA** | 2 × n_heads × d_head | GPT-3, BERT | 基线，KV Cache 最大 |
| **MQA** | 2 × 1 × d_head | PaLM, Falcon | 极小 KV，质量略有下降 |
| **GQA** | 2 × n_kv_heads × d_head | Llama 3, Mistral, Qwen2 | 平衡质量与效率 |
| **MLA** | 2 × d_latent (极小) | DeepSeek V2/V3/R1 | 极小 KV，质量不降反升 |

> **实际数值对比 (以 d_model=8192, n_heads=64, d_head=128 为例)**:
> - MHA: 2 × 64 × 128 = 16384 per token per layer
> - MQA: 2 × 1 × 128 = 256 per token per layer (64x 压缩)
> - GQA (8 kv_heads): 2 × 8 × 128 = 2048 per token per layer (8x 压缩)
> - MLA (d_latent=512): 2 × 512 = 1024 per token per layer (16x 压缩)

---

<a id="s04"></a>

## 04 · DeepSeek 架构深度解析

> 前面 §3.4 介绍了 MLA 的数学原理。本节从工程视角全面拆解 DeepSeek 架构的三大核心创新——**FlashMLA、DeepSeekMoE、Multi-Token Prediction**——以及围绕它们构建的开源基础设施。

### DeepSeek 架构总览

**演进路线**:

```
DeepSeek V1 (2024.01)          DeepSeek V2 (2024.05)          DeepSeek V3 (2024.12)          DeepSeek R1 (2025.01)
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  标准 MHA                   →   MLA (首创)                  →   MLA + MTP                  →   MLA + MTP + RL
  标准 Dense FFN             →   DeepSeekMoE (首创)          →   Auxiliary-Loss-Free MoE    →   同 V3 架构
  67B 参数                   →   236B 总参 / 21B 激活        →   671B 总参 / 37B 激活       →   671B 总参 / 37B 激活
```

**DeepSeek V3 核心数据**:

| 指标 | 数值 | 意义 |
|------|------|------|
| 总参数量 | 671B | 与 Llama 3 405B 同级别的能力 |
| 激活参数量 | 37B | 每个 token 仅激活 ~5.5% 参数 |
| 训练 GPU | 2048 × H800 | 非顶级 H100 集群 |
| 训练成本 | ~$5.5M | GPT-4 估算成本的 1/20 |
| 训练 Token 数 | 14.8T | 充分训练 |
| 上下文长度 | 128K | 长上下文支持 |

**三大核心创新的协同关系**:

```
┌─────────────────────────────────────────────────────────────────┐
│                    DeepSeek V3 / R1 Architecture                │
│                                                                 │
│  ┌──────────────┐   ┌──────────────────┐   ┌────────────────┐  │
│  │     MLA      │   │   DeepSeekMoE    │   │      MTP       │  │
│  │  (Attention) │   │   (FFN Layer)    │   │  (Prediction)  │  │
│  ├──────────────┤   ├──────────────────┤   ├────────────────┤  │
│  │ 低秩压缩 KV  │   │ Shared + Routed  │   │ 多 token 并行  │  │
│  │ Cache 降 16x │   │ Expert 激活 5.5% │   │ 预测提升质量   │  │
│  │ FlashMLA加速 │   │ 无辅助损失均衡   │   │ 可做投机解码   │  │
│  └──────┬───────┘   └────────┬─────────┘   └───────┬────────┘  │
│         │                    │                      │           │
│         └────────────────────┼──────────────────────┘           │
│                              ▼                                  │
│              训练高效 + 推理高效 + 质量不降反升                    │
└─────────────────────────────────────────────────────────────────┘
```

---

### FlashMLA — MLA 的高性能推理 Kernel

> DeepSeek 开源 22.01 发布。FlashMLA 是专门为 MLA decode 阶段优化的 CUDA kernel，将 MLA 的 latent vector 解压缩与 FlashAttention 的分块计算融合，避免中间结果 materialization。

**为什么需要 FlashMLA？**

MLA 在数学上等价于一个低秩分解的注意力计算（参考 §3.4）。Decode 阶段需要：
1. 从 KV Cache 中读取压缩的 latent vector `c_kv` (维度 `d_latent`)
2. 通过上投影矩阵恢复 K, V (维度 `n_heads × d_head`)
3. 执行标准 Attention 计算

**朴素实现的瓶颈**:

```
朴素 MLA Decode:
  c_kv [seq_len, d_latent]          ← 从 KV Cache 读取 (Memory Bound)
       │
       ▼
  W_UK @ c_kv → K [seq_len, n_heads, d_head]    ← 上投影 (Compute Bound, 但产生大中间张量)
  W_UV @ c_kv → V [seq_len, n_heads, d_head]    ← 上投影
       │
       ▼
  标准 Attention(Q, K, V)           ← FlashAttention (Memory Bound in decode)

问题: 中间张量 K, V 很大 → 内存带宽浪费
```

**FlashMLA 的融合策略**:

```
FlashMLA Decode (融合 kernel):
  c_kv [seq_len, d_latent]          ← 从 KV Cache 读取 (紧凑!)
       │
       ▼  ┌─────────────────────────────────────────┐
          │  在 SRAM 中完成:                          │
          │  1. 分块加载 c_kv 到 shared memory        │
          │  2. 在片上做 W_UK @ c_kv → K_tile          │
          │  3. 在片上做 W_UV @ c_kv → V_tile          │
          │  4. 在片上做 QK^T → score → softmax → @V   │
          │  5. Online softmax 累加输出                 │
          └─────────────────────────────────────────┘
       │
       ▼
  Output [batch, n_heads, d_head]   ← 直接输出, 无中间 materialization
```

**性能数据 (H800)**:

| 指标 | 标准 FlashAttention Decode | FlashMLA Decode |
|------|---------------------------|-----------------|
| 内存带宽利用率 | ~2000 GB/s | ~3000 GB/s |
| KV Cache 读取量 | `2 × n_heads × d_head` | `d_latent` (压缩 16x) |
| 是否需要上投影 | 不需要 (KV 已展开) | 在片上融合完成 |
| Kernel 融合程度 | Attention only | Decompress + Attention |

**代码接口**:

```python
import flash_mla

# FlashMLA decode 接口
# q_nope: 不带 RoPE 的 query 部分, shape [batch, n_heads, d_nope]
# q_rope: 带 RoPE 的 query 部分, shape [batch, n_heads, d_rope]
# kv_cache: 压缩的 latent vectors, shape [batch, max_seq, d_latent + d_rope]
# block_table: PagedAttention 分块表 (兼容 vLLM)
# cache_seqlens: 每个序列的实际长度

output, softmax_lse = flash_mla.flash_mla_decode(
    q_nope,             # [batch, n_heads, d_nope]
    q_rope,             # [batch, n_heads, d_rope]
    kv_cache,           # [num_blocks, block_size, d_latent + d_rope]
    block_table,        # [batch, max_blocks]
    cache_seqlens,      # [batch]
    d_nope=512,         # latent dimension for nope part
    block_size=64,      # page block size
    softmax_scale=None, # 默认 1/sqrt(d_head)
)
# output shape: [batch, n_heads, d_nope + d_rope]
```

> **关键设计**: FlashMLA 将 `q` 拆为 `q_nope`（不需要位置编码的部分）和 `q_rope`（需要 RoPE 的部分），对应 MLA 中 RoPE 与非 RoPE 分支的解耦设计（参考 §3.4 公式）。KV Cache 中只存储 `[c_kv; k_rope]`，decode 时在 kernel 内部完成解压缩。

---

### DeepSeekMoE — 细粒度混合专家

> DeepSeekMoE 通过**更细粒度的专家划分**和**共享专家机制**，在保持模型质量的前提下大幅降低计算成本。

**架构对比**:

```
标准 MoE (e.g., GShard):                  DeepSeekMoE:
┌─────────────────────┐                  ┌─────────────────────────────────┐
│      Router         │                  │           Router               │
│   (Top-2 of 8)      │                  │       (Top-6 of 160)           │
├───┬───┬───┬───┬─────┤                  ├───────────┬─────────────────────┤
│ E1│ E2│...│ E8│     │                  │  Shared   │  Routed Experts    │
│   │   │   │   │     │                  │  Experts  ├──┬──┬──┬─────┬──┤  │
│ 大│ 大│   │ 大│     │                  │ (始终激活)│e1│e2│e3│ ... │eN│  │
│ 专│ 专│   │ 专│     │                  │  ┌──┐    │  │  │  │     │  │  │
│ 家│ 家│   │ 家│     │                  │  │S1│    │小│小│小│     │小│  │
│   │   │   │   │     │                  │  │S2│    │专│专│专│     │专│  │
│   │   │   │   │     │                  │  └──┘    │家│家│家│     │家│  │
└───┴───┴───┴───┴─────┘                  └──────────┴──┴──┴──┴─────┴──┘
  激活 2/8 = 25%                           Shared 始终激活 + 路由 6/160
```

**与标准 MoE 的详细对比**:

| 特性 | GShard / Switch MoE | DeepSeekMoE |
|------|-------------------|-------------|
| 专家粒度 | 粗 (8-16 个大专家) | 细 (64-160 个小专家) |
| 共享专家 | 无 | 有 (2 个, 始终激活) |
| 路由策略 | Top-1 或 Top-2 | Top-6 (从更多小专家中选) |
| 负载均衡 | 辅助损失 (auxiliary loss) | **无辅助损失均衡** |
| 专家特化程度 | 每个专家覆盖范围大 | 每个专家高度特化 |
| 知识冗余 | 专家间冗余多 | 共享专家兜底, 路由专家特化 |
| 激活参数比例 | ~25% (2/8) | ~5.5% (37B/671B) |

**细粒度专家的直觉**:

```
类比: 组建一个项目团队

GShard 方式:    从 8 个 "全栈工程师" 中选 2 个
                → 每个人都什么都会一点, 重叠多

DeepSeekMoE:    2 个 "项目经理" 始终在场 (Shared Expert)
                + 从 160 个 "专项工程师" 中选 6 个 (Routed Expert)
                → 专项工程师各有专长 (前端/后端/数据库/安全/...)
                → 组合更灵活, 专业度更高
```

**Auxiliary-Loss-Free Load Balancing**:

传统 MoE 的负载均衡通过添加辅助损失实现，但辅助损失会干扰主训练目标。DeepSeek 提出了无损失均衡方案：

```python
# 传统方式: 辅助损失负载均衡
def traditional_moe_loss(router_logits, expert_counts):
    # 主损失
    main_loss = cross_entropy(logits, targets)
    # 辅助损失: 惩罚专家使用不均匀 (会干扰训练!)
    aux_loss = load_balance_loss(expert_counts)
    return main_loss + alpha * aux_loss  # alpha 难调, 损害模型质量

# DeepSeek 方式: 动态偏置项 (不产生梯度, 不影响训练)
class DeepSeekMoERouter(nn.Module):
    def __init__(self, d_model, n_experts):
        self.gate = nn.Linear(d_model, n_experts)
        # 关键: 可学习的偏置项, 但不参与梯度回传
        self.expert_bias = nn.Parameter(torch.zeros(n_experts), requires_grad=False)

    def forward(self, x):
        logits = self.gate(x)  # [batch*seq, n_experts]
        # 加上偏置项影响路由决策 (不产生梯度)
        routing_scores = logits + self.expert_bias
        topk_indices = torch.topk(routing_scores, k=6).indices
        # 但计算权重时用原始 logits (保持训练信号纯净)
        topk_weights = F.softmax(logits.gather(-1, topk_indices), dim=-1)

        # 训练后动态更新偏置: 使用过多的专家降低偏置, 反之升高
        if self.training:
            expert_counts = torch.bincount(topk_indices.flatten(), minlength=self.n_experts)
            self.expert_bias -= lr_bias * (expert_counts - target_count)

        return topk_indices, topk_weights
```

---

### Multi-Token Prediction (MTP)

> 标准自回归模型每步只预测下一个 token。MTP 让模型同时预测未来多个 token，既提升训练信号密度，又可在推理时作为 Speculative Decoding 的 Draft Model。

**原理**:

```
标准自回归 (1-Token Prediction):
  Input:  [The, cat, sat, on]
  Target: [cat, sat, on, the]     ← 每个位置预测下 1 个 token

Multi-Token Prediction (MTP, depth=2):
  Input:  [The, cat, sat, on]
  Head 1: [cat, sat, on, the]     ← 预测 next token (主头)
  Head 2: [sat, on, the, mat]     ← 预测 next-next token (MTP 头)
```

**DeepSeek V3 中的 MTP 实现**:

```
                    ┌─────────────┐
  Input tokens  ──→ │  Transformer │ ──→ hidden states h_t
                    │   Backbone   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │  Main     │ │  MTP     │ │  MTP     │
        │  LM Head  │ │  Head 1  │ │  Head 2  │
        │(next tok) │ │(+2 tok)  │ │(+3 tok)  │
        └──────────┘ └──────────┘ └──────────┘
              │            │            │
              ▼            ▼            ▼
         P(x_{t+1})  P(x_{t+2})  P(x_{t+3})

  每个 MTP Head 内部结构:
  ┌─────────────────────────────────────────┐
  │  Embed(x_{t+k-1}) ──┐                  │
  │                      ├─→ Concat ─→ Linear ─→ Transformer Layer ─→ LM Head
  │  h_t ───────────────┘                  │
  └─────────────────────────────────────────┘
```

**训练 vs 推理的双重价值**:

```python
# === 训练阶段: MTP 提升表示学习质量 ===
class MTPTraining(nn.Module):
    def __init__(self, backbone, n_predict=2):
        self.backbone = backbone
        self.main_head = nn.Linear(d_model, vocab_size)
        # 额外的 MTP 头
        self.mtp_heads = nn.ModuleList([
            MTPHead(d_model, vocab_size) for _ in range(n_predict)
        ])

    def forward(self, input_ids, labels):
        hidden = self.backbone(input_ids)  # [batch, seq, d_model]

        # 主损失: 预测 next token
        main_logits = self.main_head(hidden)
        loss = F.cross_entropy(main_logits.view(-1, vocab_size), labels[:, 1:].reshape(-1))

        # MTP 损失: 预测 next+k token
        for k, mtp_head in enumerate(self.mtp_heads, start=2):
            mtp_logits = mtp_head(hidden, input_ids)  # 融合 hidden 和 embedding
            mtp_labels = labels[:, k:]  # 偏移 k 个位置的标签
            loss += 0.3 * F.cross_entropy(
                mtp_logits[:, :mtp_labels.size(1)].reshape(-1, vocab_size),
                mtp_labels.reshape(-1)
            )
        return loss

# === 推理阶段: MTP 头作为 Draft Model 做 Speculative Decoding ===
# (详见 §5 Speculative Decoding)
def mtp_speculative_decode(model, input_ids, gamma=2):
    """
    利用 MTP 头一次生成 gamma 个候选 token,
    再用主模型一次性验证, 实现加速。

    优势: Draft Model 共享 backbone, 无需额外模型!
    """
    hidden = model.backbone(input_ids)

    # 用 MTP 头生成 draft tokens
    draft_tokens = []
    for mtp_head in model.mtp_heads:
        draft_logit = mtp_head(hidden, input_ids)
        draft_token = draft_logit[:, -1].argmax(dim=-1)
        draft_tokens.append(draft_token)

    # 将 draft tokens 拼接后用主模型一次验证
    candidate = torch.cat([input_ids, torch.stack(draft_tokens, dim=1)], dim=1)
    verify_logits = model.main_head(model.backbone(candidate))

    # 逐位置验证, 接受匹配的 tokens (参考 §5 的验证算法)
    # ...
    return accepted_tokens
```

**MTP 与其他 Speculative Decoding 方案对比**:

| 方案 | Draft Model 来源 | 额外参数 | 额外推理开销 | 代表模型 |
|------|-----------------|---------|-------------|---------|
| MTP (DeepSeek) | 训练时内置的 MTP Head | 极少 (~1 Transformer Layer/Head) | 几乎为零 | DeepSeek V3 |
| EAGLE | 训练独立 Draft Head | 少量 | 低 | EAGLE-2 |
| Medusa | 多个独立预测头 | 少量 (多头) | 低 | Medusa-1/2 |
| 独立小模型 | 完全独立的小 LLM | 大 (完整小模型) | 高 (需运行两个模型) | SpecInfer |

---

### DeepEP — 专家并行通信库

> MoE 推理需要跨 GPU 的 All-to-All 通信将 token 发送到对应专家所在的 GPU。DeepEP 针对这一瓶颈做了深度优化。

**专家并行通信流程**:

```
GPU 0 (Expert 0-39)     GPU 1 (Expert 40-79)    GPU 2 (Expert 80-119)   GPU 3 (Expert 120-159)
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│ Token A → Expert 5│   │ Token B → Expert 42│  │ Token C → Expert 130│  │ Token D → Expert 15│
│ Token E → Expert 95│  │ Token F → Expert 3│   │ Token G → Expert 80│   │ Token H → Expert 50│
└────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘
         │                      │                      │                      │
         └──────────────────────┼──────────────────────┼──────────────────────┘
                                ▼
                    All-to-All Communication (DeepEP)
                    每个 token 需发送到其路由专家所在的 GPU
```

**DeepEP 的两种模式**:

| 模式 | 适用场景 | 优化策略 | 延迟 | 吞吐 |
|------|---------|---------|------|------|
| **Low-Latency** | Decode (小 batch, 延迟敏感) | 纯 RDMA, 绕过 GPU 内存 | 极低 | 中等 |
| **High-Throughput** | Prefill (大 batch, 吞吐优先) | 计算与通信重叠 (overlap) | 中等 | 极高 |

**计算与通信重叠 (核心优化)**:

```
传统方式 (串行):
  ├── Attention ──┤├── All2All ──┤├── Expert FFN ──┤├── All2All ──┤
  时间: ──────────────────────────────────────────────────────────→

DeepEP 重叠方式:
  ├── Attention ──┤├── Expert FFN ──────────────┤
                  ├── All2All (异步) ──┤         ├── All2All ──┤
  时间: ─────────────────────────────────────────────────────→
                                       ↑ 通信完成, FFN 立即开始
```

---

### DeepSeek 开源生态一览

| 项目 | 功能定位 | 关键特性 | 链接 |
|------|---------|---------|------|
| **FlashMLA** | MLA decode kernel | BF16, H800 3000GB/s 带宽利用率 | github.com/deepseek-ai/FlashMLA |
| **DeepEP** | Expert parallel 通信 | Low-latency / High-throughput 双模式 | github.com/deepseek-ai/DeepEP |
| **DeepGEMM** | FP8 矩阵乘法 | 支持 dense/MoE GEMM, 无需预编译 | github.com/deepseek-ai/DeepGEMM |
| **DualPipe** | 流水线并行调度 | 双向流水线, 计算通信重叠 | github.com/deepseek-ai/DualPipe |
| **3FS (Fire-Flyer File System)** | 分布式文件系统 | 大规模训练数据 I/O 加速 | github.com/deepseek-ai/3FS |
| **EPLB** | 专家并行负载均衡 | MoE 推理负载均衡策略 | github.com/deepseek-ai/EPLB |

> **DeepSeek 的工程哲学**: 每一个开源项目都针对大规模 MoE 训练/推理的一个具体瓶颈。FlashMLA 解决 attention decode 带宽瓶颈, DeepEP 解决专家并行通信瓶颈, DeepGEMM 解决 FP8 计算瓶颈, DualPipe 解决流水线气泡, 3FS 解决数据读取瓶颈——各个击破, 构成完整的高效推理栈。

---

<a id="s05"></a>

## 05 · KV Cache 优化技术

### PagedAttention (vLLM)

> **PagedAttention** 借鉴操作系统的虚拟内存分页机制，解决 KV Cache 的内存碎片问题。

**传统 KV Cache 管理的问题**:

```
传统 KV Cache: 连续内存分配, 造成严重碎片

请求 A (需要 2048 tokens):
┌──────────────────────────────────────────────┐
│████████████████████ 实际使用 1200 ░░░░░░░░░░│ ← 预分配 2048
└──────────────────────────────────────────────┘
                                  ↑ 浪费的空间!

请求 B (需要 4096 tokens):
┌──────────────────────────────────────────────────────────────────┐
│██████████████████████████████ 实际使用 2500 ░░░░░░░░░░░░░░░░░░░│
└──────────────────────────────────────────────────────────────────┘
                                               ↑ 更多浪费!

问题:
1. 内部碎片: 预分配 > 实际使用, 平均浪费 ~60% 显存
2. 外部碎片: 请求结束后留下不连续的空洞
3. 无法共享: beam search 中多个候选无法共享相同的前缀 KV
```

**PagedAttention 的解决方案**:

```
PagedAttention: 分页管理 KV Cache

物理块 (GPU 显存中):
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ P0   │ │ P1   │ │ P2   │ │ P3   │ │ P4   │ │ P5   │
│ A的  │ │ B的  │ │ A的  │ │ B的  │ │ B的  │ │ 空闲 │
│ 第1页│ │ 第1页│ │ 第2页│ │ 第2页│ │ 第3页│ │      │
└──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘

页表 (逻辑 → 物理映射):
  请求 A: [逻辑0→P0, 逻辑1→P2]         ← 非连续存储!
  请求 B: [逻辑0→P1, 逻辑1→P3, 逻辑2→P4]

优势:
  1. 无内部碎片: 按需分配页, 最后一页浪费 < block_size
  2. 无外部碎片: 任何空闲页都可被任何请求使用
  3. KV 共享: 多个请求可指向同一物理页 (Copy-on-Write)
  4. 显存利用率: 从 ~40% 提升到 ~96%
```

```python
# vLLM 中启用 PagedAttention (默认开启)
# vllm serve meta-llama/Llama-3.1-8B \
#     --block-size 16 \        # 每个 KV 物理块存储 16 个 tokens
#     --gpu-memory-utilization 0.9  # GPU 显存利用率

# PagedAttention 核心数据结构
class BlockTable:
    """页表: 将逻辑 KV 块映射到物理显存块"""
    def __init__(self, max_blocks_per_seq):
        self.table = {}  # {request_id: [physical_block_ids]}

    def allocate(self, request_id, num_tokens, block_size=16):
        num_blocks = (num_tokens + block_size - 1) // block_size
        physical_blocks = self.gpu_allocator.allocate(num_blocks)
        self.table[request_id] = physical_blocks

    def append_token(self, request_id):
        """新生成一个 token, 可能需要分配新块"""
        current_blocks = self.table[request_id]
        if self.is_block_full(current_blocks[-1]):
            new_block = self.gpu_allocator.allocate(1)
            current_blocks.append(new_block)
```

### Prefix Caching (前缀缓存)

> 当多个请求共享相同前缀时 (如 system prompt, few-shot examples)，缓存并复用前缀的 KV Cache。

```
场景: 100 个请求都使用相同的 system prompt

无 Prefix Caching:
  请求1: [System Prompt KV 计算] + [用户问题1 KV]  ← 重复计算!
  请求2: [System Prompt KV 计算] + [用户问题2 KV]  ← 重复计算!
  ...
  请求100: [System Prompt KV 计算] + [用户问题100 KV]

有 Prefix Caching:
  首次:   [System Prompt KV 计算并缓存]
  请求1:  [缓存命中!] + [用户问题1 KV]  ← 直接复用!
  请求2:  [缓存命中!] + [用户问题2 KV]  ← 直接复用!
  ...
  请求100: [缓存命中!] + [用户问题100 KV]

节省: 100x system prompt 计算 → 1x 计算
```

```bash
# vLLM 启用 Prefix Caching
vllm serve meta-llama/Llama-3.1-8B \
    --enable-prefix-caching   # 自动检测和缓存共享前缀

# SGLang: RadixAttention 自动实现更智能的前缀缓存
# RadixAttention 使用 Radix Tree (基数树) 管理前缀
# 自动检测任意粒度的共享前缀, 无需手动配置
python -m sglang.launch_server \
    --model meta-llama/Llama-3.1-8B \
    --port 8000
    # RadixAttention 默认启用, 无需额外配置
```

```
SGLang RadixAttention — 基数树管理 KV Cache:

             root
            /    \
         "你好"   "请帮我"
         /    \        \
    "世界"   "中国"    "写一封"
                        /    \
                   "邮件"   "信"

每个节点存储对应 token 序列的 KV Cache
新请求自动匹配最长前缀, 复用已有 KV
```

### KV Cache 量化

> 将 KV Cache 从 FP16 量化到 FP8/INT8，直接将 KV Cache 显存减半。

```python
# vLLM 中启用 KV Cache 量化
# 方式 1: FP8 KV Cache
# vllm serve meta-llama/Llama-3.1-70B \
#     --kv-cache-dtype fp8_e5m2    # 或 fp8_e4m3

# 方式 2: INT8 KV Cache (需要校准)
# 使用 GPTQ/AWQ 量化时可同时量化 KV Cache

# KV Cache 量化的影响:
# - 显存: 减少 ~50% (FP16 → FP8)
# - 精度: 影响极小, perplexity 增加 < 0.1%
# - 吞吐: 提升 (更多显存可用于 batch)
# - 兼容性: H100 原生支持 FP8, A100 需要模拟
```

| 配置 | KV Cache 大小 | 精度影响 | 适用场景 |
|------|-------------|---------|---------|
| FP16 (默认) | 基线 | 无 | 精度敏感任务 |
| FP8 (e5m2) | 50% | 极小 | 通用推理 |
| FP8 (e4m3) | 50% | 很小 | 通用推理 |
| INT8 | 50% | 小 | 长上下文场景 |
| INT4 | 25% | 中等 | 极端显存受限 |

### KV Cache Offloading (卸载)

> 将不常访问的 KV Cache 从 GPU 显存卸载到 CPU 内存甚至 SSD。

```
KV Cache 分层存储:

┌─────────────────────────────────────────────────────┐
│  GPU HBM (热数据)                                    │
│  ┌───────────────────────────────────────────────┐  │
│  │ 最近的 tokens (当前窗口)                        │  │
│  │ 高频访问的 attention sink tokens               │  │
│  └───────────────────────────────────────────────┘  │
│          ↕ 异步传输 (PCIe/NVLink)                    │
│  CPU DRAM (温数据)                                   │
│  ┌───────────────────────────────────────────────┐  │
│  │ 中间位置的 tokens                               │  │
│  │ 按需预取回 GPU                                  │  │
│  └───────────────────────────────────────────────┘  │
│          ↕ 异步传输                                   │
│  SSD/NVMe (冷数据)                                   │
│  ┌───────────────────────────────────────────────┐  │
│  │ 很少被访问的早期 tokens                          │  │
│  │ 仅在特定 attention 模式下预取                     │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

**SpeCache (投机性预取)**: 预测哪些 KV 即将被需要，提前从 CPU 预取到 GPU。

适用场景：
- 超长上下文 (128K-1M tokens)，KV Cache 超出 GPU 显存
- 可接受一定延迟换取能力扩展

### KV Cache 淘汰策略 (Eviction)

当 KV Cache 超出预算时，选择性地丢弃不重要的 KV 对：

```python
# 常见 KV Cache 淘汰策略

# 1. Window Attention (滑动窗口)
# 只保留最近 W 个 tokens 的 KV
# Mistral 使用: sliding_window=4096
class WindowAttention:
    def evict(self, kv_cache, window_size=4096):
        if kv_cache.seq_len > window_size:
            return kv_cache[:, -window_size:, :, :]
        return kv_cache

# 2. StreamingLLM (Attention Sink + Window)
# 保留开头几个 tokens (attention sinks) + 最近窗口
# 发现: 即使内容不重要, 开头 tokens 吸收了大量 attention
class StreamingLLM:
    def evict(self, kv_cache, n_sink=4, window_size=1024):
        sink = kv_cache[:, :n_sink, :, :]       # 开头的 sink tokens
        recent = kv_cache[:, -window_size:, :, :]  # 最近窗口
        return torch.cat([sink, recent], dim=1)

# 3. H2O (Heavy-Hitter Oracle)
# 保留累积 attention score 最高的 tokens
class HeavyHitterOracle:
    def evict(self, kv_cache, attn_scores, budget):
        # 累积所有层/头的 attention scores
        cumulative = attn_scores.sum(dim=(0, 1))  # [seq_len]
        # 保留 top-k 重要的 tokens
        _, topk_indices = cumulative.topk(budget)
        return kv_cache[:, topk_indices, :, :]

# 4. Scissorhands: 基于 "重要性评分" 的淘汰
# 观察: 重要的 token 在历史中持续重要 (persistence of importance)
```

```
StreamingLLM 可视化:

完整 KV Cache:
┌──┬──────────────────────────────────────────┬──────────┐
│S1│ S2 S3 S4 ... 被淘汰的中间 tokens ...     │ 最近窗口  │
│S2│                                          │ W tokens │
│S3│          这部分被丢弃!                    │          │
│S4│                                          │          │
└──┴──────────────────────────────────────────┴──────────┘
 ↑                                              ↑
 Attention Sinks                           Sliding Window
 (开头 4 个 tokens)                         (最近 1024 tokens)

效果: 支持 "无限" 序列长度推理, 固定内存开销
```

---

<a id="s06"></a>

## 06 · Speculative Decoding (投机解码)

### 核心思想

> 自回归解码的瓶颈：每步只生成 1 个 token，GPU 算力严重浪费。
> 投机解码的直觉：用小模型 "猜" 多个 token，大模型 "一次性验证"。

```
传统 Autoregressive Decoding:

  Step 1: [=====大模型 70B=====] → token_1    (100ms)
  Step 2: [=====大模型 70B=====] → token_2    (100ms)
  Step 3: [=====大模型 70B=====] → token_3    (100ms)
  Step 4: [=====大模型 70B=====] → token_4    (100ms)
  Step 5: [=====大模型 70B=====] → token_5    (100ms)
  ────────────────────────────────────────────────────
  总计: 500ms 生成 5 tokens (100ms/token)


Speculative Decoding:

  Step 1: [小模型 1B] → draft: d1,d2,d3,d4,d5    (15ms, 5个草稿)
  Step 2: [=====大模型 70B=====] → verify all 5    (120ms, 并行验证)
          Accept: d1✓ d2✓ d3✓ d4✗ → 接受 3 个 + 修正 1 个 = 4 tokens
  ────────────────────────────────────────────────────
  总计: 135ms 生成 4 tokens (33.75ms/token, ~3x 加速!)
```

### 数学保证: 修改拒绝采样

> **关键性质**: 投机解码 **数学上保证** 输出分布与原始大模型完全一致。

```python
def speculative_decoding_step(
    target_model,     # 大模型 (70B)
    draft_model,      # 小模型 (1B)
    input_ids,        # 当前输入
    num_speculative_tokens=5  # 猜测 token 数
):
    """
    投机解码的一步:
    1. 小模型自回归生成 k 个草稿 tokens
    2. 大模型一次前向传播验证所有 k 个 tokens
    3. 用修改拒绝采样决定接受/拒绝
    """
    # Step 1: 小模型快速生成草稿
    draft_tokens = []
    draft_probs = []
    current = input_ids.clone()

    for _ in range(num_speculative_tokens):
        logits = draft_model(current)
        prob = torch.softmax(logits[:, -1, :], dim=-1)
        token = torch.multinomial(prob, 1)
        draft_tokens.append(token)
        draft_probs.append(prob)
        current = torch.cat([current, token], dim=-1)

    # Step 2: 大模型一次性验证所有草稿 tokens
    # 输入: [原始 tokens, draft_1, draft_2, ..., draft_k]
    # 输出: k+1 个位置的概率分布 (并行计算!)
    all_tokens = torch.cat([input_ids] + draft_tokens, dim=-1)
    target_logits = target_model(all_tokens)
    target_probs = torch.softmax(target_logits, dim=-1)

    # Step 3: 修改拒绝采样 — 保证与大模型分布一致
    accepted = 0
    for i in range(num_speculative_tokens):
        draft_token = draft_tokens[i]
        p_target = target_probs[i][draft_token]  # 大模型给该 token 的概率
        p_draft = draft_probs[i][draft_token]     # 小模型给该 token 的概率

        # 接受概率: min(1, p_target / p_draft)
        accept_prob = min(1.0, (p_target / p_draft).item())

        if torch.rand(1).item() < accept_prob:
            accepted += 1  # 接受这个 token
        else:
            # 拒绝: 从修正分布 max(0, p_target - p_draft) 中重新采样
            corrected = torch.clamp(target_probs[i] - draft_probs[i], min=0)
            corrected = corrected / corrected.sum()
            new_token = torch.multinomial(corrected, 1)
            # 用修正后的 token 替换, 后续草稿全部丢弃
            break

    # 返回接受的 tokens (数学上等价于直接从大模型采样)
    return accepted_tokens
```

> **为什么输出分布完全一致？**
> 修改拒绝采样的数学证明：
> P(accept x and output x) + P(reject and resample x) = p_target(x)
> 即无论 token 是被接受还是被修正重采样，最终的边际分布都等于大模型分布。

### Acceptance Rate 与加速比

```python
# 加速比的理论分析
def expected_speedup(acceptance_rate, k, t_draft, t_target):
    """
    acceptance_rate (α): 草稿被接受的概率
    k: 每轮猜测的 token 数
    t_draft: 小模型生成 1 个 token 的时间
    t_target: 大模型生成 1 个 token 的时间 (≈ 验证 k 个的时间)
    """
    # 期望接受的 tokens 数 (几何分布)
    expected_accepted = (1 - acceptance_rate**(k+1)) / (1 - acceptance_rate)

    # 每轮时间
    time_per_round = k * t_draft + t_target

    # 加速比 = (无投机的时间) / (投机的时间)
    baseline_time = expected_accepted * t_target
    speedup = baseline_time / time_per_round

    return speedup

# 示例计算
# α=0.8, k=5, t_draft=10ms, t_target=100ms
# expected_accepted ≈ 4.0 tokens/round
# time_per_round = 50 + 100 = 150ms
# baseline = 4.0 * 100 = 400ms
# speedup = 400/150 ≈ 2.67x
```

影响 Acceptance Rate 的因素：

| 因素 | 影响 | 说明 |
|------|------|------|
| Draft/Target 模型相似度 | 高相似度 → 高 α | 同系列模型效果最好 |
| 任务类型 | 确定性任务 α 更高 | 代码、翻译 > 创意写作 |
| Temperature | 低温 α 更高 | T=0 (greedy) 时 α 最高 |
| 猜测长度 k | k 越大, 后面的 α 越低 | 通常 k=3~5 最优 |

### 投机解码的变体

```
投机解码变体对比:

┌────────────────┬──────────────────────┬──────────────────┐
│     方法        │      Draft 来源       │      特点        │
├────────────────┼──────────────────────┼──────────────────┤
│ 独立 Draft     │ 小模型              │ 最灵活, 需额外    │
│ Model          │ (Llama-1B for 70B)  │ 显存加载 draft    │
├────────────────┼──────────────────────┼──────────────────┤
│ Self-          │ 目标模型的浅层       │ 无需额外模型,     │
│ Speculation    │ (跳过部分层)         │ 质量取决于层选择   │
├────────────────┼──────────────────────┼──────────────────┤
│ EAGLE          │ 特征级预测          │ 不在 token 空间,   │
│ (2024)         │ (用特征预测特征)     │ 在隐藏层空间预测   │
│                │                     │ 2.5-3.5x 加速     │
├────────────────┼──────────────────────┼──────────────────┤
│ Medusa         │ 多头并行预测         │ 不需要 draft 模型, │
│ (2024)         │ (在最后一层加多个头)  │ 训练额外的预测头   │
│                │                     │ 需要微调           │
├────────────────┼──────────────────────┼──────────────────┤
│ Lookahead      │ Jacobi 迭代         │ 无需训练/额外模型  │
│ Decoding       │ (并行猜测+修正)      │ 利用 n-gram 池     │
└────────────────┴──────────────────────┴──────────────────┘
```

### vLLM 中使用投机解码

```bash
# 方式 1: 独立 Draft 模型
vllm serve meta-llama/Llama-3.1-70B \
    --speculative-model meta-llama/Llama-3.1-8B \
    --num-speculative-tokens 5 \
    --speculative-disable-mqa-scorer false \
    --tensor-parallel-size 4

# 方式 2: EAGLE 投机 (需要 EAGLE 头)
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --speculative-model yuhuili/EAGLE-LLaMA3.1-Instruct-70B \
    --speculative-method eagle \
    --num-speculative-tokens 5

# 方式 3: N-gram 基础 (无需额外模型)
vllm serve meta-llama/Llama-3.1-8B \
    --speculative-model "[ngram]" \
    --ngram-prompt-lookup-max 4 \
    --num-speculative-tokens 5

# 注意事项:
# - 投机解码主要降低 latency, 不一定提高 throughput
# - batch 较大时收益递减 (decode 阶段已经较饱和)
# - 适合在线服务的低延迟场景
```

---

<a id="s07"></a>

## 07 · Prefill-Decode 分离 (PD Disaggregation)

### 为什么要分离

> Prefill 和 Decode 阶段有截然不同的计算特征，混合部署导致互相干扰。

```
┌──────────────────────────────────────────────────────────────┐
│          Prefill vs Decode 特征对比                           │
├────────────────────┬────────────────────┬────────────────────┤
│        维度         │     Prefill        │      Decode        │
├────────────────────┼────────────────────┼────────────────────┤
│  计算特征           │ Compute-bound      │ Memory-bound       │
│  持续时间           │ 短 (毫秒~秒级)      │ 长 (秒~分钟级)     │
│  GPU 利用率         │ 高 (大量矩阵乘)     │ 低 (内存访问为主)   │
│  内存带宽需求        │ 中等               │ 高 (KV Cache 读取)  │
│  Batch 特征         │ 通常 1 个大请求     │ 多个并发请求        │
│  延迟敏感度          │ TTFT 敏感          │ TPOT 敏感          │
│  最优 GPU 配置      │ 高 FLOPS           │ 高显存带宽          │
└────────────────────┴────────────────────┴────────────────────┘
```

**混合部署的问题**:

```
混合部署 (传统方式):

时间线 ──────────────────────────────────────────────→

GPU 0: [Prefill A][Decode A..........][Prefill B][Decode B...]
       ↑                              ↑
       当 Prefill A 占用 GPU 时,        新请求 B 的 Prefill
       其他请求的 Decode 被阻塞!        也会打断正在 Decode 的请求

问题:
1. Prefill 占用大量算力 → Decode 请求饿死 → TPOT 抖动
2. Decode 占用大量显存 → Prefill 请求排队 → TTFT 增加
3. 两种负载模式无法各自优化 → 整体效率低下
```

### DistServe (OSDI 2024)

> **DistServe**: 业界首个系统性的 PD 分离方案。

```
DistServe 架构:

┌─────────────────────────────────────────────────────────┐
│                     请求路由器                            │
│               (Request Router / Scheduler)               │
└────────────┬───────────────────────────────┬─────────────┘
             │                               │
             ▼                               ▼
┌────────────────────────┐     ┌────────────────────────────┐
│   Prefill Cluster      │     │    Decode Cluster           │
│  ┌──────────────────┐  │     │  ┌────────────────────────┐ │
│  │ Prefill Worker 0 │  │     │  │ Decode Worker 0        │ │
│  │ (高 FLOPS GPU)   │  │     │  │ (高带宽 GPU / 多GPU)   │ │
│  └──────────────────┘  │     │  └────────────────────────┘ │
│  ┌──────────────────┐  │     │  ┌────────────────────────┐ │
│  │ Prefill Worker 1 │  │ KV  │  │ Decode Worker 1        │ │
│  │                  │──┼─传──┼→│                        │ │
│  └──────────────────┘  │ 输  │  └────────────────────────┘ │
│  ┌──────────────────┐  │     │  ┌────────────────────────┐ │
│  │ Prefill Worker 2 │  │     │  │ Decode Worker 2        │ │
│  │                  │  │     │  │                        │ │
│  └──────────────────┘  │     │  └────────────────────────┘ │
└────────────────────────┘     └────────────────────────────┘

流程:
1. 新请求 → Prefill Cluster 执行预填充
2. Prefill 完成后, KV Cache 通过 NVLink/RDMA 传输到 Decode Cluster
3. Decode Cluster 持续执行自回归解码
4. 两个集群独立扩缩容, 互不干扰
```

**DistServe 的关键收益**:

| 指标 | 混合部署 | DistServe | 提升 |
|------|---------|-----------|------|
| 吞吐量 | 基线 | **7.4x** | Prefill/Decode 独立优化 |
| SLO 达标率 | 基线 | **12.6x** 更紧 SLO | 消除互相干扰 |
| TTFT 抖动 | 大 | 小 | Prefill 不被 Decode 阻塞 |
| TPOT 抖动 | 大 | 小 | Decode 不被 Prefill 打断 |

### KV Cache 传输的挑战

```python
# PD 分离的核心挑战: KV Cache 传输

def kv_transfer_analysis():
    """分析 KV Cache 传输的带宽需求"""

    # Llama-3.1-70B, GQA with 8 kv_heads
    n_layers = 80
    n_kv_heads = 8
    d_head = 128
    seq_len = 4096  # 假设 4K prompt
    dtype_bytes = 2  # FP16

    # KV Cache 大小 per request
    kv_size = 2 * n_layers * n_kv_heads * seq_len * d_head * dtype_bytes
    print(f"KV Cache per request: {kv_size / 1e6:.1f} MB")
    # ~1.3 GB for 4K prompt!

    # 传输时间
    # NVLink (900 GB/s): ~1.5ms   ← 同机器内, 可接受
    # RDMA (200 Gb/s = 25 GB/s): ~53ms  ← 跨机器, 有延迟
    # PCIe Gen5 (64 GB/s): ~21ms  ← GPU→CPU→GPU

    # 优化策略:
    # 1. 流水线传输: Prefill 完成一层就传输一层, 不等全部完成
    # 2. KV Cache 压缩/量化: FP16→FP8 传输量减半
    # 3. 传输与计算重叠: 异步传输

kv_transfer_analysis()
```

### TaiChi (2025) 与 Mooncake

**TaiChi**: 动态在 disaggregation (分离) 和 aggregation (聚合) 之间切换：
- 负载高时: 分离部署以提升吞吐
- 负载低时: 聚合部署以降低延迟
- 使用 profiling 自动决策最优配置

**Mooncake** (月之暗面/Kimi):
- KV Cache 为中心的分离式架构
- 全局 KV Cache 池 (分布式存储)
- 专门的 KV Cache Transfer Engine

### 生产环境部署

```bash
# vLLM 实验性支持 PD 分离 (v0.8+)
# Prefill 节点
vllm serve meta-llama/Llama-3.1-70B \
    --enable-disaggregated-prefill \
    --disaggregated-prefill-role prefill

# Decode 节点
vllm serve meta-llama/Llama-3.1-70B \
    --enable-disaggregated-prefill \
    --disaggregated-prefill-role decode

# NVIDIA Dynamo: 生产级 PD 分离编排
# - 自动路由请求到 Prefill / Decode 节点
# - KV Cache 传输优化 (NIXL 库)
# - 动态扩缩容
```

```
NVIDIA Dynamo PD 分离架构:

┌─────────────────────────────────────────────────┐
│                  Dynamo Router                   │
│            (智能请求路由 + 负载均衡)               │
└────────┬──────────────────────────┬──────────────┘
         │                          │
   ┌─────▼──────┐           ┌──────▼───────┐
   │  Prefill   │   NIXL    │   Decode     │
   │  Workers   │◄─────────►│   Workers    │
   │ (H100 TP4) │ KV传输    │ (H100 TP2)  │
   └────────────┘           └──────────────┘

NIXL: NVIDIA Inter-node eXchange Library
- 高效 GPU-to-GPU KV Cache 传输
- 支持 NVLink, InfiniBand RDMA
- 零拷贝传输优化
```

---

<a id="s08"></a>

## 08 · 长上下文优化

### 长上下文的挑战

```
序列长度与资源消耗的关系:

seq_len     Attention 计算    KV Cache (70B, GQA-8)
──────────────────────────────────────────────────
  4K        16M 操作            ~1.3 GB
  32K       1G 操作             ~10.5 GB
  128K      16G 操作            ~41.9 GB    ← 当前主流上限
  512K      256G 操作           ~167.8 GB   ← 超出单卡显存!
  1M        1T 操作             ~335.5 GB   ← 需要特殊优化
```

### Ring Attention

> 将长序列的 attention 计算分布到多个 GPU 上，每个 GPU 只处理一部分。

```
Ring Attention: 环形通信 + 分块 attention

GPU 0          GPU 1          GPU 2          GPU 3
┌─────┐        ┌─────┐        ┌─────┐        ┌─────┐
│Q0,KV0│ ──→  │Q1,KV1│ ──→  │Q2,KV2│ ──→  │Q3,KV3│
│     │ KV0→  │     │ KV1→  │     │ KV2→  │     │ KV3→
└─────┘   ↑    └─────┘        └─────┘        └─────┘  │
          └────────────────────────────────────────────┘

Step 1: 每个 GPU 计算本地 Q × 本地 KV (同时传输 KV 给下一个 GPU)
Step 2: 每个 GPU 计算本地 Q × 邻居的 KV (同时传输 KV)
Step 3: 重复, 直到每个 GPU 的 Q 都与所有 KV 计算过 attention
Step 4: 结合 Online Softmax 合并结果

优势:
- 每个 GPU 只存储 1/N 的 KV Cache
- 通信与计算重叠, 几乎不增加延迟
- 理论上可支持无限长上下文
```

### 稀疏注意力机制

```
Sliding Window + Global Tokens (Longformer 风格):

          T1  T2  T3  T4  T5  T6  T7  T8  T9  T10 T11 T12
T1  (G)   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●
T2        ●   ●   ●   ○   ○   ○   ○   ○   ○   ○   ○   ○
T3        ●   ●   ●   ●   ○   ○   ○   ○   ○   ○   ○   ○
T4        ●   ○   ●   ●   ●   ○   ○   ○   ○   ○   ○   ○
T5        ●   ○   ○   ●   ●   ●   ○   ○   ○   ○   ○   ○
T6  (G)   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●
T7        ●   ○   ○   ○   ○   ●   ●   ●   ○   ○   ○   ○
T8        ●   ○   ○   ○   ○   ○   ●   ●   ●   ○   ○   ○
T9        ●   ○   ○   ○   ○   ○   ○   ●   ●   ●   ○   ○
T10       ●   ○   ○   ○   ○   ○   ○   ○   ●   ●   ●   ○
T11       ●   ○   ○   ○   ○   ○   ○   ○   ○   ●   ●   ●
T12 (G)   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●   ●

● = 计算 attention    ○ = 跳过 (稀疏)
(G) = Global token, 与所有 tokens 计算 attention
窗口大小 = 3

计算量: O(n × (w + g)) 替代 O(n²)
其中 w = 窗口大小, g = global token 数量
```

### Context Compression (上下文压缩)

```python
# 长上下文压缩策略

# 1. Token Merging/Pruning
# 合并或剪枝不重要的 token 表示
# 例: 将早期 1000 个 tokens 压缩为 100 个 "summary tokens"

# 2. Gisting (要点提取)
# 训练模型将长前缀压缩为少量 "gist tokens"
# [long system prompt...] → [gist_1, gist_2, ..., gist_k]

# 3. 分层压缩 (Hierarchical)
# 越早的 context 压缩比越高:
# - 最近 4K tokens: 完整保留
# - 4K-32K: 2x 压缩
# - 32K-128K: 8x 压缩
# - 128K+: 32x 压缩

class HierarchicalCompression:
    def compress(self, kv_cache, current_len):
        tiers = [
            (4096, 1),      # 最近 4K: 不压缩
            (32768, 2),     # 4K-32K: 2x 压缩
            (131072, 8),    # 32K-128K: 8x 压缩
        ]
        compressed = []
        for limit, ratio in tiers:
            segment = kv_cache[..., :limit, :]
            if ratio > 1:
                # 平均池化压缩
                segment = segment.unfold(-2, ratio, ratio).mean(-1)
            compressed.append(segment)
        return torch.cat(compressed, dim=-2)
```

### 长上下文优化总结

| 技术 | 原理 | 优势 | 劣势 |
|------|------|------|------|
| Ring Attention | 多 GPU 分布 attention | 无损, 可扩展 | 需要多卡, 通信开销 |
| Sliding Window | 局部窗口 attention | 简单, O(n) | 丢失远距离依赖 |
| Sparse Attention | 稀疏模式 | 灵活 | 需要设计 pattern |
| Context Compression | 压缩早期 context | 节省显存 | 有信息损失 |
| KV Cache Offload | GPU→CPU→SSD | 不丢信息 | 访问延迟高 |
| StreamingLLM | Sink + Window | 无限长度 | 中间信息丢失 |

---

<a id="s09"></a>

## 09 · 综合实战: 优化配置参考

### 不同场景的推荐配置

```python
# 场景 1: 在线聊天服务 (低延迟优先)
online_chat_config = {
    "model": "meta-llama/Llama-3.1-70B-Instruct",
    "tensor_parallel_size": 4,
    "attention_backend": "flashinfer",       # FlashInfer kernel
    "enable_prefix_caching": True,           # 缓存 system prompt
    "speculative_model": "meta-llama/Llama-3.1-8B",  # 投机解码降延迟
    "num_speculative_tokens": 5,
    "kv_cache_dtype": "fp8_e5m2",           # FP8 KV Cache 省显存
    "max_model_len": 8192,
    "gpu_memory_utilization": 0.9,
}

# 场景 2: 批量文档处理 (高吞吐优先)
batch_processing_config = {
    "model": "meta-llama/Llama-3.1-70B-Instruct",
    "tensor_parallel_size": 4,
    "attention_backend": "flash_attn",
    "enable_prefix_caching": True,
    "enable_chunked_prefill": True,          # 分块 prefill, 减少抖动
    "max_num_batched_tokens": 65536,         # 大 batch
    "max_num_seqs": 256,                     # 高并发
    "kv_cache_dtype": "fp8_e5m2",
    "gpu_memory_utilization": 0.95,
    # 不用投机解码 (高吞吐场景收益小)
}

# 场景 3: 长上下文分析 (128K+ tokens)
long_context_config = {
    "model": "meta-llama/Llama-3.1-70B-Instruct",
    "tensor_parallel_size": 8,               # 更多 GPU 分担 KV Cache
    "attention_backend": "flashinfer",
    "enable_prefix_caching": True,
    "kv_cache_dtype": "fp8_e5m2",           # 必须量化!
    "max_model_len": 131072,                 # 128K context
    "gpu_memory_utilization": 0.95,
    "enforce_eager": False,                  # 使用 CUDAGraph
    # 考虑 KV Cache offloading 到 CPU
}
```

### 性能指标速查

```
关键性能指标:

┌───────────────────────────────────────────────────────┐
│  指标           │ 含义              │ 优化技术          │
├───────────────────────────────────────────────────────┤
│  TTFT           │ 首 token 延迟      │ Prefix Caching,  │
│  (Time to       │ (Prefill 耗时)    │ Chunked Prefill, │
│  First Token)   │                   │ PD 分离           │
├───────────────────────────────────────────────────────┤
│  TPOT           │ 后续 token 间隔    │ Speculative Dec, │
│  (Time Per      │ (Decode 耗时)     │ KV Cache 优化,   │
│  Output Token)  │                   │ 量化              │
├───────────────────────────────────────────────────────┤
│  Throughput     │ 总吞吐            │ Batching,         │
│  (tokens/s)     │ (整体效率)        │ PagedAttention,   │
│                 │                   │ PD 分离           │
├───────────────────────────────────────────────────────┤
│  GPU 利用率      │ 算力利用效率       │ FlashAttention,  │
│  (MFU)          │ 理论峰值占比       │ 合理 batch size   │
└───────────────────────────────────────────────────────┘
```

---

<a id="s10"></a>

## 10 · 知识图谱

```
                        KV Cache 优化与推理加速 知识图谱
                        ═══════════════════════════════

                          ┌──────────────────────┐
                          │   Attention 是瓶颈    │
                          │  O(n²) 计算 + 内存    │
                          └──────────┬───────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
              ▼                      ▼                      ▼
   ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────────┐
   │  计算层优化       │   │  架构层优化       │   │  系统层优化           │
   └────────┬────────┘   └────────┬────────┘   └──────────┬──────────┘
            │                     │                       │
    ┌───────▼───────┐    ┌───────▼───────┐       ┌───────▼───────┐
    │FlashAttention │    │ MHA→MQA→GQA  │       │ PagedAttention│
    │ v1/v2/v3      │    │    →MLA      │       │ (vLLM)        │
    │ IO 感知优化    │    │ KV 共享/压缩  │       │ 分页内存管理   │
    └───────┬───────┘    └───────┬───────┘       └───────┬───────┘
            │                    │                       │
    ┌───────▼───────┐    ┌───────▼───────┐       ┌───────▼───────┐
    │  FlashInfer   │    │ KV Cache 量化  │       │ Prefix Cache  │
    │ Block-sparse  │    │ FP8/INT8      │       │ RadixAttention│
    │ JIT 编译      │    │ 显存减半       │       │ 前缀复用       │
    └───────────────┘    └───────────────┘       └───────┬───────┘
                                                         │
              ┌──────────────────────────────────────────┘
              │
              ▼
   ┌──────────────────────────────────────────────────────────┐
   │                    高级加速技术                            │
   ├──────────────────┬───────────────────┬───────────────────┤
   │                  │                   │                   │
   ▼                  ▼                   ▼                   ▼
┌────────────┐ ┌────────────┐  ┌─────────────┐  ┌──────────────┐
│ Speculative│ │ PD 分离     │  │ 长上下文优化  │  │ KV 淘汰策略   │
│ Decoding   │ │DistServe   │  │Ring Attention│  │ StreamingLLM │
│ 投机解码    │ │Prefill/    │  │稀疏 Attention│  │ H2O          │
│ 2-3x 加速  │ │Decode 独立 │  │Context 压缩  │  │ Scissorhands │
└────────────┘ └────────────┘  └─────────────┘  └──────────────┘

技术选择路径:
───────────────────────────────────────────────────────
  "我要降低延迟"  → Speculative Decoding + FlashAttention
  "我要提高吞吐"  → PagedAttention + PD分离 + 大Batch
  "我显存不够"    → GQA/MLA + KV量化 + Offloading
  "我要支持长文本" → Ring Attention + 稀疏Attention + KV淘汰
───────────────────────────────────────────────────────
```

---

> **22.04 核心收获**: 推理加速是一个从硬件 (IO 感知) → 算法 (注意力架构) → 系统 (KV Cache 管理) → 策略 (投机解码、PD 分离) 的全栈优化问题。FlashAttention 解决 "怎么算更快"，GQA/MLA 解决 "存什么更少"，PagedAttention 解决 "怎么管理更高效"，Speculative Decoding 解决 "怎么少算几次"，PD Disaggregation 解决 "怎么部署更合理"。

---

[← 上一篇 · GPTQ、AWQ、GGUF 与 FP8 部署](Day03-模型量化技术-GPTQ-AWQ-GGUF-FP8.md) · [本单元目录](../../CATALOG.md#unit-22) · [下一篇 · 分布式训练与参数高效微调 →](Day05-分布式训练与参数高效微调.md)
