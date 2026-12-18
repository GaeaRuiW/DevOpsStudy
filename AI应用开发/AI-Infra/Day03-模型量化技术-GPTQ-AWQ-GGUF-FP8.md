# GPTQ、AWQ、GGUF 与 FP8 部署

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [22 AI 基础设施与平台设计](../../CATALOG.md#unit-22) · 第 03 课

> **学习目标**　如何检查量化方案、模型格式和运行后端的兼容性？

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · 量化基础](#s01)
- [02 · GPTQ: 基于 Hessian 矩阵的层级量化](#s02)
- [03 · AWQ: 激活感知权重量化](#s03)
- [04 · GGUF: llama.cpp 生态的量化格式](#s04)
- [05 · FP8: Hopper/Blackwell 原生量化](#s05)
- [06 · 其他量化方法](#s06)
- [07 · 知识蒸馏 (Knowledge Distillation)](#s07)
- [08 · 四大量化范式对比](#s08)
- [09 · 量化选择决策树](#s09)
- [10 · 实战代码](#s10)
- [11 · 知识图谱](#s11)

</details>

<a id="s01"></a>

## 01 · 量化基础

### 什么是量化

> 量化 (Quantization) = 将模型参数从高精度 (FP32) 映射到低精度 (INT8/INT4),
> 用更少的 bit 表示权重，换取更小显存占用和更快推理速度。

```
FP32 (32bit) → FP16/BF16 (16bit) → FP8 (8bit) → INT8 (8bit) → INT4 (4bit)
 全精度          半精度             新一代        经典量化       激进量化
```

以 Llama-3.1-70B 为例:

| 精度  | 每参数字节 | 模型大小  | 所需 GPU (80GB)       |
|------|----------|---------|----------------------|
| FP16 | 2 bytes  | ~140 GB | 2 × A100             |
| FP8  | 1 byte   | ~70 GB  | 1 × H100             |
| INT4 | 0.5 byte | ~35 GB  | 1 × A100 / 1 × 4090  |

### 为什么需要量化

```
┌──────────────┬──────────────┬──────────────┐
│  内存节省     │  推理加速     │  成本降低     │
│ INT8=2x(vFP16)│ INT4+Marlin  │ 4×A100→1×A100│
│ INT4=4x(vFP16)│ 吞吐2-3x提升 │ 月省$15,000+ │
└──────────────┴──────────────┴──────────────┘
```

### 量化分类

**按时机**: PTQ (训练后量化) vs QAT (量化感知训练)

| 维度     | PTQ                 | QAT               |
|---------|---------------------|--------------------|
| 流程     | 训练完成后直接量化     | 训练中模拟量化误差    |
| 耗时     | 分钟~小时            | 天级                |
| 精度     | 略低                 | 最佳               |
| 代表     | GPTQ, AWQ, GGUF     | LLM-QAT            |
| 现状     | **大模型主流** ✓     | 成本太高，少用 ✗     |

**按对象**: Weight-only (仅权重, GPTQ/AWQ/GGUF) vs W+A (权重+激活, SmoothQuant/FP8)

### 数值格式图解

```
FP32 (32 bits):  ┌S┬─Exp(8)──┬──Mantissa(23)───┐  范围:±3.4×10^38
FP16 (16 bits):  ┌S┬─Exp(5)─┬─Mantissa(10)┐     范围:±65504
BF16 (16 bits):  ┌S┬─Exp(8)──┬─Man(7)─┐          范围:同FP32,精度低
FP8 E4M3 (8b):   ┌S┬Exp(4)┬Man(3)┐               范围:±448 (推理首选)
FP8 E5M2 (8b):   ┌S┬Exp(5)┬M(2)┐                 范围:±57344 (训练首选)
INT8 (8 bits):   ┌S┬──Value(7)──┐                 范围:-128~127
INT4 (4 bits):   ┌S┬Val(3)┐                       范围:-8~7, 仅16个值
```

> **BF16 vs FP16**: BF16 的 exponent=8bit 与 FP32 相同，动态范围大、训练更稳定，
> 但 mantissa=7bit 精度低于 FP16。大模型训练已默认用 BF16。

### 量化误差来源

```
┌──────────────────┬──────────────────────────┐
│  截断/舍入误差     │  离群值 (Outlier) 问题     │
│ 连续→离散必然有损   │ 少数极大值拉大量化区间       │
│ 解决: group quant  │ 正常值分辨率被严重压缩       │
│ (每128值一组scale) │ 解决: AWQ/SmoothQuant      │
└──────────────────┴──────────────────────────┘
```

> **核心难题**: Transformer 某些通道激活值比均值大 100 倍。
> GPTQ 用 Hessian 补偿，AWQ 用 per-channel scaling，SmoothQuant 平滑分布。

---

<a id="s02"></a>

## 02 · GPTQ: 基于 Hessian 矩阵的层级量化

> **论文**: Frantar et al., 2023 (IST Austria)
> **贡献**: 首次在合理时间内将 175B 模型量化到 3-4 bit

### 核心原理

```
目标: min ||WX - W_q X||²   (最小化量化前后输出差异)
  W=原始权重, W_q=量化后权重, X=校准数据激活值

Hessian 矩阵: H = 2·X·Xᵀ (激活值协方差矩阵)
  H⁻¹ 对角元素大 → 该权重对输出影响小 → 可优先量化
  H⁻¹ 对角元素小 → 该权重对输出影响大 → 需精细处理

OBQ→GPTQ 的效率优化:
  OBQ: 逐权重量化 + O(d³) Hessian更新 → 175B不可行
  GPTQ: 固定列顺序 + 每128列批量处理 + 延迟更新 → 数小时完成
```

### 量化流程

```
Step 1: 加载 FP16 模型
Step 2: 准备校准数据 (~128 samples, C4/WikiText2)
        → 前向传播收集每层输入激活 X
Step 3: 逐层量化
  ├─ 计算 H = 2·X·Xᵀ, 求 H⁻¹ (Cholesky分解)
  ├─ 按列量化: w_q[j] = round(w[j]/scale)*scale
  ├─ 计算误差 δ, 补偿到未量化列:
  │   w[j+1:] -= δ · H⁻¹[j,j+1:] / H⁻¹[j,j]
  └─ 每128列做 batch update
Step 4: 保存量化权重 + scale/zero_point
```

### Group Size

> group_size=128 (常用): 每 128 个权重共享一个 scale/zero_point，额外~6% 存储。
> 越小越精确，但存储开销越大。

### 优缺点

| 优势                 | 劣势                          |
|---------------------|------------------------------|
| 4-bit 精度可控        | 校准耗时 (70B约2-4小时)         |
| 生态兼容性好           | 被 AWQ 在精度和速度上超越        |
| vLLM/HuggingFace 支持 | 不支持 CPU 推理               |

### 代码示例

```python
from auto_gptq import AutoGPTQForCausalLM, BaseQuantizeConfig

model_name = "meta-llama/Llama-3.1-8B-Instruct"
quantize_config = BaseQuantizeConfig(
    bits=4, group_size=128, damp_percent=0.1, desc_act=False,
)
model = AutoGPTQForCausalLM.from_pretrained(model_name, quantize_config=quantize_config)

# 准备校准数据 (通常128条)
calib_data = [tokenizer(t, return_tensors="pt").input_ids for t in texts]
model.quantize(calib_data)  # 执行量化
model.save_quantized("llama-3.1-8b-gptq-int4")
```

---

<a id="s03"></a>

## 03 · AWQ: 激活感知权重量化

> **论文**: Lin et al., MIT (韩松团队), MLSys 2024 **Best Paper**
> **核心发现**: 约 1% 的 "显著通道" 决定模型精度，通过 per-channel scaling 保护它们

### 核心洞察

```
某层激活值分布:
  通道:   0    1    2    3    4    5   ... 767
  激活: 0.02 0.01 0.03 45.7 0.02 0.01 ... 0.04
                       ^^^^
                  显著通道! 幅度是其他通道的 1000x+

直接 INT4 量化 → 显著通道误差被激活值放大 1000x → 输出崩溃!

AWQ 解法 (per-channel scaling):
  w_q = round(w·s / Δ')   s = 基于激活值计算的缩放因子
  显著通道: s>1 → 放大权重 → 量化粒度更细 → 误差小
  普通通道: s<1 → 缩小权重 → 误差略大 (但无影响)
  推理时: output = (w_q/s) @ x → 数学等价, 全部 INT4, 硬件友好
```

> 为什么不直接保留 FP16？混合精度 (FP16+INT4) 硬件难优化。
> AWQ 的 scaling 保持全部 INT4，对推理引擎更友好。

### AWQ vs GPTQ

| 维度        | GPTQ              | AWQ               |
|------------|--------------------|--------------------|
| 理论基础    | Hessian 二阶信息     | 激活值显著性分析      |
| 校准方式    | 需反向传播式补偿      | 仅需前向传播          |
| 校准时间    | 2-4 小时 (70B)      | 10-20 分钟 (70B)    |
| 精度(MMLU)  | -1~3%              | -0.5~1%            |
| 推理kernel  | 通用 CUDA           | Marlin 专用 ✓       |
| 2026 生态   | 逐渐被取代           | GPU INT4 首选       |

### AWQ 量化实战

```python
from awq import AutoAWQForCausalLM
from transformers import AutoTokenizer

model = AutoAWQForCausalLM.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")

quant_config = {"zero_point": True, "q_group_size": 128, "w_bit": 4}
model.quantize(tokenizer, quant_config=quant_config)  # ~10-15分钟
model.save_quantized("llama-3.1-8b-awq")
# 量化完成! ~4.5 GB (原始 ~16 GB)
```

### AWQ + vLLM 部署

```python
from vllm import LLM, SamplingParams

llm = LLM(model="llama-3.1-8b-awq", quantization="awq",
          dtype="half", max_model_len=8192)
outputs = llm.generate(["请解释什么是量化技术"],
                       SamplingParams(temperature=0.7, max_tokens=512))
```

### Marlin Kernel

> Marlin = 专为 INT4 Weight-only 量化设计的高性能 CUDA kernel (IST Austria)

```
传统: INT4权重 → 解量化为FP16 → FP16矩阵乘 (解量化成瓶颈)
Marlin: INT4权重 → 融合解量化+矩阵乘 在 Tensor Core 上完成
  → 避免中间 FP16 物化, 近理想 4x 加速 (memory-bound 场景)

A100 Llama-70B batch=1:
  FP16:           ~30 tok/s
  AWQ+通用kernel:  ~55 tok/s (1.8x)
  AWQ+Marlin:     ~90 tok/s (3.0x)   ← vLLM 默认使用
```

---

<a id="s04"></a>

## 04 · GGUF: llama.cpp 生态的量化格式

> GGUF = GPT-Generated Unified Format, llama.cpp 定义的模型格式。
> 专为 **CPU 和边缘设备推理** 设计，是本地大模型的事实标准。

```
优势: 单文件格式 | 全平台 (CPU/Apple/NVIDIA/AMD) | 灵活量化 Q2-Q8
      部分 GPU Offload | 生态: Ollama, LM Studio, Jan, GPT4All
```

### K-Quant 量化系统

```
命名: Q{N}_K_{S/M/L}
  Q{N} = 名义bit数    _K = 混合精度策略
  _S = 激进压缩 (attention层也低bit)
  _M = 平衡策略 (attention层稍高bit)    ← 推荐
  _L = 保守策略 (更多层保持高bit)

原理: 不同层对量化敏感度不同, attention层(Q/K投影)更敏感
      → 敏感层用高精度, 非敏感层用低精度, 总体接近名义值
```

### 量化级别选择

| 级别       | 大小(7B) | PPL变化     | 推荐场景                |
|-----------|---------|------------|------------------------|
| Q2_K      | ~2.7 GB | +2.0~3.0   | 极限压缩，质量差，仅实验    |
| Q3_K_M    | ~3.3 GB | +1.0~1.5   | 内存极度受限              |
| Q4_K_S    | ~3.9 GB | +0.3~0.6   | 性价比良好               |
| **Q4_K_M** | **~4.1 GB** | **+0.2~0.4** | **最佳性价比，推荐默认** |
| Q5_K_M    | ~4.8 GB | +0.05~0.15 | 质量优先推荐             |
| Q6_K      | ~5.5 GB | +0.02~0.05 | 近无损                  |
| Q8_0      | ~7.2 GB | +0.01      | 几乎无损                 |

> **实践**: 一般用 Q4_K_M; 追求精度用 Q5_K_M; 永远别用 Q2_K。

### Importance Matrix (imatrix)

```bash
# 生成 imatrix (可选校准, 对低bit有明显提升)
./llama-imatrix -m model-f16.gguf -f calibration.txt -o imatrix.dat
# 使用 imatrix 量化
./llama-quantize --imatrix imatrix.dat model-f16.gguf model-Q4_K_M.gguf Q4_K_M
```

### GGUF 实战

```bash
# === 方案 A: llama.cpp 手动量化 ===
cd llama.cpp
python convert_hf_to_gguf.py ../Llama-3.1-8B-Instruct \
    --outfile model-f16.gguf --outtype f16
./llama-quantize model-f16.gguf model-Q4_K_M.gguf Q4_K_M
./llama-cli -m model-Q4_K_M.gguf -p "什么是量化" -n 256

# === 方案 B: Ollama (最简单) ===
ollama pull llama3.1:8b          # 默认 Q4_K_M
ollama run llama3.1:8b "什么是量化"

# 自定义 GGUF 模型
cat > Modelfile << 'EOF'
FROM ./model-Q4_K_M.gguf
PARAMETER temperature 0.7
PARAMETER num_ctx 8192
SYSTEM "你是一个有帮助的AI助手。"
EOF
ollama create my-llama -f Modelfile
```

### 硬件支持

```
┌──────────────┬──────────────────────────────┐
│ x86 CPU      │ AVX2 / AVX-512 / AMX         │
│ ARM CPU      │ NEON (手机/嵌入式)             │
│ Apple Silicon│ Metal (M1-M4) ← 本地最佳体验   │
│ NVIDIA GPU   │ CUDA (可部分/全部 offload)     │
│ AMD GPU      │ ROCm / Vulkan                │
│ Intel GPU    │ SYCL / Vulkan                │
└──────────────┴──────────────────────────────┘
```

---

<a id="s05"></a>

## 05 · FP8: Hopper/Blackwell 原生量化

> NVIDIA H100 Tensor Core 原生支持 FP8 计算。
> 与 INT8 不同，FP8 是**浮点数**，天然具有动态范围优势。
> 2025-2026 年已成为 H100/H200 部署的**默认选择**。

### 两种子格式

```
E4M3 (推理首选): ┌S┬Exp(4)┬Man(3)┐  范围±448, 精度更高
E5M2 (训练首选): ┌S┬Exp(5)┬Man(2)┐  范围±57344, 动态范围更大
```

### FP8 vs INT8

```
INT8 (均匀量化):  -128 ────── 0 ────── 127
  每级等间距, 对接近0的值分辨率低

FP8 (浮点量化):  -448 ─ -1 ─ -0.01 ─ 0 ─ 0.01 ─ 1 ─ 448
  接近0时密集, 远离0时稀疏
  → 天然适配神经网络权重/激活的正态分布!
  → 不需要复杂校准, 简单 per-tensor scaling 即可
```

### 核心优势

| 特性         | 详情                                    |
|-------------|----------------------------------------|
| 硬件原生     | H100 Tensor Core 直接计算, 无额外开销      |
| 近无损       | MMLU 下降仅 ~0.1%, PPL 增加 < 0.05       |
| 2x 内存节省  | vs FP16 模型大小减半                      |
| 1.4-1.8x 加速| vs FP16 推理吞吐显著提升                  |
| 零校准       | 无需校准数据, per-tensor dynamic scaling   |
| 部署极简     | vLLM 加一个参数: `--quantization fp8`      |

### FP8 部署实战

```python
from vllm import LLM, SamplingParams

# 方式 1: 动态 FP8 (启动时自动转换)
llm = LLM(model="meta-llama/Llama-3.1-70B-Instruct",
          quantization="fp8", tensor_parallel_size=2)

# 方式 2: 预量化模型 (推荐, 启动更快)
llm = LLM(model="neuralmagic/Meta-Llama-3.1-70B-Instruct-FP8",
          tensor_parallel_size=1, max_model_len=8192)
```

```bash
# 命令行部署
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --quantization fp8 --tensor-parallel-size 2 --port 8000
```

### NVFP4: Blackwell 下一代

> Blackwell (B200) 引入 NVFP4: 4-bit 浮点, 结合 FP8 浮点优势与 INT4 极致压缩。
> `┌S┬Exp(2)┬Man(1)┐` → 4x 内存节省 vs FP16, 2026 年早期采用阶段。

---

<a id="s06"></a>

## 06 · 其他量化方法

### SmoothQuant: W8A8

> Xiao et al., ICML 2023 (韩松团队)。将激活中的离群值 "平滑" 到权重中。

```
Y = (X/s) @ (W·s)   s = per-channel smooth factor
X/s: 缩小激活离群通道 → 激活变"平滑"  |  W·s: 放大对应权重 → 仍好量化
结果: 权重和激活都能安全量化到 INT8 → GPU INT8 Tensor Core 硬件加速
```

### HQQ: 零校准量化

```
Half-Quadratic Quantization: 不需要任何校准数据, 纯数学优化
速度: GPTQ 70B ~4h → AWQ ~20min → HQQ ~5min (50x faster!)
精度: 接近 AWQ, 适合快速原型验证
```

### bitsandbytes NF4 (QLoRA 基础)

```python
from transformers import BitsAndBytesConfig
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",         # NormalFloat: 按正态分布分位数设置量化级别
    bnb_4bit_compute_dtype="bfloat16",
    bnb_4bit_use_double_quant=True,    # 对 scale 也量化, 进一步省内存
)
# 主要用于微调 (QLoRA), 不太用于推理部署
```

### EXL2: ExLlama v2

> Per-layer variable bit width, 总 bpw 可为任意小数 (如 3.5, 4.25)。
> 敏感层 6-bit, 非敏感层 2-bit。针对**单用户低延迟**极致优化。
> 适用: 个人本地使用; 不适用: 多并发在线服务。

---

<a id="s07"></a>

## 07 · 知识蒸馏 (Knowledge Distillation)

> 知识蒸馏是模型压缩的三大核心技术之一 (蒸馏 / 量化 / 剪枝)。
> 核心思想: 用大模型 (Teacher) 的 "暗知识" 训练小模型 (Student), 让小模型以更少参数达到接近大模型的效果。

### 核心原理

#### Teacher-Student 范式

```
┌─────────────────────────────────────────────────────────┐
│                   Knowledge Distillation                │
│                                                         │
│   ┌─────────────┐         Soft Labels          ┌──────────────┐
│   │   Teacher    │  ──── (softmax / T) ────▶   │   Student     │
│   │  (大模型)    │                              │  (小模型)     │
│   │  GPT-4 等    │         Hard Labels          │  7B / 14B 等  │
│   └─────────────┘  ──── (ground truth) ────▶   └──────────────┘
│                                                         │
│   损失函数 = α × L_soft + (1 - α) × L_hard             │
└─────────────────────────────────────────────────────────┘
```

#### Soft Labels 与温度调节

**温度 softmax** 公式:

```
              exp(z_i / T)
q_i = ──────────────────────
        Σ_j exp(z_j / T)
```

- `z_i`: 模型输出的 logits
- `T`: 温度参数 (Temperature)
  - `T = 1`: 标准 softmax
  - `T > 1`: 分布更平滑, 暴露更多 **暗知识 (dark knowledge)** — 类别间的相似度信息
  - `T → ∞`: 趋近均匀分布
- **暗知识示例**: Teacher 预测 "猫" 时, softmax 输出 [猫=0.9, 豹=0.05, 狗=0.04, 车=0.01]
  → "猫与豹比猫与车更相似" 就是暗知识, 这在 hard label [1,0,0,0] 中完全丢失

#### 蒸馏损失函数

```
L = α × T² × KL(softmax(z_teacher / T) ‖ softmax(z_student / T))
  + (1 - α) × CrossEntropy(y_true, softmax(z_student))
```

- `α`: 软硬损失平衡系数, 通常 `α ∈ [0.5, 0.9]`
- `T²`: 梯度补偿因子 (因为温度 T 会缩小梯度, 需要 T² 补偿)
- **KL 散度**: 衡量 Student 软分布与 Teacher 软分布的差异
- **交叉熵**: 保证 Student 仍然学习正确标签

### 蒸馏策略对比

| 策略 | 核心思想 | 模仿对象 | 代表工作 | 适用场景 |
|------|---------|---------|---------|---------|
| **Response-based** | 模仿输出层 | Teacher 的 soft logits | Hinton 2015 原始 KD | 分类任务, 通用 |
| **Feature-based** | 模仿中间层 | 隐藏层特征 / Attention Map | FitNets, TinyBERT | 深层模型, 需结构对齐 |
| **Relation-based** | 模仿样本间关系 | 样本对的相似度矩阵 | RKD, CRD | 表示学习, 检索任务 |

#### Response-based (输出层模仿)

- 最经典, 最简单: 只需 Teacher 的输出 logits
- 适用于 LLM: 用 Teacher 生成的 token 概率分布训练 Student
- 缺点: 丢失中间层信息

#### Feature-based (中间层模仿, FitNets)

- Student 的中间隐藏层去模仿 Teacher 的中间层
- 需要 **映射层 (projection)**: 因为 Teacher 和 Student 的隐藏维度不同
- TinyBERT: 同时蒸馏 Attention 矩阵 + FFN 输出 + Embedding

#### Relation-based (样本间关系模仿)

- 不直接模仿单个输出, 而是模仿 **样本之间的关系结构**
- 例: Teacher 空间中 "猫-狗" 距离 < "猫-车" 距离 → Student 也要保持这个关系
- 对比学习 (Contrastive Representation Distillation, CRD) 是代表方法

### LLM 蒸馏实践

#### 典型案例

| 项目 | Teacher | Student | 关键技术 | 效果 |
|------|---------|---------|---------|------|
| **DeepSeek-R1-Distill** | DeepSeek-R1 (671B MoE) | Qwen-7B/14B/32B, Llama-8B/70B | Response-based + CoT 蒸馏 | 32B 版本接近 GPT-4o 推理能力 |
| **Phi-4-mini** (微软) | GPT-4 系列 | 3.8B Phi-4-mini | 合成数据 + 输出蒸馏 | 3.8B 超越 7B 级别模型 |
| **Orca 2** (微软) | GPT-4 | 13B Llama-2 | 推理过程蒸馏 (explanation tuning) | 推理能力显著超越同等规模模型 |
| **Gemma** (Google) | Gemini | 2B / 7B Gemma | 多阶段蒸馏 | 2B 模型在多项 benchmark 领先 |

#### DeepSeek-R1 蒸馏详解

```
DeepSeek-R1 (671B MoE Teacher)
    │
    ├── 生成大量 <think>...</think> 推理链数据 (约 80 万条)
    │
    ├── R1-Distill-Qwen-7B    (学习推理链 + 最终答案)
    ├── R1-Distill-Qwen-14B
    ├── R1-Distill-Qwen-32B   ← 性能最强, AIME 2024 达到 72.6%
    ├── R1-Distill-Llama-8B
    └── R1-Distill-Llama-70B
```

- **蒸馏方式**: 不是传统 logits 蒸馏, 而是用 Teacher 生成的 **CoT (Chain-of-Thought) 数据** 做 SFT
- **关键洞察**: 蒸馏推理过程 (reasoning process) 比蒸馏最终答案更有效

#### 蒸馏 vs 量化: 互补关系

```
大模型 (671B FP16)
    │
    ├── 1. 先蒸馏 → 小模型 (32B FP16)     ← 减少参数量
    │       │
    │       └── 2. 再量化 → 小模型 (32B INT4)  ← 减少每参数比特
    │               │
    │               └── 最终: ~16GB 内存, 可单卡部署 ✓
    │
    └── 直接量化 → 大模型 (671B INT4) → 仍需 ~84GB, 需多卡
```

- **蒸馏**: 减少参数数量 (671B → 32B), 需要训练, 精度损失可控
- **量化**: 减少每参数比特 (16bit → 4bit), 无需训练 (PTQ), 精度损失小
- **最佳实践**: 蒸馏 + 量化组合使用, 达到最大压缩比

### 代码示例: 使用 Hugging Face 实现知识蒸馏

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from transformers import AutoModelForSequenceClassification, AutoTokenizer, Trainer, TrainingArguments

class DistillationTrainer(Trainer):
    """自定义 Trainer, 实现知识蒸馏损失"""

    def __init__(self, teacher_model=None, temperature=4.0, alpha=0.7, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.teacher_model = teacher_model
        self.temperature = temperature      # 温度 T: 越高分布越平滑
        self.alpha = alpha                  # 软损失权重

        # Teacher 不需要梯度
        self.teacher_model.eval()
        for param in self.teacher_model.parameters():
            param.requires_grad = False

    def compute_loss(self, model, inputs, return_outputs=False, **kwargs):
        # Student 前向传播
        outputs_student = model(**inputs)
        student_logits = outputs_student.logits
        labels = inputs.get("labels")

        # Teacher 前向传播 (no grad)
        with torch.no_grad():
            outputs_teacher = self.teacher_model(**inputs)
            teacher_logits = outputs_teacher.logits

        # === 蒸馏损失计算 ===
        # 1. 软损失: KL 散度 (Teacher soft ‖ Student soft)
        soft_loss = F.kl_div(
            F.log_softmax(student_logits / self.temperature, dim=-1),
            F.softmax(teacher_logits / self.temperature, dim=-1),
            reduction="batchmean"
        ) * (self.temperature ** 2)    # T² 梯度补偿

        # 2. 硬损失: 交叉熵 (Ground Truth)
        hard_loss = F.cross_entropy(student_logits, labels)

        # 3. 总损失 = α × soft + (1-α) × hard
        loss = self.alpha * soft_loss + (1 - self.alpha) * hard_loss

        return (loss, outputs_student) if return_outputs else loss

# ==================== 使用示例 ====================
# 加载 Teacher 和 Student 模型
teacher_model = AutoModelForSequenceClassification.from_pretrained("bert-large-uncased")
student_model = AutoModelForSequenceClassification.from_pretrained("bert-tiny")
tokenizer = AutoTokenizer.from_pretrained("bert-tiny")

# 训练参数
training_args = TrainingArguments(
    output_dir="./distilled_model",
    num_train_epochs=5,
    per_device_train_batch_size=32,
    learning_rate=5e-5,
    warmup_ratio=0.1,
    fp16=True,
)

# 启动蒸馏训练
trainer = DistillationTrainer(
    teacher_model=teacher_model,
    temperature=4.0,        # 推荐 T=2~6
    alpha=0.7,              # 推荐 α=0.5~0.9
    model=student_model,
    args=training_args,
    train_dataset=train_dataset,    # 你的训练数据集
    tokenizer=tokenizer,
)
trainer.train()
```

### 蒸馏 vs 量化 vs 剪枝 综合对比

| 维度 | 知识蒸馏 (Distillation) | 量化 (Quantization) | 剪枝 (Pruning) |
|------|----------------------|--------------------|--------------------|
| **压缩率** | 2-10x (参数量减少) | 2-4x (比特减少) | 1.5-5x (稀疏化) |
| **精度损失** | 低-中 | 低 | 中 |
| **训练成本** | 高 (需要完整训练) | 低 (PTQ) / 中 (QAT) | 中 (迭代剪枝) |
| **推理加速** | 高 (模型更小) | 中-高 (硬件支持) | 中 (需稀疏硬件) |
| **是否改变架构** | 是 (新架构) | 否 (同架构) | 部分 (通道剪枝) |
| **需要训练数据** | 是 (大量) | 少量校准集 / 无 | 少量 |
| **硬件要求** | 训练需大算力 | 推理需量化支持 | 推理需稀疏支持 |
| **组合使用** | 蒸馏 → 量化 ✓ | 可独立使用 | 剪枝 → 量化 ✓ |
| **典型代表** | DeepSeek-R1-Distill, Phi-4 | GPTQ, AWQ, GGUF | SparseGPT, Wanda |

> **蒸馏** (减少参数量) → **剪枝** (去掉冗余连接) → **量化** (降低比特宽度), 层层叠加压缩。

---

<a id="s08"></a>

## 08 · 四大量化范式对比

### 综合对比

| 维度       | GPTQ          | AWQ           | GGUF          | FP8 E4M3      |
|-----------|---------------|---------------|---------------|---------------|
| 精度       | INT4          | INT4          | Q2~Q8 可选     | FP8           |
| 校准       | 需要 (慢)      | 需要 (快)      | 可选 (imatrix) | 不需要         |
| 校准时间    | 2-4 小时       | 10-20 分钟     | 5-30 分钟      | 0 (即时)       |
| 硬件       | NVIDIA GPU     | NVIDIA GPU     | CPU/全平台      | H100/H200/B200 |
| 推理引擎   | vLLM, HF       | vLLM (Marlin)  | llama.cpp, Ollama | vLLM, TRT-LLM |
| 内存节省   | ~4x vs FP16    | ~4x vs FP16    | ~2-6x (看Q)    | ~2x vs FP16    |
| 精度损失   | 1-3% MMLU      | ~0.5-1% MMLU   | 看 Q level     | ~0.1% MMLU     |
| 适用场景   | GPU 服务器      | GPU 生产推荐 ✓  | 本地/边缘 ✓     | H100+默认 ✓    |

### 性能参考 (Llama-3.1-70B)

```
方案                 内存     吞吐(tok/s)   MMLU    推荐
FP16 (baseline):    ~140GB    ~800         78.5%     -
GPTQ INT4:          ~35GB     ~1500        76.2%     ✗
AWQ INT4+Marlin:    ~35GB     ~2200        77.4%   ✓(A100)
FP8 (H100):         ~70GB     ~2800        78.3%   ✓(H100)
GGUF Q4_K_M (CPU):  ~37GB     ~15          76.8%   ✓(CPU)
```

---

<a id="s09"></a>

## 09 · 量化选择决策树

```
你的硬件是什么?
├── H100 / H200 / B200
│   └── ✅ FP8 via vLLM  (默认最优, 近无损, 部署最简)
├── A100 / L40S / RTX 4090
│   └── ✅ AWQ INT4 via vLLM + Marlin  (生产推荐)
├── 较旧 NVIDIA GPU (T4/3090)
│   └── ✅ GPTQ INT4 或 AWQ INT4  (兼容性优先)
├── MacBook (Apple Silicon M1-M4)
│   └── ✅ GGUF Q4_K_M via Ollama  (本地体验最佳)
├── CPU 服务器 (无 GPU)
│   └── ✅ GGUF Q4_K_M~Q5_K_M via llama.cpp
└── 消费级 GPU (8-16GB VRAM)
    └── ✅ GGUF + GPU offload 或 AWQ 小模型 (≤8B)
```

```
你的场景是什么?
├── 生产在线服务 (高并发)  → FP8(H100) 或 AWQ+Marlin(A100)
├── 离线批处理            → AWQ/FP8 + vLLM (高吞吐优先)
├── 本地开发/测试          → GGUF Q4_K_M + Ollama
├── 边缘/嵌入式           → GGUF Q3_K_M ~ Q4_K_S
└── 微调 (QLoRA)          → bitsandbytes NF4
```

---

<a id="s10"></a>

## 10 · 实战代码

### 完整流程: HuggingFace → AWQ → vLLM 部署

```python
"""完整实战: 原始模型 → AWQ 量化 → vLLM 部署"""
from awq import AutoAWQForCausalLM
from transformers import AutoTokenizer
from vllm import LLM, SamplingParams

# === Phase 1: 量化 ===
MODEL_ID = "meta-llama/Llama-3.1-8B-Instruct"
model = AutoAWQForCausalLM.from_pretrained(MODEL_ID, safetensors=True)
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)

quant_config = {"zero_point": True, "q_group_size": 128, "w_bit": 4}
model.quantize(tokenizer, quant_config=quant_config)
model.save_quantized("llama-3.1-8b-awq")
tokenizer.save_pretrained("llama-3.1-8b-awq")

# === Phase 2: vLLM 部署 ===
llm = LLM(model="llama-3.1-8b-awq", quantization="awq",
          dtype="half", max_model_len=4096)

prompts = ["什么是模型量化?", "比较AWQ和GPTQ", "FP8适合什么场景?"]
outputs = llm.generate(prompts, SamplingParams(temperature=0.7, max_tokens=256))
for o in outputs:
    print(f"问: {o.prompt}\n答: {o.outputs[0].text}\n{'─'*40}")
```

### Benchmark 对比脚本

```python
"""量化模型性能对比: 内存/速度/质量"""
import time, torch
from vllm import LLM, SamplingParams

def benchmark(model_path, quantization=None, n=50):
    torch.cuda.reset_peak_memory_stats()
    llm = LLM(model=model_path, quantization=quantization, max_model_len=2048)
    mem_gb = torch.cuda.max_memory_allocated() / 1e9

    prompts = [f"解释概念{i}" for i in range(n)]
    params = SamplingParams(temperature=0.0, max_tokens=128)

    start = time.time()
    outputs = llm.generate(prompts, params)
    elapsed = time.time() - start

    tokens = sum(len(o.outputs[0].token_ids) for o in outputs)
    print(f"[{quantization or 'FP16'}] 内存:{mem_gb:.1f}GB | "
          f"吞吐:{tokens/elapsed:.0f}tok/s | 延迟:{elapsed/n*1000:.0f}ms")

benchmark("meta-llama/Llama-3.1-8B-Instruct")           # FP16 基线
benchmark("path/to/llama-3.1-8b-awq", "awq")            # AWQ INT4
benchmark("meta-llama/Llama-3.1-8B-Instruct", "fp8")    # FP8
```

---

<a id="s11"></a>

## 11 · 知识图谱

```
                     ┌──────────────────────┐
                     │   LLM 量化技术全景     │
                     └──────────┬───────────┘
           ┌───────────────────┼───────────────────┐
    ┌──────▼──────┐    ┌──────▼──────┐    ┌───────▼──────┐
    │   基础概念    │    │   量化方法    │    │   工程实践     │
    └──────┬──────┘    └──────┬──────┘    └───────┬──────┘
     ┌─────┴─────┐    ┌──────┴───────┐    ┌──────┴──────┐
  数值格式   量化分类  Weight-only  W+A   推理引擎   部署工具
  FP32/16   PTQ/QAT  GPTQ AWQ GGUF  FP8    vLLM   Ollama
  BF16/FP8          SmoothQuant     TRT-LLM  LM Studio

  核心关系:
  离群值问题 → AWQ(保护显著通道) / SmoothQuant(平滑) / GPTQ(Hessian补偿)
  硬件演进:  Ampere(A100,INT8) → Hopper(H100,FP8) → Blackwell(B200,FP4)
  精度排序:  FP8 > AWQ ≈ Q6K > GPTQ > Q4KM > Q2K
  生态链:    HF模型 → 量化工具(AWQ/GPTQ/llama.cpp) → 引擎(vLLM) → API

  ┌────────────────────────────────────────────────┐
  │  2026 最佳实践总结:                              │
  │  数据中心 → FP8  |  GPU服务器 → AWQ  |  本地 → GGUF │
  └────────────────────────────────────────────────┘
```

---

> **22.03 小结**: 量化是大模型从实验室走向生产的关键技术。
> 掌握 **FP8 (数据中心) + AWQ (GPU 服务器) + GGUF (本地设备)** 三大方案，
> 可覆盖 95% 的部署场景。

---

[← 上一篇 · vLLM、SGLang 与 TensorRT-LLM 选型](Day02-推理引擎对比-vLLM-SGLang-TensorRT-LLM.md) · [本单元目录](../../CATALOG.md#unit-22) · [下一篇 · KV Cache 复用与推理加速 →](Day04-KV-Cache优化与推理加速.md)
