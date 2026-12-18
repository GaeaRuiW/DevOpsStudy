# vLLM、SGLang 与 TensorRT-LLM 选型

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [22 AI 基础设施与平台设计](../../CATALOG.md#unit-22) · 第 02 课

> **学习目标**　按硬件、模型和工作负载选择待测试的推理引擎。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 推理引擎为什么重要](#s01)
- [02 · vLLM 深度解析](#s02)
- [03 · SGLang 深度解析](#s03)
- [04 · TensorRT-LLM 深度解析](#s04)
- [05 · 三引擎全面对比](#s05)
- [06 · 性能基准测试](#s06)
- [07 · 生产部署最佳实践](#s07)
- [08 · 其他引擎简介](#s08)
- [09 · 知识图谱](#s09)

</details>

<a id="s01"></a>

## 01 · 推理引擎为什么重要

### 从 HuggingFace Transformers 到专用推理引擎

```python
# 原始 HuggingFace 推理 - 生产环境中绝对不要这么做
from transformers import AutoModelForCausalLM, AutoTokenizer
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")
inputs = tokenizer("你好", return_tensors="pt").to("cuda")
outputs = model.generate(**inputs, max_new_tokens=256)
# 问题: 无批处理、无 KV Cache 复用、无内存优化、单请求串行
```

以 Llama 3.1 8B 在单张 H100 上为例:

| 指标 | HuggingFace | vLLM/SGLang | 差距 |
|------|-------------|-------------|------|
| 吞吐量 (tokens/s) | ~120 | ~4,800 | ~40x |
| 首 token 延迟 (ms) | ~280 | ~35 | ~8x |
| 并发请求 | 1 (串行) | 256+ | - |
| GPU 显存利用率 | ~45% | ~92% | ~2x |

> **核心结论**: 专用推理引擎相比原始 Transformers, 吞吐量可提升 10-100x, 延迟降低 5-10x。这不是优化, 而是**架构层面的根本差异**。

### 推理引擎的核心职责

```
┌─────────────┐  ┌─────────────┐  ┌─────────────────┐
│ 请求调度      │  │ 内存管理      │  │ 批处理策略        │
│ - 优先级队列  │  │ - KV Cache   │  │ - Continuous Batch│
│ - 抢占策略    │  │ - 分页管理    │  │ - Iteration-level │
└─────────────┘  └─────────────┘  └─────────────────┘
┌─────────────┐  ┌─────────────┐  ┌─────────────────┐
│ 模型优化      │  │ 量化加速      │  │ 分布式推理        │
│ - 算子融合    │  │ - FP8/FP4    │  │ - Tensor Parallel │
│ - CUDA Graph │  │ - AWQ/GPTQ   │  │ - Pipeline Parallel│
└─────────────┘  └─────────────┘  └─────────────────┘
```

### KV Cache: 推理性能的核心瓶颈

```
自回归解码: 每一步都需要之前所有 token 的 K,V 值
  Step 1: "今" → Attention(Q₁, K₁, V₁) → "天"
  Step n: "很" → Attention(Qₙ, [K₁..Kₙ], [V₁..Vₙ]) → "好"
```

**KV Cache 显存占用** (Llama 3.1 70B, FP16):

```
每 token KV = 2 × 80层 × 8头 × 128维 × 2字节 = 320 KB
4096 token 序列 = 320KB × 4096 = 1.28 GB
32 并发请求 = 1.28GB × 32 = 40.96 GB ← 比模型权重还大!
```

> **关键洞察**: KV Cache 内存管理直接决定推理引擎能同时处理多少请求, 这就是 PagedAttention 和 RadixAttention 的核心价值。

---

<a id="s02"></a>

## 02 · vLLM 深度解析

### 项目背景

- **来源**: UC Berkeley Sky Computing Lab (Ion Stoica 团队), 2023 年 6 月
- **GitHub Stars**: 50K+ (截至 2025 年, LLM 推理最活跃的开源项目)
- **核心理念**: 将操作系统虚拟内存分页思想应用到 KV Cache 管理

### PagedAttention 核心原理

#### 传统 KV Cache 的问题

```
GPU 显存布局 (连续分配):
┌──────────────────────────────────────────────────────┐
│ [Request A: 2048 tokens] [  碎片  ] [Req B: 512]     │
│ ████████████████████████  ░░░░░░░  ████████          │
│                           ↑ 无法利用                  │
│ 问题: 预分配最大长度→内部碎片(~50%), 连续空间不够→外部碎片│
└──────────────────────────────────────────────────────┘
```

#### PagedAttention 的解决方案

```
物理块 (Physical Blocks) - GPU 显存中固定大小 (16 tokens/block):
┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
│ PB-0 │ PB-1 │ PB-2 │ PB-3 │ PB-4 │ PB-5 │ PB-6 │ PB-7 │
└──┬───┴──┬───┴──┬───┴──┬───┴──┬───┴──┬───┴──┬───┴──────┘

页表映射 (物理块不需要连续):
  Request A (50 tokens): [LB-0]→PB-0, [LB-1]→PB-3, [LB-2]→PB-5, [LB-3]→PB-7
  Request B (30 tokens): [LB-0]→PB-1, [LB-1]→PB-4
  空闲块: PB-2, PB-6 → 可立即分配给新请求
```

```python
# PagedAttention 核心数据结构 (简化)
class BlockSpaceManager:
    """全局块空间管理器 - 类似操作系统的物理内存管理"""
    def __init__(self, num_blocks: int, block_size: int = 16):
        self.block_size = block_size
        self.free_blocks = list(range(num_blocks))
        self.block_tables: Dict[int, Dict[int, int]] = {}  # req_id → {逻辑块→物理块}

    def allocate_block(self) -> int:
        if not self.free_blocks:
            raise MemoryError("No free blocks - need to preempt")
        return self.free_blocks.pop()

    def free_request(self, request_id: int):
        for phys_block in self.block_tables[request_id].values():
            self.free_blocks.append(phys_block)
        del self.block_tables[request_id]
```

| 管理方式 | 内存利用率 | 浪费来源 |
|---------|-----------|---------|
| 预分配最大长度 | ~20% | 大量内部碎片 |
| 连续动态分配 | ~50% | 外部+内部碎片 |
| **PagedAttention** | **~92%** | 仅最后块部分填充 |

> **核心洞察**: PagedAttention 将 KV Cache 从连续分配变成分页管理, 几乎消除所有内存浪费, 同样显存可处理 2-4x 更多并发请求。

### Continuous Batching (持续批处理)

```
Static Batching (一批必须全部完成):
  Req A: [████████████████████████████] 200 tokens
  Req B: [████████░░░░░░░░░░░░░░░░░░░] 60 tokens → 等 A (GPU 空转)

Continuous Batching (迭代级调度, 随时加入/移除):
  Req A: [████████████████████████████] 200 tokens
  Req B: [████████]                     60 tokens → 完成
  Req D:          [██████████████████]  新请求立即加入!
  GPU 利用率: Static ~55% → Continuous ~95%
```

### Prefix Caching (前缀缓存)

```
100 个请求共享 system prompt (500 tokens):
  无前缀缓存: 100 × 500 = 50,000 tokens 的 KV 存储
  有前缀缓存: 1 × 500 = 500 tokens (copy-on-write), 节省 99%
```

### vLLM 启动与使用

```python
from vllm import LLM, SamplingParams

llm = LLM(
    model="meta-llama/Llama-3.1-8B-Instruct",
    tensor_parallel_size=2,
    gpu_memory_utilization=0.9,
    max_model_len=8192,
    enable_prefix_caching=True,
)
sampling_params = SamplingParams(temperature=0.7, top_p=0.9, max_tokens=1024)
outputs = llm.generate(["请解释 Transformer 架构", "对比 TCP 和 UDP"], sampling_params)
```

```bash
# OpenAI 兼容服务器
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --host 0.0.0.0 --port 8000 \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.9 \
  --enable-prefix-caching \
  --api-key your-secret-key
```

```python
# 客户端调用 - 与 OpenAI SDK 完全兼容
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="your-secret-key")
response = client.chat.completions.create(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[{"role": "user", "content": "解释 KV Cache 的工作原理"}],
    temperature=0.7, max_tokens=1024, stream=True,
)
for chunk in response:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

### vLLM 关键参数调优

| 参数 | 默认值 | 推荐值 | 说明 |
|------|--------|--------|------|
| `gpu_memory_utilization` | 0.9 | 0.85-0.95 | GPU 显存利用比例 |
| `max_model_len` | 模型最大 | 按需设置 | 降低可提升并发 |
| `tensor_parallel_size` | 1 | GPU 数量 | 必须整除 num_heads |
| `enforce_eager` | False | 调试时 True | 禁用 CUDA Graph |
| `quantization` | None | awq/gptq/fp8 | 降低显存占用 |
| `max_num_seqs` | 256 | 64-512 | 最大并发序列数 |
| `enable_chunked_prefill` | True | True | 降低长 prompt 首 token 延迟 |
| `enable_prefix_caching` | False | True (多轮) | 多轮/RAG 场景必开 |
| `kv_cache_dtype` | auto | fp8 (H100) | KV Cache 量化, 减少 ~50% 显存 |

> **实践建议**: 先用默认参数跑基准, 根据瓶颈 (显存不足 vs 计算不足) 针对性优化。

---

<a id="s03"></a>

## 03 · SGLang 深度解析

### 项目背景

- **来源**: LMSYS 团队 (Stanford/UC Berkeley/CMU, Lianmin Zheng 等), 2024 年
- **GitHub Stars**: 20K+ (增长最快的推理引擎)
- **核心理念**: 专为复杂 LLM 程序 (multi-turn, agent, RAG) 设计的高效运行时
- **命名**: SGLang = Structured Generation Language

### RadixAttention 核心原理

SGLang 使用 **Radix Tree** (基数树) 全局索引和管理所有请求的 KV Cache:

```
3 个请求:
  Req A: "你是一个有用的助手。请解释什么是机器学习"
  Req B: "你是一个有用的助手。请解释什么是深度学习"
  Req C: "你是一个有用的助手。今天天气怎么样"

Radix Tree 自动构建:
                    Root
                     │
            "你是一个有用的助手。"    ← 共享前缀, KV Cache 只算一次
              /              \
     "请解释什么是"          "今天天气怎么样" (Req C)
        /        \
   "机器学习"  "深度学习"
   (Req A)     (Req B)

复用效果: 总计算量比独立计算减少 ~60%
```

#### RadixAttention vs PagedAttention 核心区别

```
PagedAttention (vLLM):
  关注点: 单个请求的 KV Cache 内存管理 (分页, 消除碎片)
  前缀复用: 需手动 enable_prefix_caching, hash-based 精确匹配

RadixAttention (SGLang):
  关注点: 多请求间的 KV Cache 全局共享和复用
  前缀复用: 自动, tree-based 最长前缀匹配, LRU 淘汰冷数据
```

#### 典型场景优势

```
多轮对话: 每轮自动复用之前所有轮次的 KV Cache (10 轮比 vLLM 无缓存快 3-5x)
RAG: 自动在 Radix Tree 中管理不同粒度的前缀复用
Agent: 每步复用之前所有步骤的 KV Cache
```

### Structured Generation (结构化生成)

```python
import sglang as sgl

@sgl.function
def extract_info(s, text):
    s += sgl.system("你是一个信息提取助手, 用 JSON 格式输出。")
    s += sgl.user(f"从以下文本提取姓名、年龄、职业:\n{text}")
    s += sgl.assistant(sgl.gen("result", max_tokens=256,
        regex=r'\{"name": "[^"]+", "age": \d+, "occupation": "[^"]+"\}'))
```

基于**压缩有限状态机 (Compressed FSM)**: 预计算确定性 token 序列, 跳过固定部分 (如 JSON 的 `{"name": "`), 只在分支点做约束采样, 大幅减少开销。

### SGLang 启动与使用

```bash
pip install "sglang[all]"

python -m sglang.launch_server \
  --model-path meta-llama/Llama-3.1-8B-Instruct \
  --host 0.0.0.0 --port 30000 \
  --tp 2 --mem-fraction-static 0.88 \
  --chunked-prefill-size 8192 --enable-torch-compile
```

```python
# OpenAI 兼容接口
from openai import OpenAI
client = OpenAI(base_url="http://localhost:30000/v1", api_key="None")
response = client.chat.completions.create(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[{"role": "user", "content": "什么是 RadixAttention？"}],
    temperature=0.7, max_tokens=512,
)

# 原生 API
import requests
response = requests.post("http://localhost:30000/generate",
    json={"text": "什么是 RadixAttention？",
          "sampling_params": {"temperature": 0.7, "max_new_tokens": 512}})
```

### SGLang 关键参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--tp` / `--dp` | 1 / 1 | Tensor Parallel / Data Parallel |
| `--mem-fraction-static` | 0.88 | KV Cache 显存比例 |
| `--schedule-policy` | lpm | lpm (最长前缀匹配) / fcfs (先来先服务) |
| `--enable-torch-compile` | False | torch.compile 优化 |
| `--quantization` | None | awq / gptq / fp8 |

> **实践建议**: 默认 `lpm` 调度自动优先复用前缀, 多轮/RAG 场景效果显著。纯独立请求可切换 `fcfs`。

---

<a id="s04"></a>

## 04 · TensorRT-LLM 深度解析

### 项目背景

- **来源**: NVIDIA 官方 TensorRT 团队
- **定位**: 在 NVIDIA GPU 上榨取**极致推理性能**
- **核心理念**: 编译时优化, 将模型编译为高度优化的 CUDA 引擎

### Engine-centric 工作流

```
TensorRT-LLM (编译型):
  模型权重 ──► TRT-LLM Build (算子融合/内存规划/CUDA Graph) ──► .engine 文件 ──► Runtime
               耗时 10-60 分钟 (一次性离线)

vLLM/SGLang (解释型):
  模型权重 ──► 直接加载 + JIT 优化 ──► 直接推理 (启动 1-5 分钟)
```

### 核心优化技术

#### 算子融合 (Kernel Fusion)

```
未优化: Input → LayerNorm → Q_Proj → K_Proj → V_Proj → Attention (5 次 kernel launch)
优化后: Input → [FusedQKV_LayerNorm] → [FusedAttention] (2 次, 减少 launch overhead)
实测: 算子融合可带来 20-40% 性能提升
```

#### CUDA Graph

```
普通模式: CPU [准备]→[launch]→[等待]→[准备]→[launch] (反复 CPU-GPU 同步)
Graph 模式: 录制一次, 后续 replay → GPU 无间隙连续执行 kernel
优势: 消除 kernel launch overhead | 局限: shape 变化需重新录制
```

#### FP8/FP4 原生支持

| 格式 | 位宽 | H100 峰值算力 | 相对 FP16 加速 |
|------|------|--------------|---------------|
| FP16/BF16 | 16 bit | 990 TFLOPS | 1x |
| FP8 | 8 bit | 1,979 TFLOPS | ~2x |
| FP4* | 4 bit | 3,958 TFLOPS | ~4x (Blackwell) |

### 构建和部署

```bash
# 步骤 1: 转换权重
python convert_checkpoint.py \
  --model_dir ./Llama-3.1-8B-Instruct \
  --output_dir ./trt_ckpt/llama-8b-tp2 \
  --dtype float16 --tp_size 2

# 步骤 2: 构建引擎 (耗时 10-30 分钟)
trtllm-build \
  --checkpoint_dir ./trt_ckpt/llama-8b-tp2 \
  --output_dir ./trt_engines/llama-8b-tp2 \
  --gemm_plugin float16 \
  --gpt_attention_plugin float16 \
  --max_batch_size 64 --max_input_len 4096 --max_seq_len 8192 \
  --tp_size 2 --workers 2
```

```python
# 推理
import tensorrt_llm
from tensorrt_llm.runtime import ModelRunner

runner = ModelRunner.from_dir("./trt_engines/llama-8b-tp2",
                              rank=tensorrt_llm.mpi_rank())
outputs = runner.generate(["什么是大语言模型？"], max_new_tokens=512,
                          temperature=0.7, top_p=0.9)
```

```bash
# 与 Triton Inference Server 集成部署
docker run --gpus all --rm -p 8000:8000 -p 8001:8001 \
  -v ./model_repo:/models -v ./trt_engines:/engines \
  nvcr.io/nvidia/tritonserver:24.12-trtllm-python-py3 \
  tritonserver --model-repository=/models
```

### 优缺点总结

**优点**: 性能最强 (高并发), FP8/FP4 原生支持, NVIDIA 生态深度集成, Expert Parallel 对 MoE 最优
**缺点**: 学习曲线陡峭, 构建时间长, 仅 NVIDIA GPU, 新模型支持慢, 编译后黑盒难调试

> **实践建议**: 适合"模型已定型、追求极致性能"的生产部署。频繁迭代选 vLLM/SGLang。

---

<a id="s05"></a>

## 05 · 三引擎全面对比

### 核心特性对比表

| 维度 | vLLM | SGLang | TensorRT-LLM |
|------|------|--------|---------------|
| **核心技术** | PagedAttention | RadixAttention | CUDA Graph + Kernel Fusion |
| **易用性** | ★★★★★ | ★★★★ | ★★★ |
| **峰值性能** | ★★★★ | ★★★★ | ★★★★★ |
| **前缀缓存** | 手动启用 (hash) | 自动 (Radix Tree) | 支持 |
| **结构化输出** | 支持 (Outlines) | 最强 (压缩 FSM) | 支持 |
| **硬件支持** | NVIDIA, AMD, TPU | NVIDIA, AMD | 仅 NVIDIA |
| **量化支持** | AWQ, GPTQ, FP8 | AWQ, GPTQ, FP8 | FP8, FP4, INT4, INT8 |
| **社区活跃度** | 最高 (50K+) | 快速增长 (20K+) | NVIDIA 维护 |
| **API 兼容** | OpenAI 兼容 | OpenAI 兼容 | 自有 API + Triton |
| **启动速度** | 1-3 分钟 | 1-3 分钟 | 构建 10-60 分钟 |
| **MoE 支持** | ✅ | ✅ | ✅ (Expert Parallel) |
| **LoRA 在线切换** | ✅ | ✅ | ❌ |
| **推荐场景** | 通用生产部署 | Agent/RAG/多轮 | 极致性能/大规模 |

### 架构差异图解

```
vLLM:         [API/OpenAI] → [Scheduler] → [PagedAttention] → [Worker/GPU]
SGLang:       [API+DSL]    → [Radix Sched] → [RadixAttention] → [Worker/GPU]
TensorRT-LLM: [Triton]     → [Batch Mgr]  → [TRT Engine编译] → [CUDA Graph]
```

---

<a id="s06"></a>

## 06 · 性能基准测试

### 测试环境

```
硬件: NVIDIA H100 80GB SXM | 数据集: ShareGPT
指标: Throughput (tokens/s), TTFT (首token延迟), ITL (token间延迟)
```

### Llama 3.1 8B on 单张 H100

```
吞吐量 (output tokens/s) vs 并发数:

tokens/s
5000 │                                         ╱ TRT-LLM
4000 │                              ╱╱╱╱╱╱╱╱╱╱
     │                     ╱╱╱╱╱╱╱╱       ····· SGLang
3000 │             ╱╱╱╱╱╱╱╱      ·····
     │       ╱╱╱╱╱╱       ····· -------- vLLM
2000 │  ╱╱╱╱╱      ·····----
     │╱╱      ····----
1000 │   ···----
     └──────────────────────────────────────────
       1    4   8  16  32  64  128  256  并发数
```

### 不同场景最佳引擎选择

| 场景 | 推荐引擎 | 原因 |
|------|----------|------|
| 低并发 (1-8) | SGLang | 延迟最低, RadixAttention 优势 |
| 中并发 (16-64) | vLLM/SGLang | 二者接近, vLLM 更稳定 |
| 高并发 (128+) | TRT-LLM | CUDA Graph 优势明显 |
| 前缀密集 (RAG/多轮) | SGLang | RadixAttention 自动复用 |
| 结构化输出 (JSON) | SGLang | 压缩 FSM 最高效 |
| 多硬件 (AMD/TPU) | vLLM | 硬件支持最广 |
| 大规模生产 (100+ GPU) | TRT-LLM | NVIDIA 生态深度集成 |

### Qwen 2.5 72B on 4xH100 (TP=4)

| 指标 | vLLM | SGLang | TRT-LLM |
|------|------|--------|---------|
| 吞吐量 (tokens/s, 并发64) | ~2,800 | ~2,900 | ~3,400 |
| TTFT P50 / P95 (ms) | ~85 / ~210 | ~78 / ~185 | ~70 / ~160 |
| ITL P50 / P95 (ms) | ~18 / ~45 | ~17 / ~40 | ~14 / ~32 |

> **关键发现**: 大模型上 TRT-LLM 编译优化优势更明显 (15-20% 领先), SGLang 在前缀密集场景仍领先, vLLM 最易上手。

---

<a id="s07"></a>

## 07 · 生产部署最佳实践

### Docker 部署

```bash
# vLLM
docker run --gpus all -v ~/.cache/huggingface:/root/.cache/huggingface \
  -p 8000:8000 --ipc=host vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.1-8B-Instruct \
  --tensor-parallel-size 2 --enable-prefix-caching

# SGLang
docker run --gpus all -v ~/.cache/huggingface:/root/.cache/huggingface \
  -p 30000:30000 --ipc=host lmsysorg/sglang:latest \
  python -m sglang.launch_server \
  --model-path meta-llama/Llama-3.1-8B-Instruct --tp 2

# TensorRT-LLM (先构建引擎, 再部署)
docker run --gpus all -v ./engines:/engines -p 8000:8000 \
  nvcr.io/nvidia/tritonserver:24.12-trtllm-python-py3 \
  tritonserver --model-repository=/engines
```

### 引擎选择决策树

```
                   开始选择推理引擎
                        │
                ┌───────┴────────┐
                │ 仅 NVIDIA GPU? │
                └───┬────────┬───┘
                   否        是
                    │         │
                 vLLM    ┌───┴────────────┐
               (最广泛)  │ 需要极致性能?    │
                        └──┬──────────┬──┘
                          否          是
                           │           │
                   ┌───────┴──┐  ┌────┴───────────┐
                   │前缀密集?  │  │能接受构建时间?  │
                   └──┬────┬──┘  └──┬──────────┬──┘
                    是    否       是          否
                     │     │       │           │
                  SGLang  vLLM  TRT-LLM      vLLM
```

### 关键监控指标

```python
MONITORING_METRICS = {
    # GPU 层面
    "gpu_utilization":       {"正常": "70-95%", "告警": "<50% 或 >98%"},
    "gpu_memory_used":       {"正常": "80-95%", "告警": ">98% (OOM 风险)"},
    # 引擎层面
    "kv_cache_usage":        {"正常": "40-80%", "告警": ">90% (拒绝/抢占)"},
    "queue_depth":           {"正常": "0-10",   "告警": ">50 (需扩容)"},
    # 延迟层面
    "ttft_p95":              {"正常": "<500ms", "告警": ">2s"},
    "itl_p95":               {"正常": "<50ms",  "告警": ">100ms (卡顿)"},
    # 吞吐量
    "throughput_tokens/s":   {"正常": "对比基准", "告警": "<基准 70%"},
}
```

```bash
# vLLM/SGLang 都暴露 Prometheus 端点
curl http://localhost:8000/metrics
# vllm:gpu_cache_usage_perc 0.75
# vllm:num_requests_running 32
# vllm:avg_generation_throughput_toks_per_s 3800
```

### Autoscaling 策略

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: llm-inference-hpa
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: vllm-server }
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Pods
      pods:
        metric: { name: kv_cache_usage_percent }
        target: { type: AverageValue, averageValue: "75" }
    - type: Pods
      pods:
        metric: { name: queue_depth }
        target: { type: AverageValue, averageValue: "20" }
  behavior:
    scaleUp:   { stabilizationWindowSeconds: 60,  policies: [{type: Pods, value: 2, periodSeconds: 120}] }
    scaleDown: { stabilizationWindowSeconds: 300, policies: [{type: Pods, value: 1, periodSeconds: 300}] }
```

> **实践建议**: LLM Pod 启动需 1-5 分钟加载模型, 设置较长稳定窗口并预留 buffer 容量。

---

<a id="s08"></a>

## 08 · 其他引擎简介

### Triton Inference Server

NVIDIA 官方多模型多框架统一推理服务。支持 TRT-LLM / vLLM / PyTorch / ONNX 等多种 Backend, 提供模型管理、Ensemble、A/B 测试。适合同时部署 LLM + Embedding + Reranker 的企业场景。

### NVIDIA Dynamo

2025 年开源的分布式推理编排框架。核心能力: **Prefill-Decode Disaggregation (PD 分离)** — Prefill Worker 配高算力 (compute-bound), Decode Worker 配大显存 (memory-bound), 独立扩缩容最大化资源利用率。还支持 KV Cache 跨节点迁移和智能路由。

### llm-d

Red Hat + NVIDIA 联合的 Kubernetes-native 推理编排。通过 K8s CRD 声明模型, 与 KServe 集成, 支持 prefix-aware routing (根据前缀相似度路由到特定 Pod 最大化缓存命中)。

### LMDeploy

上海 AI Lab (InternLM 团队) 开源。TurboMind 引擎基于 FasterTransformer 优化, 对 InternLM/InternVL 支持最好, 支持华为昇腾硬件。

---

<a id="s09"></a>

## 09 · 知识图谱

```
                      ┌─────────────────────┐
                      │  LLM 推理引擎         │
                      └──────────┬──────────┘
            ┌────────────────────┼────────────────────┐
            ▼                    ▼                    ▼
   ┌────────────────┐  ┌────────────────┐  ┌─────────────────┐
   │     vLLM        │  │    SGLang       │  │  TensorRT-LLM   │
   │  UC Berkeley    │  │  LMSYS Team     │  │  NVIDIA          │
   └───────┬────────┘  └───────┬────────┘  └───────┬─────────┘
   ┌───────┴────────┐  ┌──────┴─────────┐  ┌──────┴──────────┐
   │ PagedAttention  │  │ RadixAttention  │  │ CUDA Graph      │
   │ 虚拟内存分页    │  │ 基数树前缀匹配  │  │ 算子融合         │
   │ Copy-on-Write  │  │ 压缩 FSM       │  │ FP8/FP4 量化    │
   └────────────────┘  └────────────────┘  └─────────────────┘

  共同基础: Continuous Batching | FlashAttention | Tensor Parallel | 量化
  生态系统: Triton Server | NVIDIA Dynamo | llm-d | LMDeploy | KServe
```

---

> **22.02 总结**: vLLM 以 PagedAttention 解决 KV Cache 内存管理, 最通用; SGLang 以 RadixAttention 实现自动前缀复用, Agent/RAG/多轮最优; TensorRT-LLM 编译时优化实现极致性能, 适合大规模部署。选择引擎不追求"最好", 而是**最适合你的场景**。

---

[← 上一篇 · 大模型推理服务架构](Day01-LLM推理基础与服务架构.md) · [本单元目录](../../CATALOG.md#unit-22) · [下一篇 · GPTQ、AWQ、GGUF 与 FP8 部署 →](Day03-模型量化技术-GPTQ-AWQ-GGUF-FP8.md)
