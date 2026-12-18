# Day 02 - Transformer 与注意力机制

## Transformer 与注意力机制 —— 大模型的核心架构

> **关键词**：Self-Attention / Multi-Head Attention / Transformer Block / 自回归生成 / GQA / 参数量计算
> **前置知识**：[[Day01-深度学习与神经网络基础]]
> **和部署的关系**：不懂 Transformer 就不懂 KV Cache，不懂 KV Cache 就不懂 PagedAttention，不懂 PagedAttention 就不懂 vLLM

---

## 一、为什么需要学 Transformer

### 从 Day01 说起

Day01 我们学了神经网络的基本结构：输入层、隐藏层、输出层，通过矩阵乘法和激活函数把输入变成
输出。但 Day01 讲的全连接网络有一个关键限制——它不理解"顺序"。

如果你要处理一句话"今天天气真好"，全连接网络会把这 5 个字当成 5 个独立的输入，它不知道
"今天"在"天气"前面，也不知道"真"是在修饰"好"。

### RNN 的思路和瓶颈

在 Transformer 之前，处理序列数据（文字、语音）的主流方案是 RNN（循环神经网络）。RNN 的
思路很直觉：一个字一个字地读，每读一个字就更新一下"记忆"。

```
RNN 处理方式（串行，类似单线程）:

"今" ──▶ [处理] ──▶ 状态1
                       │
"天" ──▶ [处理] ◀──────┘──▶ 状态2
                              │
"天" ──▶ [处理] ◀─────────────┘──▶ 状态3
                                     │
"气" ──▶ [处理] ◀────────────────────┘──▶ 状态4
                                            │
"好" ──▶ [处理] ◀───────────────────────────┘──▶ 最终状态
```

用 DevOps 的类比来说：RNN 就像一个**单线程的日志处理管道**。每条日志必须等前一条处理完才
能开始，哪怕你有 128 核 CPU，也只能用 1 个核。

这导致两个致命问题：

| 问题 | 说明 | DevOps 类比 |
|------|------|-------------|
| 无法并行 | 必须串行处理，GPU 几千个核心闲置 | 单线程日志采集器，CPU 利用率 2% |
| 长距离遗忘 | 处理第 1000 个字时，第 1 个字的信息已经"稀释"了 | 消息在链式传递中逐渐失真 |

### Transformer 的革命

2017 年 Google 发表论文 "Attention Is All You Need"，提出 Transformer 架构。核心思想：

**扔掉串行处理，让每个字直接看到所有其他字。**

```
Transformer 处理方式（并行，类似多线程 + 共享内存）:

"今" ──┐
"天" ──┤
"天" ──┼──▶ [Attention: 所有字同时互相参照] ──▶ 所有字的新表示
"气" ──┤
"好" ──┘

所有输入同时处理，一次矩阵乘法搞定！
```

这就像从单线程日志采集器换成了 **Kafka + Flink 流式处理**：所有消息并行处理，每条消息
都能直接查到任意其他消息的上下文。

### 为什么 DevOps 工程师必须懂 Transformer

今天所有你会部署的大语言模型，底层全是 Transformer：

| 模型 | 发布方 | 架构 |
|------|------|------|
| GPT-4 / GPT-4o | OpenAI | Transformer (decoder-only) |
| Llama 2 / 3 | Meta | Transformer (decoder-only) |
| Qwen 2.5 | 阿里 | Transformer (decoder-only) |
| DeepSeek V2/V3 | 深度求索 | Transformer (decoder-only + MoE) |
| ChatGLM | 智谱 | Transformer (decoder-only) |

你调的每一个 vLLM 参数（max_model_len、tensor_parallel_size、num_heads 等）都直接对应
Transformer 架构的某个组件。不懂架构，调参就是盲人摸象。

---

## 二、Attention 的直觉

### "查找相关信息"的类比

Attention（注意力机制）的核心思想其实你每天都在用——**搜索引擎**。

当你在 Google 搜索 "K8s Pod OOMKilled" 时：
- 你输入的搜索词 = **Query（查询）**
- 每个网页的标题/关键词 = **Key（键）**
- 每个网页的实际内容 = **Value（值）**

搜索引擎做的事情：
1. 拿你的 Query 和所有网页的 Key 做匹配，算出每个网页和你搜索词的相关度（得分）
2. 按得分排序，得分越高的网页越靠前
3. 返回得分高的网页的 Value（内容摘要）

```
搜索 "K8s Pod OOMKilled"

Query: "K8s Pod OOMKilled"
          │
          ▼  计算相关度
     ┌─────────────────────────────────────────────────┐
     │  Key: "K8s内存管理"     ──▶ 相关度: 0.85 (高)   │
     │  Key: "Docker网络原理"  ──▶ 相关度: 0.10 (低)   │
     │  Key: "Pod资源限制"     ──▶ 相关度: 0.78 (高)   │
     │  Key: "Python入门教程"  ──▶ 相关度: 0.02 (低)   │
     └─────────────────────────────────────────────────┘
          │
          ▼  按相关度加权取出 Value
     输出 = 0.85 x "K8s内存管理的内容"
          + 0.10 x "Docker网络原理的内容"
          + 0.78 x "Pod资源限制的内容"
          + 0.02 x "Python入门教程的内容"

     结果主要来自前两篇高相关度文章
```

Attention 就是这个过程的数学化版本。

### Self-Attention（自注意力）

在 Transformer 里，Q/K/V 不是来自外部，而是来自输入自身——所以叫 **Self**-Attention。

一句话里的每个字都会生成自己的 Query、Key、Value，然后每个字的 Query 去跟所有字
（包括自己）的 Key 比对，算出应该关注哪些字。

### 最直觉的例子

看这句话：

    "The cat sat on the mat because it was tired"

人类读到 "it" 的时候，立刻知道 "it" 指的是 "cat" 而不是 "mat"——因为 "tired"（累了）
这个属性和 "cat"（猫）相关，和 "mat"（垫子）无关。

Self-Attention 做的就是这件事：

```
"it" 的 Query 去查找所有单词的 Key:

it ──Query──▶  The  : 相关度 0.02
               cat  : 相关度 0.65  ◀── 高！"it" 在关注 "cat"
               sat  : 相关度 0.05
               on   : 相关度 0.01
               the  : 相关度 0.02
               mat  : 相关度 0.15
               because: 相关度 0.03
               it   : 相关度 0.02
               was  : 相关度 0.03
               tired: 相关度 0.02

结果："it" 的新表示主要包含了 "cat" 的语义信息
      模型理解了 "it" = "cat"
```

这就是 Attention 的核心价值：**让模型能够根据上下文，动态地决定关注哪些信息。**

---

## 三、Attention 的计算过程

现在我们用具体的小数字，一步步走完 Attention 的计算。不用怕，全是 Day01 学过的矩阵乘法。

### 设定

假设我们有一个极简场景：
- 4 个 token（字/词）
- 每个 token 用一个长度为 4 的向量表示（embedding 维度 = 4）
- 注意力头的维度 = 4（为了简单，和 embedding 维度相同）

### 第 1 步：准备输入矩阵 X

4 个 token，每个是 4 维向量，排成矩阵：

```
X = [ token1 的向量 ]     [ 1.0  0.5  0.3  0.8 ]
    [ token2 的向量 ]  =  [ 0.2  1.0  0.7  0.1 ]
    [ token3 的向量 ]     [ 0.6  0.3  1.0  0.4 ]
    [ token4 的向量 ]     [ 0.9  0.7  0.2  1.0 ]

形状：(4个token, 4维) = (4, 4)
```

### 第 2 步：生成 Q、K、V

用三个权重矩阵把 X 变换成 Query、Key、Value（这三个矩阵是模型训练时学出来的）：

```
Q = X × W_Q       (4,4) × (4,4) = (4,4)    每个 token 得到一个 Query 向量
K = X × W_K       (4,4) × (4,4) = (4,4)    每个 token 得到一个 Key 向量
V = X × W_V       (4,4) × (4,4) = (4,4)    每个 token 得到一个 Value 向量
```

这一步就是 Day01 学的矩阵乘法，没有新东西。W_Q、W_K、W_V 是模型的**参数**（权重），
推理时它们是固定的，从模型文件加载进 GPU 显存。

### 第 3 步：计算注意力分数

每个 token 的 Query 和所有 token 的 Key 做点积（Day01 讲过的向量内积），得到相关度分数：

```
Attention Scores = Q × K的转置

Q (4,4)  ×  K^T (4,4)  =  Scores (4,4)

Scores 矩阵的含义：
              token1  token2  token3  token4
    token1 [  2.1     0.8     1.3     1.9  ]   token1 和每个 token 的相关度
    token2 [  0.7     1.8     1.5     0.6  ]   token2 和每个 token 的相关度
    token3 [  1.2     1.1     2.0     1.0  ]   token3 和每个 token 的相关度
    token4 [  1.8     0.9     1.1     2.3  ]   token4 和每个 token 的相关度
```

注意这个 Scores 矩阵的形状是 **(token数, token数)**，也就是 **(n, n)**。
每一行代表一个 token 对所有 token 的关注程度。

### 第 4 步：Softmax 归一化

分数有正有负、大小不一。我们用 Softmax 把每一行转换成概率分布（所有值在 0-1 之间，
每行加起来 = 1）：

```
Softmax 前:  [ 2.1,  0.8,  1.3,  1.9 ]
Softmax 后:  [ 0.35, 0.10, 0.16, 0.29 ]   加起来 = 1.0

直觉：把"原始分数"变成"注意力权重"
      分数越高的 token 获得越多的注意力
```

在实际计算中，分数还会先除以一个缩放因子（维度的平方根），防止数值过大导致 Softmax
输出趋近于 0 和 1 的极端值。这是一个数值稳定性的工程细节。

### 第 5 步：加权求和得到输出

用注意力权重对 Value 矩阵做加权求和：

```
Output = Softmax(Scores) × V

(4,4) × (4,4) = (4,4)

对于 token1:
  Output_1 = 0.35 × V_1 + 0.10 × V_2 + 0.16 × V_3 + 0.29 × V_4

含义：token1 的新表示 = 主要关注自己(0.35)和 token4(0.29)的信息，
      少量关注 token2(0.10) 和 token3(0.16) 的信息
```

### 完整流程图

```
输入 X (n, d)
  │
  ├──× W_Q──▶ Q (n, d)
  │                       ──▶ Q × K^T ──▶ Scores (n, n) ──▶ Softmax ──┐
  ├──× W_K──▶ K (n, d)                                                │
  │                                                                    ▼
  └──× W_V──▶ V (n, d)  ──────────────────────────────────▶ Scores × V = Output (n, d)

n = 序列长度（token 数量）
d = 向量维度
```

### 计算复杂度：部署工程师最关心的事

看上面的过程，最核心的计算是 Q × K^T，形状是 (n, d) × (d, n) = (n, n)。

这里的计算量和 **n 的平方** 成正比：

| 序列长度 n | Scores 矩阵大小 | 相对计算量 |
|-----------|----------------|-----------|
| 512       | 512 x 512 = 262K    | 1x        |
| 2048      | 2048 x 2048 = 4.2M  | 16x       |
| 8192      | 8192 x 8192 = 67M   | 256x      |
| 32768     | 32768 x 32768 = 1B  | 4096x     |
| 131072    | 131072 x 131072 = 17B | 65536x  |

**这就是为什么 vLLM 的 max_model_len 参数如此关键！** 序列长度翻倍，Attention 的计算量
翻 4 倍，显存占用也翻 4 倍。你在生产环境中把 max_model_len 从 4096 调到 32768，
代价不是 8 倍而是 64 倍。

---

## 四、Multi-Head Attention

### 为什么一个 Attention 不够

单个 Attention 就像只有一个监控视角。想象你在排查一个 K8s 集群故障：

- 如果你只看 CPU 指标，你会发现 CPU 使用率正常
- 但同时看内存指标，发现 OOM
- 同时看网络指标，发现丢包率飙升
- 同时看磁盘 IO，发现 IOPS 打满

你需要**多个视角同时观察**，才能全面理解系统状态。

Multi-Head Attention（多头注意力）的思路完全一样：**用多个独立的 Attention "头"，
让每个头关注不同的模式/特征。**

### 具体怎么做

假设模型的 hidden_dim = 4096，num_heads = 32：

```
原始维度: hidden_dim = 4096
头数:     num_heads = 32
每个头的维度: head_dim = 4096 / 32 = 128

步骤:
1. 生成完整的 Q, K, V     (n, 4096)
2. 切分成 32 个头          每个头 (n, 128)
3. 每个头独立做 Attention   32 个 (n, 128) 的输出
4. 拼接 32 个头的输出       (n, 32 × 128) = (n, 4096)
5. 过一个线性变换 W_O       (n, 4096) ──▶ (n, 4096)
```

用图来表示：

```
输入 (n, 4096)
    │
    ├──▶ Q (n, 4096) ──┬── Head 1: Q(n,128), K(n,128), V(n,128) ──▶ Out1(n,128)
    │                  ├── Head 2: Q(n,128), K(n,128), V(n,128) ──▶ Out2(n,128)
    ├──▶ K (n, 4096) ──┤── ...
    │                  ├── Head 31: ...                           ──▶ Out31(n,128)
    └──▶ V (n, 4096) ──┴── Head 32: ...                           ──▶ Out32(n,128)
                                                                        │
                           拼接: [Out1 | Out2 | ... | Out32]  (n, 4096) │
                                                │                       │
                                           × W_O (4096, 4096)          │
                                                │                       │
                                         最终输出 (n, 4096) ◀───────────┘
```

### 每个头学到什么

训练后，不同的头会自然学到不同的语言模式：

| 头编号 | 可能学到的模式 | 类比 |
|--------|-------------|------|
| Head 1 | 语法关系（主语-谓语） | CPU 监控面板 |
| Head 5 | 指代关系（it -> cat） | 内存监控面板 |
| Head 12 | 位置关系（前后词） | 网络监控面板 |
| Head 20 | 语义相似度 | 磁盘IO监控面板 |

### 主流模型的头数

| 模型 | 隐藏维度 | 注意力头数 | 每头维度 |
|------|---------|-----------|---------|
| GPT-3 (175B) | 12288 | 96 | 128 |
| Llama-2-7B | 4096 | 32 | 128 |
| Llama-2-70B | 8192 | 64 | 128 |
| Llama-3-8B | 4096 | 32 | 128 |
| Qwen-2.5-7B | 3584 | 28 | 128 |
| DeepSeek-V2 | 5120 | 128 | 128 |

**部署关键点**：头的数量直接决定 Tensor Parallel 的切分粒度。做多卡推理时，通常把不同
的头分配到不同的 GPU 上。如果有 32 个头，那 TP=2（2卡）时每卡 16 个头，TP=4（4卡）时
每卡 8 个头。头的数量必须能被 TP 数整除。

---

## 五、Transformer Block 完整结构

一个完整的 Transformer Decoder Block（解码器块）长这样：

### 完整结构图

```
输入 x (n, hidden_dim)
│
│   ┌──────────────────────────────────────────┐
│   │         Masked Self-Attention            │
│   │  (多头注意力，带因果掩码)                   │
│   └──────────────────────────────────────────┘
│                      │
├──────────────────────┤   ◀── 残差连接 (Residual Connection)
│                      │       x + Attention(x)
│                      ▼
│              ┌──────────────┐
│              │  Layer Norm  │
│              └──────────────┘
│                      │
│   ┌──────────────────────────────────────────┐
│   │         Feed-Forward Network (FFN)       │
│   │  Linear(hidden -> 4x) -> 激活 -> Linear(4x -> hidden) │
│   └──────────────────────────────────────────┘
│                      │
├──────────────────────┤   ◀── 残差连接
│                      │       x + FFN(x)
│                      ▼
│              ┌──────────────┐
│              │  Layer Norm  │
│              └──────────────┘
│                      │
│                      ▼
│              输出 (n, hidden_dim)
│
└─ 注意：某些模型（如 Llama）用 Pre-Norm，即 LayerNorm 在 Attention/FFN 之前
```

让我们逐一拆解每个组件。

### 残差连接（Residual Connection）

```
     x ─────────────┐
     │               │
     ▼               │
 [某种变换]           │
     │               │
     ▼               │
 输出 = 变换(x) + x ◀┘
```

DevOps 类比：想象你在升级一个服务。残差连接就像**蓝绿部署中的 fallback**——即使变换
层"学歪了"（输出全是 0），加上原始输入 x 后，信息至少不会完全丢失。

技术价值：残差连接让梯度可以"跳过"中间层直接回传，解决了深层网络训练时梯度消失的问题。
对于推理来说，残差连接意味着**每一层的计算都包含一次额外的加法操作**，但计算量微乎其微。

### Layer Normalization（层归一化）

对每个 token 的向量做归一化，使其均值接近 0、方差接近 1。

直觉：把数值拉回一个稳定的范围，防止经过多层变换后数值爆炸或缩小到接近 0。

DevOps 类比：就像日志处理管道中的**数据标准化**——不管上游发来什么量级的数据，都先
归一化到统一标准，再往下传。

### Feed-Forward Network (FFN)

FFN 是两层全连接网络，中间有一个激活函数：

```
FFN 结构：
输入 (n, hidden_dim) ──▶ Linear ──▶ (n, intermediate_dim) ──▶ 激活函数 ──▶ Linear ──▶ (n, hidden_dim)

典型配置：
  hidden_dim = 4096
  intermediate_dim = 4 × 4096 = 16384（传统）
  intermediate_dim = 11008（Llama-2，使用 SwiGLU 激活时的调整值）

先"放大"再"压缩"：4096 → 11008 → 4096
```

为什么要先放大再压缩？ 可以类比为信息处理管道：先展开到高维空间做复杂变换（"想得更多"），
再压缩回原维度（"总结结论"）。

**部署关键点**：FFN 的 intermediate_dim 通常是 hidden_dim 的 2.7-4 倍，这意味着 FFN 的
参数量占了每层参数的大头（约 2/3）。FFN 是纯矩阵乘法，非常适合 GPU 并行。

### 一层的参数量

以 Llama-2-7B 为例（hidden_dim = 4096，intermediate_dim = 11008）：

```
一个 Transformer Block 的参数：

Attention 部分：
  W_Q:  4096 × 4096 = 16,777,216   (16.8M)
  W_K:  4096 × 4096 = 16,777,216   (16.8M)
  W_V:  4096 × 4096 = 16,777,216   (16.8M)
  W_O:  4096 × 4096 = 16,777,216   (16.8M)
  小计: 4 × 4096^2  = 67,108,864   (67.1M)

FFN 部分 (SwiGLU，有 3 个矩阵):
  Gate:  4096 × 11008 = 45,088,768  (45.1M)
  Up:    4096 × 11008 = 45,088,768  (45.1M)
  Down:  11008 × 4096 = 45,088,768  (45.1M)
  小计: 3 × 4096 × 11008 = 135,266,304 (135.3M)

LayerNorm（参数极少，忽略不计）

每层总计: 67.1M + 135.3M = 约 202M 参数
```

### 堆叠成完整模型

```
完整的 Transformer 模型：

[Token Embedding]  ──▶  把文字变成向量
        │
 ┌──────┴──────┐
 │ Block  1    │
 ├─────────────┤
 │ Block  2    │
 ├─────────────┤
 │ Block  3    │
 ├─────────────┤
 │   ...       │
 ├─────────────┤
 │ Block  N    │  ◀── N 就是"层数"
 └──────┬──────┘
        │
 [Output Head]  ──▶  把向量变回词汇概率
```

| 模型 | 层数 N | 每层参数 | 总参数 |
|------|--------|---------|-------|
| Llama-2-7B | 32 | ~202M | ~7B |
| Llama-2-13B | 40 | ~322M | ~13B |
| Llama-2-70B | 80 | ~830M | ~70B |
| GPT-3 | 96 | ~1800M | ~175B |

---

## 六、Masked Attention 与自回归生成

### 为什么需要 Mask（掩码）

在生成文本时，模型是一个字一个字往外"吐"的。当它要生成第 5 个字的时候，第 6、7、8 个字
还不存在。所以模型在处理时**不能偷看未来的信息**。

这就是 **Causal Mask**（因果掩码）/ Masked Attention 的含义：

```
普通 Attention（双向，可以看所有位置）:

          token1  token2  token3  token4
token1  [  看     看      看      看  ]
token2  [  看     看      看      看  ]
token3  [  看     看      看      看  ]
token4  [  看     看      看      看  ]


Masked Attention（因果掩码，只能看过去）:

          token1  token2  token3  token4
token1  [  看     禁      禁      禁  ]
token2  [  看     看      禁      禁  ]
token3  [  看     看      看      禁  ]
token4  [  看     看      看      看  ]
```

实际实现中，"禁"的位置在 Softmax 之前被设成负无穷大，Softmax 之后变成 0（概率为零），
相当于完全忽略了未来的信息。

掩码矩阵的样子（下三角矩阵）：

```
Mask = [ 1  0  0  0 ]      0 的位置 → 设为负无穷 → Softmax 后为 0
       [ 1  1  0  0 ]      1 的位置 → 保持原始分数 → 正常参与计算
       [ 1  1  1  0 ]
       [ 1  1  1  1 ]
```

### 自回归生成过程

LLM 生成文本的方式叫**自回归**（Autoregressive）：每次生成一个 token，然后把这个 token
加入输入序列，再生成下一个 token。

```
用户输入: "今天天气"

第1步 - Prefill（预填充）:
  输入: [今, 天, 天, 气]
  模型一次性处理所有 4 个 token（可以并行！）
  输出: 预测下一个 token → "真"

第2步 - Decode（解码）:
  输入: [今, 天, 天, 气, 真]      ← 上一步生成的 "真" 加入了输入
  但是！前 4 个 token 的计算结果可以复用（KV Cache，Day06 详讲）
  实际只需要计算 "真" 这 1 个 token
  输出: 预测下一个 token → "好"

第3步 - Decode:
  输入: [今, 天, 天, 气, 真, 好]
  实际只需要计算 "好" 这 1 个 token
  输出: 预测下一个 token → "啊"

第4步 - Decode:
  输入: [今, 天, 天, 气, 真, 好, 啊]
  实际只需要计算 "啊" 这 1 个 token
  输出: 预测下一个 token → [结束符]

最终输出: "真好啊"
```

### Prefill vs Decode：推理部署的核心区分

```
Prefill 阶段:                          Decode 阶段:
┌─────────────────────────┐           ┌─────────────────────────┐
│ 处理所有输入 token       │           │ 每次只处理 1 个新 token  │
│ 大量矩阵乘法，并行度高   │           │ 计算量小，但要反复进行   │
│ GPU 算力是瓶颈          │           │ 显存带宽是瓶颈           │
│ (Compute-Bound)         │           │ (Memory-Bound)          │
│ 做一次                   │           │ 做 N 次（N=输出长度）    │
└─────────────────────────┘           └─────────────────────────┘
```

DevOps 类比：
- **Prefill** 像 K8s 集群启动时的**初始化阶段**——一次性加载大量配置、建立所有连接，
  CPU/内存同时高负载，但只做一次
- **Decode** 像 K8s 集群稳态运行时的**请求处理**——每个请求处理量不大，但源源不断，
  瓶颈在 I/O 吞吐

**这是推理部署最重要的概念之一。** vLLM、TensorRT-LLM 等推理引擎的大量优化（Continuous
Batching、PagedAttention、Speculative Decoding）都是围绕这两个阶段的不同特性展开的。
Day03 会详细展开这个话题。

---

## 七、模型参数量计算

作为部署工程师，你需要能快速估算一个模型需要多少显存。参数量计算是基本功。

### 参数组成

一个完整的 Transformer 模型的参数由以下部分组成：

```
┌─────────────────────────────────────────────────┐
│                Token Embedding                  │
│            vocab_size × hidden_dim              │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────── Layer 1 ──────────────────┐  │
│  │  Attention:  W_Q + W_K + W_V + W_O       │  │
│  │  FFN:        Gate + Up + Down            │  │
│  │  Norm:       RMSNorm × 2 (参数极少)       │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  ┌─────────────── Layer 2 ──────────────────┐  │
│  │              (同上)                       │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  ...  × N 层                                   │
│                                                 │
│  ┌─────────────── Layer N ──────────────────┐  │
│  │              (同上)                       │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
├─────────────────────────────────────────────────┤
│            Output Head (LM Head)                │
│         hidden_dim × vocab_size                 │
│   (通常和 Embedding 共享权重，不额外算)          │
└─────────────────────────────────────────────────┘
```

### 以 Llama-2-7B 为例完整计算

Llama-2-7B 的配置:
- hidden_dim = 4096
- num_layers = 32
- num_heads = 32 (head_dim = 128)
- intermediate_dim = 11008 (FFN 中间层维度)
- vocab_size = 32000

```
1) Token Embedding:
   vocab_size × hidden_dim = 32000 × 4096 = 131,072,000  (131M)

2) 每一层 Attention:
   W_Q: hidden_dim × hidden_dim = 4096 × 4096 = 16,777,216
   W_K: hidden_dim × hidden_dim = 4096 × 4096 = 16,777,216
   W_V: hidden_dim × hidden_dim = 4096 × 4096 = 16,777,216
   W_O: hidden_dim × hidden_dim = 4096 × 4096 = 16,777,216
   Attention 小计: 4 × 4096 × 4096 = 67,108,864  (67M)

3) 每一层 FFN (SwiGLU 有 3 个矩阵):
   Gate: hidden_dim × intermediate = 4096 × 11008 = 45,088,768
   Up:   hidden_dim × intermediate = 4096 × 11008 = 45,088,768
   Down: intermediate × hidden_dim = 11008 × 4096 = 45,088,768
   FFN 小计: 3 × 4096 × 11008 = 135,266,304  (135M)

4) 每一层 RMSNorm (极小，两个 × hidden_dim):
   2 × 4096 = 8,192  (忽略不计)

5) 每层合计:
   67M + 135M = 约 202M

6) 所有层:
   202M × 32 层 = 约 6,464M = 6.5B

7) 总计:
   Embedding (131M) + 32层 (6,464M) + Output Head (共享，0)
   = 约 6,607M
   = 约 6.6B 参数

   加上一些小的归一化和偏置参数，凑整后就是 ~7B
```

### 参数量到显存的换算

这是部署工程师必须秒算的公式：

```
显存占用 = 参数量 × 每个参数的字节数
```

| 精度格式 | 每参数字节 | 7B 模型显存 | 13B 模型显存 | 70B 模型显存 |
|---------|-----------|-----------|-------------|-------------|
| FP32    | 4 字节    | 28 GB     | 52 GB       | 280 GB      |
| FP16/BF16 | 2 字节  | 14 GB     | 26 GB       | 140 GB      |
| INT8    | 1 字节    | 7 GB      | 13 GB       | 70 GB       |
| INT4    | 0.5 字节  | 3.5 GB    | 6.5 GB      | 35 GB       |

**注意**：以上只是**模型权重**的显存。实际推理时还需要额外显存用于：
- KV Cache（序列越长越大，Day06 详讲）
- 激活值（中间计算结果）
- CUDA 上下文和框架开销（通常 ~500MB-1GB）

经验法则：**实际推理显存 = 模型权重显存 × 1.2 + KV Cache 显存**

```
举例: Llama-2-7B FP16 推理，单用户 2048 token 上下文
  模型权重: 14 GB
  KV Cache: 约 1-2 GB (取决于 batch size 和序列长度)
  框架开销: 约 1 GB
  总计: 约 16-17 GB → 需要一张 24GB 的 GPU (如 A10、4090)
```

---

## 八、从 Transformer 到 GPT/Llama/Qwen

### 架构演进

原始 Transformer（2017）是 **Encoder-Decoder** 结构，有编码器和解码器两部分：

```
原始 Transformer (2017):

输入文字 ──▶ [Encoder] ──▶ 中间表示 ──▶ [Decoder] ──▶ 输出文字

适合: 翻译（输入英文 → 输出中文）
代表: T5, BART
```

后来发现，对于文本生成任务，只用 Decoder 就够了：

```
Decoder-Only (GPT 系列, 2018 至今):

输入文字 ──▶ [Decoder × N 层] ──▶ 下一个字

适合: 通用文本生成、对话、推理
代表: GPT, Llama, Qwen, DeepSeek
```

为什么 Decoder-Only 赢了？

| 因素 | Encoder-Decoder | Decoder-Only |
|------|----------------|-------------|
| 结构简单度 | 两套参数，复杂 | 一套参数，简单 |
| 扩展性 | 参数分散在两部分 | 所有参数集中 |
| 生成能力 | 需要完整输入 | 天然适合自回归 |
| 工程优化 | 编解码器要分别优化 | 结构统一，优化方案通用 |
| 生态 | 碎片化 | 大一统，框架支持好 |

对于部署工程师来说，Decoder-Only 意味着你只需要理解一种推理模式。

### 关键架构变体

虽然都是 Decoder-Only Transformer，不同模型在细节上有重要区别，这些区别**直接影响部署**：

#### 1) 位置编码: RoPE vs 绝对位置编码

模型需要知道每个 token 在序列中的位置。

```
绝对位置编码 (GPT-2):
  - 直接给每个位置一个固定向量
  - 最大位置是训练时固定的，无法外推
  - 训练 2048 位置，推理就只能处理 2048 以内

RoPE - 旋转位置编码 (Llama, Qwen, DeepSeek):
  - 通过旋转矩阵编码相对位置
  - 理论上可以外推到更长序列
  - 配合 NTK 等方法，可以扩展到训练时的 4-8 倍长度
```

**部署关键**：使用 RoPE 的模型可以通过 rope_scaling 参数扩展上下文长度。
在 vLLM 中你会看到 `--rope-scaling` 配置。

#### 2) 注意力变体: MHA vs MQA vs GQA

这是对部署影响最大的架构差异！

```
MHA - Multi-Head Attention（多头注意力，标准版）:
  每个头有自己的 Q, K, V
  32 个头 → 32 组 Q, 32 组 K, 32 组 V

  Head 1: Q1, K1, V1
  Head 2: Q2, K2, V2
  ...
  Head 32: Q32, K32, V32

  KV Cache 大小: 32 组 K + 32 组 V = 64 组缓存
```

```
MQA - Multi-Query Attention（多查询注意力）:
  所有头共享一组 K 和 V，每个头只有自己的 Q
  32 个头 → 32 组 Q, 1 组 K, 1 组 V

  Head 1: Q1 ──┐
  Head 2: Q2 ──┤
  ...          ├──▶ 共享 K, V
  Head 32: Q32 ┘

  KV Cache 大小: 1 组 K + 1 组 V = 2 组缓存
  相比 MHA 缩小 32 倍！但精度可能下降。
```

```
GQA - Grouped Query Attention（分组查询注意力，折中方案）:
  把头分成若干组，每组共享一组 K 和 V
  32 个头，8 个 KV 组 → 每 4 个头共享一组 KV

  Group 1: Head1-4   共享 K1, V1
  Group 2: Head5-8   共享 K2, V2
  ...
  Group 8: Head29-32 共享 K8, V8

  KV Cache 大小: 8 组 K + 8 组 V = 16 组缓存
  相比 MHA 缩小 4 倍，精度损失很小。
```

为什么 GQA 对部署如此重要？直接看 KV Cache 显存对比:

```
以 hidden_dim=4096, num_heads=32, head_dim=128 为例
单个 token 的 KV Cache 大小 (FP16):

MHA: 2(KV) × 32(头) × 128(维度) × 2(字节) = 16,384 字节 = 16 KB
GQA-8: 2(KV) × 8(组) × 128(维度) × 2(字节) = 4,096 字节 = 4 KB
MQA: 2(KV) × 1(组) × 128(维度) × 2(字节) = 512 字节 = 0.5 KB

对于 2048 长度序列，32 层模型:
MHA: 16 KB × 2048 × 32 = 1,024 MB = 1 GB （每个请求！）
GQA-8: 4 KB × 2048 × 32 = 256 MB （每个请求）
MQA: 0.5 KB × 2048 × 32 = 32 MB （每个请求）
```

显然，GQA 让同样的显存可以服务更多并发用户，这就是为什么新模型都在用 GQA。

#### 3) 激活函数: SwiGLU vs ReLU vs GELU

```
传统 FFN:    x → Linear → ReLU → Linear → 输出     (2个矩阵)
SwiGLU FFN:  x → (Linear_gate × SiLU) × Linear_up → Linear_down → 输出  (3个矩阵)
```

SwiGLU（Llama, Qwen 使用）效果更好，但 FFN 从 2 个矩阵变成 3 个矩阵，参数量增加约 50%。
为了控制总参数量，intermediate_dim 从 4x 调整到约 2.7x（比如 Llama 的 11008/4096 = 2.69）。

#### 4) 归一化: RMSNorm vs LayerNorm

```
LayerNorm: 减均值，除标准差，乘缩放，加偏置  (4步)
RMSNorm:   除均方根，乘缩放                 (2步)
```

RMSNorm 更简单更快，效果差不多。Llama、Qwen、DeepSeek 都用 RMSNorm。

### 主流模型规格对比

| 规格 | Llama-2-7B | Llama-3-8B | Qwen-2.5-7B | DeepSeek-V2 (236B) |
|------|-----------|-----------|-------------|------------------|
| 参数量 | 6.7B | 8.0B | 7.6B | 236B (21B 激活) |
| 层数 | 32 | 32 | 28 | 60 |
| hidden_dim | 4096 | 4096 | 3584 | 5120 |
| 注意力头数 | 32 | 32 | 28 | 128 |
| KV 头数 | 32 (MHA) | 8 (GQA) | 4 (GQA) | MLA |
| head_dim | 128 | 128 | 128 | 128 |
| FFN 中间维度 | 11008 | 14336 | 18944 | MoE |
| 词表大小 | 32000 | 128256 | 152064 | 102400 |
| 最大上下文 | 4096 | 8192 | 131072 | 128000 |
| 位置编码 | RoPE | RoPE | RoPE | RoPE |
| FFN 激活 | SwiGLU | SwiGLU | SwiGLU | SwiGLU |
| 归一化 | RMSNorm | RMSNorm | RMSNorm | RMSNorm |

**部署视角的关键观察**：
- Llama-2 用 MHA（KV 头=32），Llama-3 升级到 GQA（KV 头=8），KV Cache 缩小 4 倍
- Qwen-2.5 更激进，GQA 只用 4 个 KV 头，KV Cache 更小
- DeepSeek-V2 使用 MLA（Multi-head Latent Attention），是 GQA 的进一步演进，
  KV Cache 压缩比更极端
- 新模型的词表越来越大（32K → 128K → 152K），Embedding 层的显存占比在增加

---

## 九、和推理部署的连接

学完 Transformer 架构，让我们把每个知识点和推理部署建立明确的连接：

### 1) Attention 计算量与序列长度

```
序列长度 n 翻倍:
  ┌─────────────────────────────────────────────────┐
  │  Attention 计算量: 翻 4 倍 (n^2)                │
  │  KV Cache 显存:   翻 2 倍 (n)                   │
  │  总体推理成本:     急剧增长                      │
  └─────────────────────────────────────────────────┘

对应 vLLM 参数: --max-model-len
影响: 设太大 → 显存爆炸, 设太小 → 用户的长文本被截断
决策: 根据实际业务场景的输入长度分布来设定
```

### 2) Prefill vs Decode 的资源特性

```
Prefill (处理用户输入):
  计算密集 (Compute-Bound)
  → GPU 的算力 (TFLOPS) 是瓶颈
  → 对应指标: TTFT (Time To First Token，首 token 延迟)
  → 优化方向: FlashAttention, 更高算力的 GPU

Decode (生成输出):
  访存密集 (Memory-Bound)
  → GPU 的显存带宽 (GB/s) 是瓶颈
  → 对应指标: TPOT (Time Per Output Token，每 token 延迟)
  → 优化方向: KV Cache 优化, Speculative Decoding, 量化
```

### 3) GQA 与 KV Cache

```
MHA (如 Llama-2-7B):
  KV Cache / token / layer = 2 × 32 × 128 × 2 bytes = 16 KB
  → 单请求 4096 token: 16 KB × 4096 × 32 = 2 GB

GQA-8 (如 Llama-3-8B):
  KV Cache / token / layer = 2 × 8 × 128 × 2 bytes = 4 KB
  → 单请求 4096 token: 4 KB × 4096 × 32 = 512 MB

结论: GQA 让同样显存多服务 4 倍并发用户
对应 vLLM 参数: --max-num-seqs (最大并发序列数)
```

### 4) 层数和隐藏维度 = 显存预算

```
显存分配:
  ┌─────────────────────────────────────────┐
  │  模型权重 (固定)                         │
  │  = f(num_layers, hidden_dim, vocab)     │
  │  Llama-2-7B FP16 = 14 GB               │
  ├─────────────────────────────────────────┤
  │  KV Cache (动态)                        │
  │  = f(num_layers, kv_heads, head_dim,    │
  │      max_seq_len, batch_size)           │
  │  会占用剩余显存                          │
  ├─────────────────────────────────────────┤
  │  其他开销 (~1GB)                        │
  └─────────────────────────────────────────┘
  总显存 = GPU HBM 容量 (A100=80GB, A10=24GB)
```

### 5) 头数 = Tensor Parallel 的切分粒度

```
Tensor Parallel 切分 Attention:
  模型: 32 个头
  TP=1: 1 张 GPU 计算 32 个头
  TP=2: 2 张 GPU，每张 16 个头
  TP=4: 4 张 GPU，每张 8 个头
  TP=8: 8 张 GPU，每张 4 个头

约束: num_heads 必须能被 tp_size 整除
     num_kv_heads 也必须能被 tp_size 整除

例如 Qwen-2.5-7B 的 KV 头数=4:
  TP=2 可以 (4/2=2)
  TP=4 可以 (4/4=1)
  TP=8 不行 (4/8=0.5，不是整数)
```

### 速查: 模型配置 → 部署决策

```
拿到一个新模型时的检查清单:

1. 看参数量 → 估算显存需求 → 选择 GPU 型号和数量
2. 看 num_kv_heads → 估算 KV Cache 大小 → 确定 max_num_seqs
3. 看 num_heads → 确定可用的 TP 并行度
4. 看 max_position_embeddings → 确定 max_model_len 上限
5. 看 num_layers → 确定可用的 PP 并行度 (层数必须被 PP 整除)
6. 看 vocab_size → 大词表意味着 Embedding 层更大
```

---

## 十、本章小结

Transformer 是所有大语言模型的底层架构。它的核心是 Self-Attention 机制——让每个 token
都能直接查看序列中所有其他 token 的信息，通过 Q/K/V 三个矩阵实现"查询-匹配-取值"的
过程。Multi-Head Attention 用多个独立的注意力头捕获不同的语言模式。完整的 Transformer
Block 由 Masked Self-Attention、残差连接、LayerNorm 和 FFN 组成，堆叠多个 Block 就构成
了完整模型。自回归生成方式决定了推理分为 Prefill（并行处理输入）和 Decode（逐个生成输出）
两个阶段，这两个阶段的计算特性完全不同，是推理优化的核心切入点。GQA 等架构改进大幅降低
了 KV Cache 的显存开销，让同样的硬件能服务更多用户。

### 关键数字速记

| 项目 | 记住的数字 | 意义 |
|------|----------|------|
| Attention 复杂度 | O(n^2) | 序列长度翻倍，计算量翻 4 倍 |
| Llama-2-7B 层数 | 32 层 | 每层 ~202M 参数 |
| Llama-2-7B hidden_dim | 4096 | head_dim=128, 32 个头 |
| 7B FP16 显存 | 14 GB | 参数量 × 2 字节 |
| 7B INT8 显存 | 7 GB | 参数量 × 1 字节 |
| 7B INT4 显存 | 3.5 GB | 参数量 × 0.5 字节 |
| FFN 中间维度 | ~2.7x hidden | SwiGLU 下，如 4096 → 11008 |
| GQA 缩小倍数 | heads/kv_heads 倍 | Llama-3: 32/8 = KV Cache 缩小 4 倍 |
| Attention 每层参数 | 4 × hidden^2 | Q/K/V/O 四个投影矩阵 |
| FFN 每层参数 | 3 × hidden × inter | SwiGLU: Gate/Up/Down 三个矩阵 |

### Day03 预告

现在你理解了 Transformer 的架构，但推理时实际发生了什么？一个用户请求从输入到输出，
经过了哪些步骤？每一步的瓶颈在哪里？Tokenizer 是什么？KV Cache 初步概念？

Day03 我们将完整追踪一次 LLM 推理的全过程：
**用户输入 → Tokenize → Embedding → 32层Transformer → Sampling → Detokenize → 输出**

每一步做了什么计算、花了多少时间、瓶颈在哪里——这是你作为推理部署工程师最核心的知识。
