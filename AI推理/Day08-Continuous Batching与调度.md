# 连续批处理与请求调度

[首页](../README.md) / [课程目录](../CATALOG.md) / [20 大模型推理原理](../CATALOG.md#unit-20) · 第 08 课

> **学习目标**　短请求先结束时，空出的批次位置如何复用？

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · 为什么需要 Batching](#s01)
- [02 · Static Batching 的问题](#s02)
- [03 · Continuous Batching（Iteration-level Scheduling）](#s03)
- [04 · Iteration-level 调度的细节](#s04)
- [05 · Prefill 和 Decode 如何混在一个 Batch 里](#s05)
- [06 · Chunked Prefill](#s06)
- [07 · Prefill-Decode 分离（Disaggregated Architecture）](#s07)
- [08 · Batching 参数调优](#s08)
- [09 · 不同引擎的 Batching 策略对比](#s09)
- [10 · 和推理部署的连接](#s10)
- [11 · 本章小结](#s11)

</details>

<a id="s01"></a>

## 01 · 为什么需要 Batching

回顾 20.03 和 20.04 的结论：Decode 阶段每步只生成 1 个 token，需要读取整个模型权重但计算量极小，属于 memory-bound。对于 7B 模型 FP16，decode 一步要从 HBM 读约 14 GB 权重，但只跟 1 个 token 做运算。A100 的带宽 2 TB/s 读 14 GB 约 7ms，这 7ms 里计算单元几乎空闲。

结论：**单请求 decode 时，GPU 计算利用率只有 5-10%**。就像一台 64 核的服务器只跑了一个[单线程](../DevOps/操作系统/进程线程协程.md)程序——算力在白白浪费。

而且要注意：**绝大部分推理时间花在 decode 阶段**。一个请求输出 200 个 token，decode 步骤要执行 200 次，prefill 只执行 1 次。所以 decode 阶段的效率基本决定了整个推理服务的吞吐量。

Batching 的核心：既然每步都要读一遍权重，那同时有 N 个请求 decode 时，**读一次权重，同时为 N 个请求计算**：

```
单请求:  读 14GB 权重 → 算 1 个 token   → 利用率 ~5%
Batch=32: 读 14GB 权重 → 算 32 个 token → 利用率 ~60%
权重只读一次，但服务了 32 个请求。吞吐接近线性增长。
```

**DevOps 类比**：和 K8s bin-packing 是同一个思想。你不会给一个 2C 的 Pod 独占一台 64C 的 Node；同理，不应该让 GPU 一次只服务一个 decode 请求。K8s 用 [MostRequestedPriority](../DevOps/kubernetes/Scheduler打分机制.md) 把 Pod 打包到 Node，推理引擎用 max_num_seqs 把请求打包到 GPU。

| 批大小 | GPU 利用率 | 吞吐量(tokens/s) |
|--------|-----------|------------------|
| 1 | 5-10% | ~100 |
| 8 | 30-50% | ~700 |
| 32 | 50-70% | ~2500 |
| 128 | 70-90% | ~6000 |

（示意值，具体取决于模型/GPU/序列长度。关键规律：**吞吐随批大小近线性增长，直到触及显存或带宽上限**。）

---

<a id="s02"></a>

## 02 · Static Batching 的问题

传统 ML serving 的 batching：收集 N 个请求 → 组成 batch → GPU 处理 → 全部返回。对固定长度任务（图像分类：每张图都是 224x224）完美适用。

但 LLM 输出长度**不可预测**。同一 batch 里有的请求回答 1 个 token，有的写 200 个 token。Static batching 下，短请求必须等最长的请求完成：

```
Static Batching (LLM):
Time ──────────────────────────────────────────────────────▶

Req1: [pf][dec][dec][done]..........空等.......................
Req2: [pf][dec][dec][dec][dec][done]........空等..............
Req3: [pf][dec][dec][dec][dec][dec][dec][done]....空等........
Req4: [pf][dec][dec][dec][dec][dec][dec][dec][dec][dec][done]
      ▲                                                    ▲
      所有请求同时开始                        所有请求同时返回

Req5: [============= 在队列里等 ==================][才开始处理]

问题: Req1 第 3 步就完成了，但 GPU 槽位被占到 Req4 结束。
      Req5 本可以立即顶替 Req1，却必须等整个 batch 结束。
```

量化浪费：假设 4 个请求输出分别 20/50/100/200 token：

```
Static Batch 的 GPU 利用率:
                   活跃时段    空等时段    利用率
Req1 (20 tok):     20 步       180 步      10%
Req2 (50 tok):     50 步       150 步      25%
Req3 (100 tok):   100 步       100 步      50%
Req4 (200 tok):   200 步         0 步     100%
                                    平均:  46%

超过一半的 GPU-步 被浪费在空等上。
```

在 DevOps 视角看这就是**资源利用率低下**——你付了 4 个 GPU 槽位的钱，实际只用了不到 2 个的量。

| 限制 | 影响 |
|------|------|
| 等凑齐一批才处理 | 低并发时排队延迟大 |
| 批大小固定 | 无法根据实时负载调整 |
| 输出长度不同导致 padding | 短请求等长请求，P99 由最慢决定 |
| KV Cache 预分配 | 按最大可能长度预留，显存浪费严重 |

这就是 2023 年前 HuggingFace Transformers 原生推理吞吐低的根本原因——它们本质上都是 static batching。

---

<a id="s03"></a>

## 03 · Continuous Batching（Iteration-level Scheduling）

2022 年 Orca 论文提出：**不按 batch 调度，按 iteration（每一步 decode）调度。**

每步 decode 后检查：谁完成了？→ 释放资源。队列有新请求？→ 立即加入。**batch 组成每步都可以变。**

```
Continuous Batching:
Time ──────────────────────────────────────────────────────▶

Req1: [pf][dec][dec][done]
Req5:                [pf][dec][dec][dec][done]      ← Req1 完成, 立即顶替
Req2: [pf][dec][dec][dec][dec][done]
Req6:                          [pf][dec][dec][done] ← Req2 完成, 立即顶替
Req3: [pf][dec][dec][dec][dec][dec][dec][done]
Req4: [pf][dec][dec][dec][dec][dec][dec][dec][dec][dec][done]

GPU 上始终满载，请求完成即返回，新请求即加入。
```

对比一目了然：

```
Static Batching:                     Continuous Batching:
┌────────────────────┐               ┌────────────────────┐
│ Batch 1 (R1-R4)   │               │ Step 1: R1,R2,R3,R4│
│ 等 R4 完成...       │               │ Step 2: R1,R2,R3,R4│
│ 全部返回            │               │ Step 3: R2,R3,R4,R5│ ← R1走,R5进
├────────────────────┤               │ Step 4: R3,R4,R5,R6│ ← R2走,R6进
│ Batch 2 (R5-R8)   │               │ ...持续流转...       │
└────────────────────┘               └────────────────────┘
GPU 在 batch 间空闲                    GPU 始终满载
短请求被长请求拖住                      完成即返回
```

| 场景 | 提升倍数 | 原因 |
|------|---------|------|
| 输出长度方差小 | 1.2-1.5x | 浪费本来就少 |
| 输出长度方差大 | 2-5x | static 浪费严重 |
| 混合长短请求 | 3-4x | 典型生产场景 |

这是 vLLM、SGLang、TensorRT-LLM、DeepSpeed-MII 共同采用的**标配**技术。

---

<a id="s04"></a>

## 04 · Iteration-level 调度的细节

调度器在**每一步 decode 之前**执行以下逻辑：

```
              ┌─────────────────┐
              │ 开始新一步 decode │
              └────────┬────────┘
                       │
              ┌────────▼────────┐
              │ 1. 检查已完成请求 │ → 释放 KV Cache blocks, 返回结果
              └────────┬────────┘
              ┌────────▼────────┐
              │ 2. 检查 KV Cache │ → 够继续一步吗?
              └────────┬────────┘
                  ┌────┴────┐
             够用 │         │ 不够
                  │    ┌────▼─────────┐
                  │    │ 3. Preemption │ → 暂停低优先级请求
                  │    └────┬─────────┘
              ┌───▼────────▼────┐
              │ 4. 从等待队列    │ → 接纳新请求（如果有空间）
              │    取新请求      │
              └────────┬────────┘
              ┌────────▼────────┐
              │ 5. 组装 batch   │ → 发给 GPU 执行
              └─────────────────┘
```

各步骤说明：

**步骤 1 - 检查完成**：每个请求 decode 后检查是否生成了 EOS token 或达到 max_tokens 限制。完成的请求立即从 running batch 移除，KV Cache blocks 归还空闲池。

**步骤 2 - 检查显存**：每个 running 请求每步都在增长（新生成 1 个 token = 需要新的 KV Cache 空间）。调度器计算空闲 block 数是否够所有 running 请求再走一步。

**步骤 3 - Preemption**：KV Cache 不够时暂停优先级最低的请求。两种策略：
- **Swap**：把 KV Cache 从 GPU 搬到 CPU 内存，恢复时搬回来
- **Recompute**：直接丢弃 KV Cache，恢复时重新做 prefill
- vLLM 默认：先尝试 swap，swap 空间不够则 recompute

**步骤 4 - 接纳新请求**：从等待队列按 FCFS（先来先服务）取新请求。检查 KV Cache 空间是否够新请求的 prefill，够则加入 batch。

**步骤 5 - 组装执行**：把所有 active 请求（running 的 decode + 新加入的 prefill）组成一个 batch 发给 GPU。

**DevOps 类比**：

```
K8s Scheduler:                     推理 Scheduler:
触发: 新 Pod 创建/Node 变化         触发: 每步 decode（每 10-50ms）
单位: Pod                          单位: Request
资源: CPU / Memory / GPU           资源: KV Cache blocks
驱逐: Eviction (kubelet)           驱逐: Preemption (scheduler)
参数: requests/limits              参数: max_num_seqs

核心区别: K8s 是 reactive（事件驱动），推理是 proactive（每步运行）
```

调度逻辑本身很轻（纯 CPU，列表遍历），通常 <0.1ms，相比 decode 的 10-50ms 可忽略。

---

<a id="s05"></a>

## 05 · Prefill 和 Decode 如何混在一个 Batch 里

在 continuous batching 中，一个 iteration 可能同时包含 decode 请求（各 1 token）和新加入的 prefill 请求（数百 token）：

```
一个 iteration 的 batch:
  Req-A (decode):  1 token    → attention with full KV Cache
  Req-B (decode):  1 token    → attention with full KV Cache
  Req-C (decode):  1 token    → attention with full KV Cache
  Req-D (prefill): 512 tokens → attention with causal mask
  ──────────────────────────
  Total: 515 tokens → GPU 一次 kernel launch 处理全部
```

**为什么混合比分离好**：

```
强制分离执行:
  [decode step][decode step][==== 整个 prefill ====][decode step]
                            ▲
                            这段时间所有 decode 请求完全停滞
                            用户感受: TPOT 突然飙升

混合执行:
  [dec + small pf][dec + pf chunk][dec + pf chunk][dec only]
  ▲                                                ▲
  decode 每步都在执行                             prefill 分散处理
  TPOT 保持稳定                                  整体利用率更高
```

混合执行的好处：decode 请求不被阻塞，prefill 的计算"填充"了 decode 阶段的空闲算力，GPU 整体利用率更高。

**但问题是**：如果新请求的 prompt 有 32K 个 token，即使混合执行，处理这些 token 的计算量也会显著拉长每步耗时。长 prefill 对 decode 的干扰依然存在，只是程度更可控。这引出下一节的 chunked prefill。

---

<a id="s06"></a>

## 06 · Chunked Prefill

场景：30 个请求正在 decode，新来一个 32K token 的长 prompt。

```
不分块:
  │ step │ step │ step │ ====== 32K prefill ======= │ step │
  │ 15ms │ 15ms │ 15ms │ ======== ~500ms ========== │ 15ms │
                        ▲ 所有 decode 停滞 500ms → TPOT 毛刺!

Chunked Prefill (chunk=512):
  │ dec+chunk │ dec+chunk │ dec+chunk │ ... │ dec+chunk │
  │   ~25ms   │   ~25ms   │   ~25ms   │     │   ~25ms   │
  ▲ 每步 TPOT 从 15ms 涨到 25ms（可控），无 500ms 毛刺
```

**Chunk 大小的权衡**：

```
chunk_size    每步耗时(含 decode)    prefill 总时间    TPOT 稳定性
─────────    ──────────────────    ──────────────    ──────────
不分块        ~500ms (一次完成)      ~500ms            极差(毛刺)
1024          ~45ms                ~560ms            一般
512           ~25ms                ~600ms            好
256           ~18ms                ~650ms            非常好

规律:
- chunk 越小 → TPOT 越稳，但 prefill 总时间越长（overhead 增加）
- chunk 越大 → prefill 越快完成，但 TPOT 毛刺越明显
- 最佳值取决于 SLA 要求和当前 decode 批大小
```

**DevOps 类比**：和限流（Rate Limiting）的思想完全一致——大流量请求拆成小段放行，系统保持稳定，延迟略增但可控。也类似 Linux I/O 调度器（deadline/CFQ）拆分大 I/O 请求，保证小 I/O 不被饿死。

```bash
# vLLM 启用 chunked prefill
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3-8B-Instruct \
    --enable-chunked-prefill \
    --max-num-batched-tokens 2048  # 每步最多处理的 token 数（含 decode + prefill chunk）
```

**何时启用**：
- 有 SLA 要求 TPOT P99 稳定（比如 <50ms）→ 启用
- 输入长度差异大（有些请求几十 token，有些几万 token）→ 启用
- 纯吞吐场景，不关心延迟稳定性 → 可以不启用（不分块的 prefill 总时间更短）

---

<a id="s07"></a>

## 07 · Prefill-Decode 分离（Disaggregated Architecture）

Prefill 是 compute-bound（需要算力），Decode 是 memory-bound（需要带宽）。放在同一 GPU 上互相干扰，就像 CPU 密集型和 I/O 密集型 Pod 混部。

```
分离架构:
  ┌─────────────────┐    KV Cache    ┌─────────────────┐
  │ Prefill GPU(s)  │──── 传输 ────▶│ Decode GPU(s)   │
  │ 优化: FLOPS     │              │ 优化: 带宽       │
  └─────────────────┘              └─────────────────┘
        ▲                                    │
   新请求进入                          token 流式返回

  1. 新请求 → Prefill GPU 计算 KV Cache
  2. KV Cache 传输到 Decode GPU（NVLink / RDMA）
  3. Decode GPU 逐 token 生成
```

**好处**：

| 好处 | 说明 |
|------|------|
| 消除互相干扰 | Prefill 不会阻塞 Decode 的 TPOT |
| 独立优化 | Prefill GPU 选高算力卡，Decode GPU 选高带宽卡 |
| 独立扩缩容 | Prefill 压力大加 Prefill GPU，Decode 压力大加 Decode GPU |
| 硬件异构 | 甚至可以用不同型号 GPU 分别做 Prefill 和 Decode |

**挑战**：

| 挑战 | 说明 |
|------|------|
| KV Cache 传输开销 | 大模型长序列的 KV Cache 可达数十 GB |
| 架构复杂度 | 需要协调 PF/DC 节点，增加系统复杂性 |
| 故障域扩大 | 任一侧故障都影响服务 |
| 成熟度 | 目前还处于早期阶段，工程化程度不如耦合架构 |

**传输开销估算**（Llama-3-8B, 1024 token）：

```
每 token KV Cache = 2(K+V) x 32(层) x 8(GQA heads) x 128(dim) x 2(bytes) = 128 KB
1024 token = 128 MB

传输时间: PCIe ~4ms / NVLink ~0.2ms / RDMA(100G) ~10ms
70B 模型 + 32K token → 30+ GB → NVLink 也要 ~50ms
```

当前进展：

```
研究/项目               状态            特点
─────────────          ──────          ──────
DistServe (论文)        研究原型         首次系统化提出 disaggregated serving
Mooncake (月之暗面)     生产部署         Kimi 背后的生产架构
Splitwise (Microsoft)  研究原型         Azure 规模验证
TensorRT-LLM + Triton  部分支持         通过 Triton Ensemble 实现
vLLM / SGLang          实验阶段         正在积极开发中
```

**要点**：能说清"为什么要分离"和"代价是什么"即可，不需要实现细节。

---

<a id="s08"></a>

## 08 · Batching 参数调优

### max_num_seqs（最大并发序列数）

| 设太低 | 设太高 |
|-------|-------|
| GPU 利用率低，吞吐差 | KV Cache 压力大，频繁 preemption |
| 请求排队长 | TPOT 不稳定，可能 OOM |

```
调优示例 (Llama-3-8B, A100-80GB):
  max_num_seqs=32:   利用率 ~40%, TPOT P99 18ms, 吞吐 ~2000 t/s → 太保守
  max_num_seqs=128:  利用率 ~75%, TPOT P99 32ms, 吞吐 ~5500 t/s → 甜蜜点
  max_num_seqs=512:  利用率 ~80%, TPOT P99 85ms, 吞吐 ~5800 t/s → 过激(preemption)
```

### max_num_batched_tokens（每步最大 token 数）

这个参数控制调度器每一步最多处理多少个 token。

```
一步 iteration 的 token 构成:

  ┌────────────────────────────────────────────────────┐
  │                max_num_batched_tokens               │
  │                                                    │
  │  [decode tok][decode tok]...[decode tok]            │
  │  ├──── running 请求, 每个 1 token ────┤             │
  │                                                    │
  │  [====== prefill chunk tokens ======]              │
  │  ├──── 新请求的 prefill tokens ──────┤             │
  │                                                    │
  │  decode tokens + prefill tokens                    │
  │  <= max_num_batched_tokens                         │
  └────────────────────────────────────────────────────┘
```

主要约束 prefill：decode 每请求只 1 token，256 个请求也就 256 token；但一个 prefill 可能几千甚至几万 token。启用 chunked prefill 时，此参数决定每步 prefill chunk 的大小上限。vLLM 通常默认设为 max_model_len 或 8192。

### 调优方法论

```
1. 默认值起步: max_num_seqs=256, max_num_batched_tokens=8192
2. 准备 benchmark: 用真实输入/输出长度分布或 ShareGPT 数据集
3. 逐步调整 max_num_seqs: 32 → 64 → 128 → 256 → 512
   观察: TPOT P99 超 SLA? 出现 preemption?
   目标: TPOT P99 刚好在 SLA 内的最大值
4. 如果 TTFT 高但 TPOT 正常 → 调大 max_num_batched_tokens
   如果 TPOT 有毛刺 → 启用 chunked prefill
5. 长时间负载测试 (30min+) 验证稳定性
```

**DevOps 类比**：和调 K8s resource requests/limits 同理——requests 设太低→过度调度→OOMKill；limits 设太高→资源浪费。方法论都是：保守值起步 → 压测 → 逐步调大到瓶颈 → 回退到安全值 → 长期验证。

---

<a id="s09"></a>

## 09 · 不同引擎的 Batching 策略对比

```
┌──────────────────────┬────────────┬────────────┬────────────────┐
│ Feature              │ vLLM       │ SGLang     │ TensorRT-LLM   │
├──────────────────────┼────────────┼────────────┼────────────────┤
│ Continuous Batching  │ Yes        │ Yes        │ Yes            │
│ Chunked Prefill      │ Yes        │ Yes        │ Yes            │
│ PD Disaggregation    │ Exp.       │ Exp.       │ Via Triton     │
│ Prefix Caching       │ Yes (APC)  │ Yes (Radix)│ Yes            │
│ Preemption           │ Swap/Recomp│ Swap       │ Limited        │
│ Default max_num_seqs │ 256        │ varies     │ varies         │
│ 开源/易用             │ 开源/高     │ 开源/高     │ 部分开源/中     │
└──────────────────────┴────────────┴────────────┴────────────────┘
```

SGLang 的 RadixAttention 值得一提：用 Radix Tree 管理 KV Cache 前缀缓存，和 batching 调度有密切关系：

```
场景: 多轮对话, 每轮带上完整历史

传统方式:
  Turn 1: [system prompt + user msg 1]                       → prefill 全部
  Turn 2: [system prompt + user msg 1 + reply 1 + user msg 2] → 重新 prefill 全部

RadixAttention:
  Turn 1: [system prompt + user msg 1]          → prefill 全部, 缓存 KV
  Turn 2: [cache hit!][reply 1 + user msg 2]    → 只 prefill 新增部分

效果: TTFT 大幅降低, GPU 利用率更高
```

SGLang 的调度器需要额外管理一个全局 KV Cache 缓存树，调度复杂度更高但收益也更大。

```
引擎选择决策树:
├─ NVIDIA GPU + 最大灵活性 → vLLM（社区最活跃）
├─ NVIDIA GPU + 极致性能   → TensorRT-LLM（需编译模型）
├─ 多轮对话/prefix 共享多  → SGLang（RadixAttention 命中率高）
├─ 国产 GPU               → vLLM 适配分支
└─ 边缘/CPU/Apple         → llama.cpp / Ollama
```

---

<a id="s10"></a>

## 10 · 和推理部署的连接

### Batching 与 SLA 的权衡

```
TPOT (ms)
▲
│                                 x  (SLA 违约区)
│                            x
│ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ x ─ ─ ─ ← SLA: P99 < 50ms
│                   x
│                x
│             x
│          x
│       x
│    x
│ x
└─────────────────────────────▶ 并发请求数
  1  8  16  32  64 128 256 512

保守区(1-16):   TPOT 极低, GPU 浪费, 成本高
甜蜜点(32-128): TPOT 可控, 吞吐高
过载区(256+):   吞吐微增, TPOT 飙升, preemption 频繁
```

### 监控关键指标

```
vllm:num_requests_running      # 实际 batch size → 应稳定在 max_num_seqs 附近
vllm:num_requests_waiting      # 等待队列 → 持续 >0 说明吞吐不足
vllm:num_preemptions_total     # 抢占次数 → 应接近 0
vllm:gpu_cache_usage_perc      # KV Cache 使用率 → 60-85% 正常, >95% 危险

判断标准:
  KV Cache <30%  → max_num_seqs 可以调高
  KV Cache >95%  → preemption 频繁, 降低 max_num_seqs 或加 GPU
  Batch size 剧烈波动 → 请求不均或 preemption 导致不稳定
```

### 常见部署错误

```
错误 1: max_num_seqs 太低
  现象: GPU Util 低, waiting 队列长  → 调大 max_num_seqs

错误 2: max_num_seqs 太高
  现象: preemption 频繁, TPOT 不稳  → 降低 max_num_seqs

错误 3: 长 prompt 没开 chunked prefill
  现象: TPOT P99 远高于 P50 (10x+)  → --enable-chunked-prefill

错误 4: 用 static batching 框架当推理引擎
  现象: 吞吐只有预期 1/3            → 换用 vLLM / SGLang / TensorRT-LLM
```

### 生产推荐配置

```bash
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3-8B-Instruct \
    --tensor-parallel-size 1 \
    --max-num-seqs 128 \                  # 根据压测调整
    --max-num-batched-tokens 8192 \       # 通常不需要改
    --enable-chunked-prefill \            # 长 prompt 必开
    --gpu-memory-utilization 0.9 \        # 留 10% 给 CUDA context
    --disable-log-requests                # 生产减少日志开销

# 上线检查清单:
# [ ] TPOT P99 在 SLA 内?
# [ ] KV Cache 使用率 60-85%?
# [ ] Preemption 接近 0?
# [ ] waiting 队列不持续积压?
```

---

<a id="s11"></a>

## 11 · 本章小结

1. **Batching 是吞吐基础**：读一次权重服务多个请求，利用率从 5% 提到 50-90%。
2. **Static Batching 不适合 LLM**：输出长度不一致 → 短请求等长请求 → 浪费严重。
3. **Continuous Batching 是标配**：每步调度，完成即走，新请求即进，吞吐提升 2-5x。
4. **调度器每步五步逻辑**：检查完成 → 检查显存 → 抢占 → 接纳新请求 → 组装 batch。
5. **Prefill/Decode 混合执行**：decode 搭 prefill 的"便车"，整体利用率更高。
6. **Chunked Prefill 消除毛刺**：长 prompt 分块和 decode 交替，TPOT P99 稳定。
7. **PD 分离是进化方向**：各 GPU 各司其职，但 KV Cache 传输（跨节点需 [RDMA](../DevOps/网络/RDMA与RoCEv2.md)）是代价。
8. **参数调优核心**：逐步调大 max_num_seqs 到 TPOT P99 触及 [SLA](../DevOps/可观测性/SLO与PromQL深度.md)，用监控验证。

```
关键概念速记:
Static Batching:     凑一批 → 等最慢的 → 全部返回 → 下一批
Continuous Batching: 每步调度 → 完成即走 → 新请求即进 → GPU 满载
Chunked Prefill:     长 prompt 分块, 保护 decode TPOT
PD 分离:             Prefill GPU + Decode GPU 各司其职
max_num_seqs:        并发请求上限 → 利用率 vs KV Cache 压力
Preemption:          KV Cache 不够 → 暂停低优先级 → 类似 Pod Eviction
```

```
知识链路:
20.03 (推理链路)   → prefill/decode 两阶段   → 本章: 如何高效调度这两种操作
20.04 (GPU 架构)   → compute/memory bound   → 本章: 解释了为什么 batching 有效
20.07 (PagedAttention) → KV Cache 按 block 管理 → 本章: 调度器如何做资源管理和抢占
```

---

[← 上一篇 · vLLM 与 PagedAttention](Day07-PagedAttention与vLLM.md) · [本单元目录](../CATALOG.md#unit-20) · [下一篇 · 多卡推理与并行策略 →](Day09-多卡推理与并行策略.md)
