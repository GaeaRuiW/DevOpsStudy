# KV Cache 容量与显存管理

[首页](../README.md) / [课程目录](../CATALOG.md) / [20 大模型推理原理](../CATALOG.md#unit-20) · 第 06 课

> **学习目标**　上下文长度和并发数翻倍时，缓存占用如何变化？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 为什么 KV Cache 是推理的核心问题](#s01)
- [02 · KV Cache 大小计算（精确版）](#s02)
- [03 · 显存分配的朴素方式与问题](#s03)
- [04 · 外部碎片 vs 内部碎片（用 OS 类比）](#s04)
- [05 · 多请求并发下的显存争用](#s05)
- [06 · KV Cache 与 vLLM 参数的对应关系](#s06)
- [07 · Preemption：当显存不够时怎么办](#s07)
- [08 · KV Cache 与 OOM 排查](#s08)
- [09 · GQA/MQA 为什么是部署者的好消息](#s09)
- [10 · 本章小结](#s10)

</details>

<a id="s01"></a>

## 01 · 为什么 KV Cache 是推理的核心问题

20.03 讲过，Decode 阶段每生成一个新 Token，都需要和前面**所有** Token 做注意力
计算——当前 Token 的 Query 要和前面所有 Token 的 Key、Value 做运算。

**没有缓存时：灾难性的重复计算**

```
生成第 1 个输出 Token：计算 100 个输入 Token 的 K, V  -> 计算量 100 份
生成第 2 个输出 Token：重新计算 101 个 Token 的 K, V  -> 计算量 101 份
...
生成第 N 个输出 Token：计算 (100+N-1) 个 Token 的 K, V

总计算量 = 100 + 101 + ... + (100+N-1) = 和 N 的平方成正比
```

这就像每次查 [etcd](../DevOps/kubernetes/etcd.md) 里某个 Pod 的状态时，都把整个集群所有对象重新扫描一遍。

**有缓存时：用显存换计算**

```
Prefill：一次性计算并存储 100 个输入 Token 的 K, V
Decode step 1：只算 1 个新 Token 的 K, V，追加到缓存，读缓存做注意力
Decode step 2：只算 1 个新 Token 的 K, V，追加到缓存
...
每步只需计算 1 份 + 读取缓存 -> 总计算量和 N 成线性关系
```

**核心矛盾：计算时间 vs 显存空间。** KV Cache 就是推理引擎的 [page cache](../基础概念/Page%20Cache.md)——
Linux 服务器用 RAM 换磁盘 IO 性能，推理引擎用显存换重复计算。

**一个惊人的事实：KV Cache 可以比模型还大**

```
Llama-2-7B (FP16)，模型权重 14 GB：
  单请求 4K Token  KV Cache：2 GB     (权重的 14%)
  单请求 32K Token KV Cache：16 GB    (超过模型权重！)
  10 个并发 4K 请求 KV Cache：20 GB   (权重的 1.5 倍)
```

模型权重是固定开销，KV Cache 是可变开销，随并发和序列长度急剧膨胀。
类比：模型权重像 K8s 控制面的基础内存，KV Cache 像所有 Pod 的运行时内存。

---

<a id="s02"></a>

## 02 · KV Cache 大小计算（精确版）

### 计算方法

```
每 Token KV Cache = 2 x 层数 x KV头数 x 每头维度 x 数据类型字节数

  2        -- K 和 V 各一份
  层数     -- 每层 Transformer Block 存独立的 KV
  KV头数   -- MHA = 注意力头数；GQA = 更少的共享 KV 头数
  每头维度 -- 一般是 128
  数据类型 -- FP16 = 2 字节；FP8 = 1 字节
```

### 逐模型计算

```
Llama-2-7B（MHA，32 KV 头）：
  2 x 32层 x 32头 x 128维 x 2字节 = 524,288 字节 = 512 KB 约 0.5 MB/Token

Llama-3-8B（GQA，8 KV 头）：
  2 x 32层 x 8头 x 128维 x 2字节 = 131,072 字节 = 128 KB 约 0.125 MB/Token
  相比 Llama-2-7B 直接缩小到 1/4！

Qwen-2.5-72B（GQA，8 KV 头，80 层）：
  2 x 80层 x 8头 x 128维 x 2字节 = 327,680 字节 = 320 KB 约 0.3 MB/Token
  GQA 让 72B 模型的 KV Cache 远小于 MHA 等价的 2.5 MB/Token
```

### 完整对照表（单请求，FP16）

```
+------------------+--------+------+----------+----------+-----------+
|     模型          | KV头数 | 层数 | 每Token  | 2K Token | 32K Token |
+------------------+--------+------+----------+----------+-----------+
| Llama-2-7B (MHA) |   32   |  32  | 0.5 MB   |   1 GB   |   16 GB   |
| Llama-3-8B (GQA) |    8   |  32  | 0.125 MB | 256 MB   |    4 GB   |
| Qwen2.5-72B(GQA) |    8   |  80  | 0.3 MB   | 625 MB   |   10 GB   |
| Llama-3-70B(GQA) |    8   |  80  | 0.3 MB   | 625 MB   |   10 GB   |
+------------------+--------+------+----------+----------+-----------+

参照：Llama-2-7B 权重 14GB, Llama-3-8B 权重 16GB, Qwen2.5-72B 权重 144GB
```

### 长上下文下 KV Cache 才是显存大户

```
Llama-2-7B，模型权重 14 GB，单请求 KV Cache 占比：

上下文长度    KV Cache     KV/权重比     结论
512 Token     256 MB       1.8%         微不足道
2K Token      1 GB         7.1%         可控
8K Token      4 GB         28.6%        显著
32K Token     16 GB        114%         超过模型权重！
128K Token    64 GB        457%         完全主导显存
```

GQA 的影响：Llama-2-7B(MHA 32头) vs Llama-3-8B(GQA 8头) KV Cache 缩减 4 倍；
Llama-2-70B 如果用 MHA(64头) vs 实际 GQA(8头)，缩减 8 倍。

---

<a id="s03"></a>

## 03 · 显存分配的朴素方式与问题

### 预分配（Pre-allocation）

请求一来，按 max_model_len 分配满额 KV Cache：

```
配置 max_model_len=4096，用户请求实际只用 250 Token
  分配：4096 Token 的 KV Cache = 2 GB
  实际使用：250 Token = 125 MB
  浪费率：93.9%     <-- 这就是内部碎片

A100 80GB 部署 Llama-2-7B，60GB 可用于 KV Cache：
  预分配 max_model_len=4096 -> 每请求 2GB -> 最大并发 30
  但实际大部分请求只用 500 Token(0.25GB) -> 理想并发 240
  预分配导致并发能力缩水到 1/8！
```

**类比**：K8s 的 PV 静态分配。申请 100Gi PVC，实际只写 5Gi，剩下 95Gi 浪费。

### 动态分配 + 连续内存

不预分配，随 Token 生成动态增长。但问题出在"连续"两个字——请求完成释放空间后，
显存中留下大小不一的"空洞"：

```
GPU 显存：|<-Req1: 800MB->|<-Req2: 1.2GB->|<-Req3: 600MB->| 空闲... |

Req2 完成释放：
|<-Req1: 800MB->|<---空洞 1.2GB--->|<-Req3: 600MB->| 空闲... |

新请求需要 1.5GB -> 空洞只有 1.2GB 放不下 -> 这就是外部碎片
```

**类比**：Linux 的 malloc/free 碎片（详见 [内存管理](../DevOps/操作系统/内存管理.md)）、HDD 磁盘碎片——总空闲够但不连续。

---

<a id="s04"></a>

## 04 · 外部碎片 vs 内部碎片（用 OS 类比）

这两种碎片是 20.07 PagedAttention 要解决的核心问题。

```
内部碎片示意（预分配模式，max_model_len=4096）：
|<---- Req1 已分配 4096 Token ----->|<---- Req2 已分配 4096 Token ----->|
|[实际用 500][===== 浪费 3596 =====]|[实际用 800][==== 浪费 3296 ======]|

外部碎片示意（动态分配后多次释放）：
|<-Req1->|<--空闲2GB-->|<--Req3--->|<空闲0.5G>|<----空闲4GB---->|
总空闲 6.5GB，但需要 5GB 连续空间 -> 分配失败！OOM 假象。
```

```
+------------------+----------------------------+----------------------------+
|                  |      内部碎片               |      外部碎片               |
+------------------+----------------------------+----------------------------+
| 定义             | 已分配但未使用的空间         | 空闲但不连续的空间           |
| 产生原因         | 预分配过多                   | 动态分配/释放留下空洞        |
| 表现             | 每个请求都浪费一部分         | 总空闲够但无法分配大块       |
| 影响             | 并发数受限                   | OOM 假象，分配失败          |
| OS 类比          | 固定页大小的页内浪费         | malloc/free 后的内存碎片    |
| K8s 类比         | request > actual usage      | Node 可用资源碎片化         |
+------------------+----------------------------+----------------------------+

核心结论：
  预分配 -> 消除外部碎片，但产生内部碎片
  动态连续分配 -> 减少内部碎片，但产生外部碎片
  两者不可兼得……除非引入分页（Paging）！-> 20.07 PagedAttention
```

---

<a id="s05"></a>

## 05 · 多请求并发下的显存争用

### 真实场景：A100 80GB 部署 Llama-2-7B

```
可用 KV Cache 约 60GB（80GB - 14GB权重 - 6GB开销）
每 Token 0.5 MB

+------------------+------------------+------------------+
|   平均序列长度    |  单请求 KV Cache  |  最大并发请求数   |
+------------------+------------------+------------------+
|   512 Token      |   256 MB         |     234          |
|   2048 Token     |   1 GB           |      60          |
|   4096 Token     |   2 GB           |      30          |
|   8192 Token     |   4 GB           |      15          |
|   32768 Token    |   16 GB          |       3          |
+------------------+------------------+------------------+
序列长度翻倍，并发数减半。32K 时几乎是单用户服务。
```

### 显存耗尽时的三种策略

```
策略 1：排队（Queuing）
  新请求等待现有请求完成释放空间。安全但增加延迟。
  类比：K8s Pod Pending 等待节点资源释放。

策略 2：抢占（Preemption）
  驱逐低优先级请求的 KV Cache，腾出空间。被驱逐的请求后续需要重新 Prefill。
  类比：K8s Pod Eviction。

策略 3：换出到 CPU（Swapping）
  把 KV Cache 通过 PCIe 搬到 CPU 内存（约 64 GB/s），恢复时搬回。
  避免重新 Prefill，但传输有延迟。
  类比：Linux swap 分区。
```

vLLM 综合使用三种策略：先尝试分配空闲块；不够则抢占；有 swap-space 就换出，
否则丢弃重算。20.07 PagedAttention 从根本上减少碎片，降低抢占频率。

---

<a id="s06"></a>

## 06 · KV Cache 与 vLLM 参数的对应关系

每个参数背后都是一个 KV Cache 管理决策：

**--gpu-memory-utilization**（默认 0.9）
```
允许 vLLM 使用 GPU 显存的比例。更高 = 更多 KV Cache 空间 = 更多并发。
但不能设 1.0，CUDA 运行时需要预留空间，否则偶发 OOM。
生产建议：0.85-0.95，初次部署偏低，稳定后调高。
```

**--max-model-len**（默认跟随模型配置）
```
单请求最大上下文长度。越大 -> 单请求 KV Cache 上限越大 -> 并发越少。
  Llama-2-7B, 60GB KV空间：
  max_model_len=4096 -> 最大并发 30
  max_model_len=2048 -> 最大并发 60
  max_model_len=512  -> 最大并发 234
生产建议：按业务 P99 序列长度设置，别无脑用模型最大值。
```

**--max-num-seqs**（默认 128 或 256）
```
最大并发序列数。太大 -> KV Cache 压力 -> 频繁 preemption。
太小 -> GPU 算力吃不饱 -> 浪费。
生产建议：短序列 128-256，长序列 16-64，监控 preemption 频率调节。
```

**--max-num-batched-tokens**
```
单调度步骤最大 Token 数，影响 Prefill 批大小。
越大 GPU 利用率越高但临时显存压力越大。通常用默认值。
```

**--kv-cache-dtype**（auto/fp8）
```
+----------+----------+------------------+------------------+
| KV 精度  | 字节/元素 | KV Cache 大小    |  质量影响         |
+----------+----------+------------------+------------------+
| FP16     |    2     | 基准 (1x)        | 无损             |
| FP8      |    1     | 基准的 50% (2x)  | 极小损失         |
+----------+----------+------------------+------------------+
长上下文场景强烈建议开 FP8，并发直接翻倍。需 H100/Ada 架构以上支持。
```

**--swap-space**（默认 4 GB）
```
CPU 内存用于 KV Cache 换出。搬出 1GB 约 16ms，搬回 16ms，总 32ms。
相比重新 Prefill 2048 Token（约 50ms）更划算。建议 4-16 GB。
```

**参数关系全景**
```
                    gpu-memory-utilization
                           |
                           v
          +------- 总可用显存 --------+
          |                           |
          v                           v
     模型权重(固定)           KV Cache Pool(关键)
                                 |
                +----------------+----------------+
                v                v                v
         max-model-len    max-num-seqs    kv-cache-dtype
         (单请求上限)     (并发上限)      (每Token大小)
                |                |                |
                +-------+--------+--------+-------+
                        v                 v
                   实际可用并发     不够时 -> preemption -> swap-space
```

---

<a id="s07"></a>

## 07 · Preemption：当显存不够时怎么办

### 什么是 Preemption

Preemption（抢占）是推理引擎在 KV Cache 空间不足时的应急机制：暂停或驱逐
一个正在运行的请求，释放其 KV Cache 空间，把资源让给其他请求。

**类比**：就像 Kubernetes 的 Pod Preemption。当高优先级 Pod 无法调度时，
Scheduler 会驱逐低优先级 Pod 来腾出资源。被驱逐的 Pod 需要重新调度和启动。

### 两种策略

```
Recompute（重算）：
  选择一个请求 -> 丢弃其全部 KV Cache -> 释放显存
  其他请求继续运行
  当资源再次可用时，被驱逐请求重新排队并完整重新 Prefill

  代价举例：
    请求 A 已 Prefill 2048 Token（耗时 50ms）
    被驱逐后恢复 -> 再花 50ms 重新 Prefill
    用户感知：总延迟增加 50ms+
  适用：未配置 swap-space、请求较短（Prefill 代价低）

Swap（换出到 CPU）：
  选择一个请求 -> 通过 PCIe 把 KV Cache 搬到 CPU 内存
  GPU 显存释放，其他请求继续
  当资源可用时 -> 通过 PCIe 搬回 GPU -> 从上次中断位置继续 Decode

  代价举例：
    搬出 1GB KV Cache：约 16ms（PCIe 64 GB/s）
    搬回 1GB KV Cache：约 16ms
    总代价约 32ms，省去了 Prefill 的 50ms+
  适用：请求较长（Prefill 代价高）、CPU 内存充足
```

### 触发条件

```
触发条件（满足任一即可）：

1. KV Cache 块全部分配完毕，没有空闲块
   + 新请求到达需要分配 KV Cache
   --> 必须抢占才能服务新请求

2. KV Cache 块全部分配完毕
   + 现有请求 Decode 阶段需要追加新 Token 到 KV Cache
   --> 现有请求自己的 KV Cache 也长不动了

3. 不常见但存在：碎片化严重导致可用块不连续
   （PagedAttention 大幅缓解了这个问题）
```

### 如何减少 Preemption

```
方法                        操作                         代价
降低并发                    减小 max-num-seqs            GPU 利用率可能下降
限制序列长度                减小 max-model-len           长文本被截断
提高显存利用率              增大 gpu-memory-utilization   偶发 OOM 风险
使用 FP8 KV Cache           设置 kv-cache-dtype=fp8     极小精度损失
扩容                        换更大的卡或多卡并行          成本增加
增大 swap-space             不减少触发频率但降低代价      占用 CPU 内存
```

### 监控

```
vLLM Prometheus 指标：
  vllm:num_preemptions_total    -- preemption 累计次数
  vllm:gpu_cache_usage_perc     -- GPU KV Cache 利用率
  vllm:cpu_cache_usage_perc     -- CPU swap 区利用率

告警建议：
  gpu_cache_usage_perc > 90%       --> 警告
  gpu_cache_usage_perc > 95%       --> 严重
  num_preemptions rate > 1/min     --> 警告
  num_preemptions rate > 10/min    --> 严重
  cpu_cache_usage_perc 接近 100%   --> swap 也快满了，只能 recompute

Grafana Dashboard 建议面板：
  1. KV Cache GPU 利用率趋势图
  2. Preemption 次数的 rate 曲线
  3. 运行中的请求数 vs max-num-seqs
  4. 平均序列长度分布直方图
```

---

<a id="s08"></a>

## 08 · KV Cache 与 OOM 排查

### 常见 OOM 场景

```
场景 1：模型 + KV Cache 超出 GPU 总显存
  原因：模型太大或 max-model-len 设太高
  表现：启动时就 OOM，或第一个请求就崩溃
  例子：A100 40GB 上 FP16 加载 70B 模型（需要 140GB）

场景 2：突发大量长上下文请求
  原因：一批用户同时发送超长文本（如整本文档）
  表现：运行一段时间后突然 OOM
  例子：平时 500 Token，突然来了 20 个 8K Token 请求

场景 3：gpu-memory-utilization 设得过高
  原因：留给 CUDA 运行时和 PyTorch 的空间太少
  表现：间歇性 OOM，不可预测
  例子：设成 0.98，CUDA 临时分配缓冲区时失败

场景 4：其他进程抢占 GPU 显存
  原因：同一张 GPU 上跑了其他程序（监控、训练等）
  表现：显存实际可用量 < 预期
  例子：nvidia-smi 显示有其他进程占了 5GB
```

### 排查步骤

```
Step 1：确认显存实际状态
  $ nvidia-smi
  关注：Memory-Usage（总使用/总容量）、是否有其他进程、GPU 利用率

Step 2：检查 vLLM 启动日志
  关注：
    "GPU memory utilization: 0.90"
    "Number of GPU blocks: XXXX"    <-- KV Cache 总块数，越多并发能力越强
    "Model weights: XX GB"

Step 3：检查 preemption 日志
  vLLM 在 preemption 发生时会打印警告
  频繁出现 = KV Cache 空间持续紧张

Step 4：监控请求序列长度分布
  关注 P99 序列长度，而非平均值
  一个 128K 的长请求可以吃掉几十个短请求的 KV Cache 空间

Step 5：检查并发请求数
  当前运行中 + 排队等待的请求数
  是否超过 KV Cache 能承载的上限
```

### 解决方案速查表

```
+----------------------------+-----------------------------------+----------+
|     问题                    |     解决方案                       | 优先级   |
+----------------------------+-----------------------------------+----------+
| 模型太大放不下              | 量化(INT8/INT4/FP8) / 多卡 TP     | 高       |
| 长上下文撑爆显存            | 降低 max-model-len / FP8 KV Cache | 高       |
| 并发太多                    | 降低 max-num-seqs / 增大 swap     | 高       |
| gpu-memory-utilization 过高 | 降低到 0.85-0.90                  | 高       |
| 其他进程占用显存            | 排查迁移 / MPS/MIG 隔离           | 高       |
| 偶发性 OOM                 | 增大 swap-space 做缓冲             | 中       |
+----------------------------+-----------------------------------+----------+
```

### 预防性措施

```
1. 部署前容量规划
   可用KV显存 = 总显存 x gpu-memory-utilization - 模型权重 - 框架开销
   单请求最大KV = max-model-len x 每Token KV Cache大小
   理论最大并发 = 可用KV显存 / 单请求最大KV
   留 20% 余量给碎片和波动

2. 监控告警（见 7.5 节的指标和阈值）
   gpu_cache_usage_perc > 90% 就该开始关注
   num_preemptions 持续增长要立即处理

3. API Gateway 层限流
   限制单请求最大输入/输出 Token 数
   限制全局并发请求数
   在入口处拦截比引擎层 OOM 后被动处理好得多
   类比：K8s 的 ResourceQuota 和 LimitRange
```

---

<a id="s09"></a>

## 09 · GQA/MQA 为什么是部署者的好消息

### 三种注意力头架构回顾

```
MHA:  Q1-K1-V1  Q2-K2-V2  ...  Q32-K32-V32   每个Q独立KV -> KV最大
GQA:  Q1Q2Q3Q4共享K1-V1 | Q5Q6Q7Q8共享K2-V2   4个Q共享1组 -> 缩小1/4
MQA:  Q1Q2...Q32 全部共享 K1-V1                 所有Q共享   -> 缩小1/32
```

### 对部署的实际影响

```
+---------------------+--------+------+----------+----------+----------+
|       模型           | KV头数 | 层数 | 每Token  | 2K Token | 并发能力 |
+---------------------+--------+------+----------+----------+----------+
| Llama-2-7B  (MHA)   |   32   |  32  |  512 KB  |   1 GB   |  60 个   |
| Llama-3-8B  (GQA)   |    8   |  32  |  128 KB  | 256 MB   | 234 个   |
| Llama-2-70B (GQA)   |    8   |  80  |  320 KB  | 640 MB   |  93 个   |
| Llama-3-70B (GQA)   |    8   |  80  |  320 KB  | 640 MB   |  93 个   |
+---------------------+--------+------+----------+----------+----------+
（并发按 A100 80GB、FP16、60GB 可用 KV Cache 估算）

Llama-3-8B(GQA) 并发能力是 Llama-2-7B(MHA) 的 3.9 倍！参数量接近，KV 效率天差地别。
Llama-2-70B 如果用 MHA(64头) 并发仅 12 个，GQA(8头) 实际 93 个 -> 7.75 倍提升。
```

### 选模型时要看什么

```
从模型的 config.json 读取关键参数：
  "num_hidden_layers": 32,
  "num_attention_heads": 32,
  "num_key_value_heads": 8,       <-- 这个决定 KV Cache 大小
  "hidden_size": 4096,

  head_dim = 4096 / 32 = 128
  每Token KV = 2 x 32 x 8 x 128 x 2 = 128 KB

重要提醒：GQA/MQA 是模型训练时的架构决策，部署者无法通过参数把 MHA 变成 GQA。
你能做的是：优先选择 GQA 架构模型（Llama-3、Qwen-2.5、Mistral 等），
再叠加 FP8 KV Cache 进一步压缩。
```

---

<a id="s10"></a>

## 10 · 本章小结

### 核心要点

```
1. KV Cache 本质：用显存缓存 K/V 向量，计算复杂度从 N^2 降到 N，代价是显存
2. 大小计算：每Token = 2 x 层数 x KV头数 x 头维度 x 字节数
   Llama-2-7B(MHA): 0.5MB  |  Llama-3-8B(GQA): 0.125MB
3. 两种碎片：内部碎片(预分配浪费) + 外部碎片(空洞不连续)，都降低并发
4. vLLM 参数直接映射 KV Cache 管理：gpu-memory-utilization / max-model-len /
   max-num-seqs / kv-cache-dtype / swap-space
5. Preemption：显存不够时驱逐 KV Cache，Recompute 或 Swap 两种策略
6. GQA 是部署者的好消息：KV Cache 更小 = 并发更强，但这是模型架构决策
```

### 关键数字速记

```
+---------------------------------------+-------------------+
| Llama-2-7B 每 Token KV Cache (FP16)  |  0.5 MB           |
| Llama-3-8B 每 Token KV Cache (FP16)  |  0.125 MB         |
| A100 80GB 可用 KV Cache 空间          |  约 50-60 GB      |
| FP8 KV Cache 容量提升                 |  2x               |
| PCIe Gen4 x16 带宽                    |  约 64 GB/s       |
| vLLM 默认 gpu-memory-utilization      |  0.9              |
| 生产建议 gpu-memory-utilization       |  0.85-0.95        |
+---------------------------------------+-------------------+
```

### 前后章节联系

```
20.05 精度与量化 --> 量化腾出显存给 KV Cache，FP8 KV Cache 是量化的延伸
20.06 KV Cache (本章) --> 定义了碎片化问题
20.07 PagedAttention --> 用 OS 分页思想解决碎片，逻辑连续+物理不连续
```

---

[← 上一篇 · 模型精度与量化取舍](Day05-模型精度与量化.md) · [本单元目录](../CATALOG.md#unit-20) · [下一篇 · vLLM 与 PagedAttention →](Day07-PagedAttention与vLLM.md)
