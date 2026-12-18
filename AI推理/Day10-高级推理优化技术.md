# FlashAttention、前缀缓存与投机解码

[首页](../README.md) / [课程目录](../CATALOG.md) / [20 大模型推理原理](../CATALOG.md#unit-20) · 第 10 课

> **学习目标**　按计算、访存和解码步骤区分各项优化的收益。

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 本章定位](#s01)
- [02 · FlashAttention —— 让注意力计算不再是显存瓶颈](#s02)
- [03 · Speculative Decoding —— 用小模型加速大模型](#s03)
- [04 · Prefix Caching 与 RadixAttention](#s04)
- [05 · MoE 推理特殊性](#s05)
- [06 · Structured Output（结构化输出）](#s06)
- [07 · KV Cache 压缩与优化](#s07)
- [08 · 引擎选型：vLLM vs SGLang vs TensorRT-LLM](#s08)
- [09 · 优化技术总结：什么时候用什么](#s09)
- [10 · 本章小结](#s10)

</details>

<a id="s01"></a>

## 01 · 本章定位

第二周收官。前四天从 KV Cache 管理走到多 GPU 并行，把推理引擎骨架拆了个遍。
今天把"引擎帮你做了、但你最好知道为什么"的高级优化技术串起来。

三个关键认知：

1. **不是所有优化都需要你动手** —— 引擎默认已开启大部分
2. **理解它们帮你**：选引擎、调参数
3. **优化的本质是资源交换** —— 计算换显存、延迟换吞吐、质量换速度

```
+---------------------------------------------------------------+
|                    高级推理优化全景图                            |
+---------------------------------------------------------------+
|  计算优化          显存优化           解码加速                   |
|  FlashAttention    KV Cache 压缩     Speculative Decoding      |
|  FA2 / FA3         Sliding Window    Structured Output         |
|                    StreamingLLM      Prefix Caching            |
|  架构特化                            引擎选型                   |
|  MoE 推理                            vLLM / SGLang / TRT-LLM   |
+---------------------------------------------------------------+
```

---

<a id="s02"></a>

## 02 · FlashAttention —— 让注意力计算不再是显存瓶颈

### 问题：标准注意力的显存灾难

标准实现会在 HBM（显存）中创建完整的 N x N 注意力矩阵：

```
4K 上下文:   4096 x 4096 = 16M 元素 x 2B = 32 MB/头/层    -- 可接受
128K 上下文: 128K x 128K = 16.4B 元素 x 2B = 32 GB/头/层   -- 直接爆显存
```

上下文翻倍，显存翻四倍 —— 经典 O(N^2) 问题。
DevOps 类比：把所有日志一次性加载到内存再分析，量大了直接 OOM。

### 核心思路：分块计算 + SRAM

回忆 20.04 的 GPU 存储层次：

```
+------------------+
|   SRAM/共享内存   |   每个 SM 约 192KB，带宽 ~19 TB/s
+------------------+
|   HBM (显存)     |   全局 80GB(A100)，带宽 ~2 TB/s
+------------------+
SRAM 比 HBM 快 ~10x，但容量小 400,000x
```

FlashAttention 的洞察：**别在 HBM 生成完整 N x N 矩阵，改在 SRAM 里分块计算**。

```
标准注意力 IO 路径（3 轮 HBM 读写）：
  Q,K,V(HBM) -> 计算 -> S=QK^T(HBM) -> 计算 -> softmax(HBM) -> 计算 -> O(HBM)

FlashAttention IO 路径（1 轮 HBM 读写）：
  Q,K,V(HBM) --分块读入--> SRAM 内完成 QK^T/softmax/PV --写回--> O(HBM)
```

分块（Tiling）的具体过程：

```
完整的注意力矩阵（不实际生成）：
+--+--+--+--+--+--+--+--+
|  |  |  |  |  |  |  |  |   Q 的不同行
+--+--+--+--+--+--+--+--+
|  |  |  |  |  |  |  |  |
+--+--+--+--+--+--+--+--+
   K 的不同列

FlashAttention 一次只算一个小块（Tile）：
+--+--+--+--+--+--+--+--+
|##|  |  |  |  |  |  |  |  <-- 先算这块，在 SRAM 中
+--+--+--+--+--+--+--+--+
|  |  |  |  |  |  |  |  |
+--+--+--+--+--+--+--+--+

+--+--+--+--+--+--+--+--+
|ok|##|  |  |  |  |  |  |  <-- 再算这块，累加到结果中
+--+--+--+--+--+--+--+--+
|  |  |  |  |  |  |  |  |
+--+--+--+--+--+--+--+--+

每个小块大小选择让它刚好放进 SRAM
```

关键技巧：softmax 需要看全局数据（算最大值和求和），
FlashAttention 用 **Online Softmax** 巧妙支持分块计算 ——
每处理一块就更新当前的最大值和求和，最后得到正确结果。

### 效果与演进

```
                  标准注意力    FlashAttention
显存(注意力部分)   O(N^2)        O(N)
速度               1x            2-4x
关键点：FLOPs 没变，是 IO 少了 -- IO-Aware 优化
```

DevOps 类比：瓶颈不是 CPU 而是频繁读 Redis，做本地缓存减少网络 IO。

```
FA1 (2022): 分块 + Online Softmax，快 2-4x
FA2 (2023): 更好的 warp 级并行，再快 ~2x
FA3 (2024): H100 FP8 + 异步计算/搬运重叠
```

**部署影响**：vLLM、SGLang 默认使用，无需配置。正因 FlashAttention 才能跑 128K 上下文。

---

<a id="s03"></a>

## 03 · Speculative Decoding —— 用小模型加速大模型

### 问题：Decode 的低效

Decode 一次生成一个 token，串行执行，GPU 大量空闲（memory-bound）。

```
标准 Decode 时间线：
GPU: [算token1]--等--[算token2]--等--[算token3]--等--[算token4]
      ^^^^^^^^       ^^^^^^^^       ^^^^^^^^       ^^^^^^^^
      每次只算1个    GPU 大量空闲    串行瓶颈       效率低下
```

### 核心思路：猜测 + 验证

```
角色：Draft Model (1B, 快但不准) + Target Model (70B, 慢但准)

步骤 1: Draft 快速生成 K 个候选
  Draft(1B) --> "the" "cat" "sat" "on"     （快速，模型小）

步骤 2: Target 一次性验证全部 K 个（像 prefill 一样并行！）
  Target(70B) --> "the" 接受 / "cat" 接受 / "sat" 拒绝(应为"slept") / "on" 作废

步骤 3: 采纳匹配的 + 从拒绝处重采样
  输出: "the" "cat" "slept"   -- 一轮产出 3 个有效 token
```

**关键**：验证是并行的（候选序列当输入，和 prefill 一样），
验证 K 个 token 的成本约等于生成 1 个 token。

DevOps 类比：初级运维批量准备 5 个变更，高级运维一次审批，
前 3 个通过、第 4 个改、第 5 个废 —— 比逐个审批快得多。

### 加速效果

```
一轮耗时 = T_draft + T_verify
一轮产出 = alpha*K + 1 个 token（alpha=接受率，如 0.7）
实际加速：1.5x - 3x
```

### 使用条件

```
适合：延迟敏感 / 输出可预测（代码补全）/ 单请求场景
不适合：创意写作（接受率低）/ 高并发（GPU 已满载）/ 显存紧张
条件：Draft 和 Target 必须同 tokenizer
```

```bash
# vLLM 启用
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-3-70B \
  --speculative-model meta-llama/Llama-3-8B \
  --num-speculative-tokens 5       # 每轮猜 5 个，通常 3-7
```

---

<a id="s04"></a>

## 04 · Prefix Caching 与 RadixAttention

### Prefix Caching 回顾

多请求共享系统提示词 -> 缓存前缀 KV Cache 复用，省掉重复 prefill。

```
无缓存: 请求1 [系统提示2000tok]+[问题A] 完整 prefill
        请求2 [系统提示2000tok]+[问题B] 又完整 prefill  -- 重复！
有缓存: 请求2 [命中!]+[问题B]  只 prefill 问题B
```

### SGLang RadixAttention：更聪明的缓存

vLLM 做精确前缀匹配。SGLang 用 **Radix Tree（基数树）** 实现最长公共前缀匹配。

```
Radix Tree:
                   [root]
                  /      \
          [系统提示A]    [系统提示B]
          /    |    \
     [轮1a] [轮1b] [轮1c]       <-- 每个节点存 KV Cache 块
      /  \
  [轮2a] [轮2b]
```

多轮对话场景差距巨大：

```
第2轮输入: [系统提示]+[问题1]+[回答1]+[问题2]
  普通 Prefix Caching: 只命中 [系统提示]
  RadixAttention:      命中 [系统提示]+[问题1]+[回答1] 全部！
```

缓存淘汰用 LRU，和 Redis 的淘汰策略一模一样（参见 [内存管理](../DevOps/操作系统/内存管理.md)）。

### 何时有效

```
效果好: 长系统提示 / RAG 共享上下文 / 多轮对话 / 代码补全共享文件
效果差: 每请求前缀都不同 / 短提示 / 缓存命中率低
```

```bash
# vLLM: --enable-prefix-caching
# SGLang: 默认开启 RadixAttention
# 监控: 关注缓存命中率
```

---

<a id="s05"></a>

## 05 · MoE 推理特殊性

### MoE 架构要点

N 个 Expert 每层只激活 K 个（K << N）。总参数大，激活参数小。

```
Dense 模型: 输入 -> [全部参数参与计算] -> 输出
            参数量 = 计算量（成正比）

MoE 模型:   输入 -> [Router 路由] -> 只激活 K 个 Expert -> 输出

  +----------+
  |  Router  |  根据输入选择激活哪些 Expert
  +----+-----+
       |
  +----+----+----+----+----+----+----+----+
  | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 |
  +----+----+----+----+----+----+----+----+
    *              *
    激活           激活     其余不参与计算

  总参数 = 所有 Expert 之和（大）
  每 token 计算量 = K 个 Expert（小）
```

以 DeepSeek-V3（参见 [千卡AI训练集群调度](../DevOps/系统设计/千卡AI训练集群调度.md)）为例：

```
总参数 671B / 激活参数 37B / 256 Expert 激活 8 个
= 256 个专家团队全部待命，但每个问题只派 8 个干活
```

### 推理挑战

```
挑战 1 -- 显存: 全部 Expert 必须驻留显存
  671B FP16 ~1.3TB 显存，即使激活只有 37B
  类比: K8s 256 个微服务都要运行，即使每请求只调 8 个

挑战 2 -- 通信: Expert Parallel 产生 All-to-All
  GPU0:[E1,E2]  GPU1:[E3,E4]  GPU2:[E5,E6]  GPU3:[E7,E8]
  token_a 需要 E1+E4 -> 跨 GPU 搬运数据

挑战 3 -- 负载: 热门 Expert 导致 GPU 负载不均
  类比: K8s 某个 Pod 被打满，其他空闲
```

### 部署要点

```
MoE 部署决策 Q&A：

  Q: 显存够吗？
  A: GPU 数量由总参数决定，671B FP16 -> 至少 16x80GB GPU

  Q: 速度怎样？
  A: 推理速度由激活参数决定，37B 接近 40B 密集模型，
     比同等总参数的密集模型快得多

  Q: 用什么并行策略？
  A: TP(切非Expert) + EP(分Expert到不同GPU) + PP(切层)

引擎: vLLM / SGLang / TRT-LLM 均支持主流 MoE 模型
```

---

<a id="s06"></a>

## 06 · Structured Output（结构化输出）

### 问题

你要 JSON，模型给你自然语言或非法 JSON -> `json.loads()` 崩溃。
DevOps 场景：自动化流水线需要结构化数据，格式错了 pipeline 全废。

### 约束采样

```
每步解码时根据语法规则 mask 掉非法 token：

已输出: {"name":"张三","age":
合法 token: 数字(0-9)    非法: 字母、标点

原始概率:  "18"=0.4  "二"=0.2  "abc"=0.1  ","=0.15  "25"=0.1
mask 后:   "18"=0.8   X         X          X        "25"=0.2
-> 保证输出格式正确
```

### 引擎支持

```
vLLM:  --guided-decoding-backend outlines / lm-format-enforcer（可用但非最快）
SGLang: 原生支持，与 RadixAttention 深度集成（通常更快）
影响:  每步多几毫秒 CPU 语法检查，复杂 schema 开销更大
```

API 调用示例（OpenAI 兼容格式）：

```json
{
  "model": "llama-3-8b",
  "messages": [{"role": "user", "content": "提取用户信息"}],
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "user_info",
      "schema": {
        "type": "object",
        "properties": {
          "name": {"type": "string"},
          "age": {"type": "integer"}
        },
        "required": ["name", "age"]
      }
    }
  }
}
```

**部署建议**：需要严格 JSON 输出优先选 SGLang；应用层也做格式校验，双重保险。

---

<a id="s07"></a>

## 07 · KV Cache 压缩与优化

### 方案谱系

```
保守 <--------------------------------------------> 激进
FP8量化(20.05)  Sliding Window   Token Eviction   StreamingLLM
```

### Sliding Window Attention

只关注最近 W 个 token，KV Cache 大小固定为 W：

```
标准注意力：每个 token 关注所有之前的 token

  位置:  1  2  3  4  5  6  7  8  9  10  11  12
  token_12 关注: [1..11] 全部  -- KV Cache 无上限

Sliding Window (W=4)：只关注最近 W 个

  位置:  1  2  3  4  5  6  7  8  9  10  11  12
  token_12 关注: [9, 10, 11] -- KV Cache 固定为 W

  token 1-8 的 KV Cache 可以丢弃，节省大量显存
```

为什么还能工作？

```
  1. 注意力天然集中在附近 token（局部性原理）
  2. 信息通过层层传递，远处信息已被编码到中间 token
  3. 多层叠加后有效感受野远大于单层窗口

  Layer 1:  每 token 看 W=4096 邻居
  Layer 32: 理论感受野 32 x 4096 = 131072 tokens

  实际: Mistral-7B / Mixtral 使用 W=4096
```

### StreamingLLM

更激进：只保留 attention sink（前几个 token）+ 最近 token。

```
观察：第一个 token（attention sink）总获得很高注意力分数，
      即使内容不重要（可能只是 BOS token）。

策略：保留 sink tokens + 最近 tokens，丢弃中间

  完整 KV Cache:  [S1][S2][S3][t4][t5][t6][t7][t8][t9][t10][t11][t12]
                   ^^^^^^^^        丢弃                    ^^^^^^^^^^^
                  sink tokens     中间全丢弃              recent tokens

  StreamingLLM:   [S1][S2][S3]  +  [t10][t11][t12]
                  保留前 3 个      保留最近 3 个

  KV Cache 固定 = sink_size + recent_size -> 可处理无限长输入流
```

### 部署影响

```
Sliding Window: Mistral/Mixtral 自动启用，模型架构决定，无需配置
StreamingLLM:   研究阶段，适合超长流式输入，有信息丢失代价
Token Eviction: 学术活跃，工程落地少，未来可能成标配
```

---

<a id="s08"></a>

## 08 · 引擎选型：vLLM vs SGLang vs TensorRT-LLM

经过 20.06 到 20.10 的学习，你已理解推理引擎的所有核心模块。
现在做全面对比，帮你在实际项目中做选型（参见 [大模型推理平台](../DevOps/系统设计/大模型推理平台.md)）。

### 功能对比

```
+------------------+----------------+-----------------+------------------+
| 特性              | vLLM           | SGLang          | TensorRT-LLM     |
+------------------+----------------+-----------------+------------------+
| 核心优化          | PagedAttention | RadixAttention  | TensorRT 编译    |
| 结构化输出        | 好(outlines)   | 优秀(原生)      | 有限             |
| Prefix Caching   | 支持           | 支持(Radix更优) | 支持             |
| Speculative Dec. | 支持           | 支持            | 支持             |
| 多GPU (TP/PP)    | TP, PP         | TP              | TP, PP           |
| 量化              | AWQ,GPTQ,FP8  | AWQ,GPTQ,FP8   | INT8,INT4,FP8    |
| 部署难度          | 简单(pip)      | 简单(pip)       | 复杂(编译)       |
| OpenAI API       | 原生           | 原生            | 需 Triton 网关   |
| 社区              | 最大           | 快速增长        | NVIDIA 官方      |
| 最佳场景          | 通用服务       | Agent/多轮/前缀 | 单请求极致性能   |
+------------------+----------------+-----------------+------------------+
```

### 选型决策树

```
通用 LLM 服务             --> vLLM（稳定、文档全、坑少）
Agent/多轮/前缀复用率高   --> SGLang（RadixAttention 优势明显）
NVIDIA 硬件+极致延迟      --> TensorRT-LLM（编译优化最好）
国产 GPU/多硬件           --> 按硬件后端选择适配引擎
边缘/CPU/本地             --> llama.cpp（极致轻量）
不确定                    --> 从 vLLM 开始，遇瓶颈再换
```

### 性能特征

```
吞吐量:           TRT-LLM >= SGLang ~= vLLM（差距 10-20%）
TTFT:             TRT-LLM < SGLang(有缓存) < vLLM
前缀复用吞吐:     SGLang > vLLM > TRT-LLM
结构化输出速度:    SGLang > vLLM
部署上线速度:      vLLM ~= SGLang < TRT-LLM(需编译)
```

---

<a id="s09"></a>

## 09 · 优化技术总结：什么时候用什么

### 速查表

```
+---------------------+------------------------+----------------------------+
| 优化技术             | 解决的问题              | 何时启用                    |
+---------------------+------------------------+----------------------------+
| FlashAttention      | 注意力显存和速度        | 始终（引擎默认）            |
| 量化 (INT8/INT4)    | 模型太大放不进 GPU      | 显存紧张时                  |
| FP8 KV Cache        | KV Cache 占满显存       | H100+，长上下文             |
| Continuous Batching | GPU 利用率低            | 始终（引擎默认）            |
| Chunked Prefill     | 长 prefill 阻塞 decode  | 混合长短请求                |
| Prefix Caching      | 重复系统提示词          | 聊天/RAG                   |
| Speculative Decode  | TPOT 太高              | 延迟敏感，可接受显存开销    |
| Tensor Parallel     | 模型放不进单 GPU        | 大模型必须                  |
| Structured Output   | 需要合法 JSON           | API 有格式要求              |
| Sliding Window      | 长上下文显存爆炸        | 模型架构决定，自动生效      |
+---------------------+------------------------+----------------------------+
```

### 场景组合建议

```
场景 1: 通用聊天 (8B, 单GPU)
  默认: FlashAttention + Continuous Batching
  追加: Prefix Caching / FP8 KV Cache(H100)

场景 2: RAG 问答 (70B, 多GPU)
  默认: FlashAttention + Continuous Batching + Tensor Parallel
  追加: Prefix Caching + Chunked Prefill / 量化

场景 3: 代码补全 (低延迟)
  追加: Speculative Decoding(接受率高) + Prefix Caching

场景 4: API 服务 (需 JSON)
  追加: Structured Output
  推荐: SGLang（结构化输出更快）
```

---

<a id="s10"></a>

## 10 · 本章小结

### 第二周完成

```
20.06: KV Cache 与显存管理     -> 显存的主要消耗
20.07: PagedAttention 与 vLLM  -> 高效管理 KV Cache
20.08: Continuous Batching     -> 提高 GPU 吞吐
20.09: 多 GPU 并行             -> 突破单 GPU 限制
20.10: 高级优化技术            -> 引擎加速技巧 + 选型

问题 -> 方案 速查：
  显存不够 -> 量化 / PagedAttention / KV Cache 压缩
  速度不够 -> FlashAttention / Speculative Decoding
  吞吐不够 -> Continuous Batching / Chunked Prefill
  一卡不够 -> Tensor Parallel / Pipeline Parallel
  格式不对 -> Structured Output
  重复计算 -> Prefix Caching / RadixAttention
```

### 核心洞察

```
优化的本质是资源交换，没有免费午餐：
  FlashAttention:       更复杂的算法 换 更少的显存 IO
  Speculative Decoding: 额外显存和计算 换 更低延迟
  Quantization:         精度损失 换 更低显存占用
  Prefix Caching:       缓存显存 换 更少重复计算
  MoE:                  更大模型体积 换 更高效计算
  Sliding Window:       信息截断 换 固定显存消耗
```

---

[← 上一篇 · 多卡推理与并行策略](Day09-多卡推理与并行策略.md) · [本单元目录](../CATALOG.md#unit-20) · [下一篇 · 推理引擎部署与参数配置 →](Day11-推理引擎部署实战.md)
