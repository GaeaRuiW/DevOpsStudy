# 多卡推理与并行策略

[首页](../README.md) / [课程目录](../CATALOG.md) / [20 大模型推理原理](../CATALOG.md#unit-20) · 第 09 课

> **学习目标**　显存容量、卡间带宽和延迟目标如何影响并行方式？

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · 为什么需要多卡推理](#s01)
- [02 · 并行策略全景](#s02)
- [03 · Tensor Parallel 详解](#s03)
- [04 · Pipeline Parallel 详解](#s04)
- [05 · Data Parallel（推理场景）](#s05)
- [06 · Expert Parallel（MoE 模型）](#s06)
- [07 · NCCL 与通信原语](#s07)
- [08 · 跨节点推理（多机多卡）](#s08)
- [09 · tensor_parallel_size 选型指南](#s09)
- [10 · 常见多卡问题与排查](#s10)
- [11 · 本章小结](#s11)

</details>

<a id="s01"></a>

## 01 · 为什么需要多卡推理

### 单卡装不下

```
模型权重显存（FP16 = 每参数 2 字节）：

  Llama-3-8B    ->  8B x 2 = 16 GB     一张 A100-80G 轻松装下
  Qwen-2.5-14B  -> 14B x 2 = 28 GB     一张 A100 装得下
  Llama-3-70B   -> 70B x 2 = 140 GB    一张 A100 (80GB) 装不下！
  DeepSeek-V3   -> 671B x 2 = 1342 GB  17 张 A100 才够放权重

还没算 KV Cache（20.06）和引擎开销（约 1-2 GB CUDA 上下文）。
```

**类比**：一个 Node 内存不够跑这个 Pod——要么资源瘦身（量化），要么拆分到多 Node（多卡并行）。两个手段经常组合使用（详见 [Device Plugin](../DevOps/kubernetes/Device%20Plugin.md)）。

### 装得下也未必够快

```
Llama-3-70B INT4 量化：35 GB -> 能塞进一张 A100-80GB

但 Decode 延迟取决于搬运权重的时间（20.04 memory-bound）：
  单卡：35 GB / 2039 GB/s = 17.2 ms/step
  4 卡：8.75 GB / 2039 GB/s = 4.3 ms/step + 通信开销
多卡可以降低延迟，但通信开销是代价。
```

### 多卡不一定更快

新手最常踩的坑——以为加卡一定提速：

```
Llama-3-8B (FP16, 16GB) 单卡 vs 双卡：
  TP=1: decode = 8 ms/token
  TP=2: 计算减半 4 ms + AllReduce 通信 ~2 ms = 6 ms/token
  只快 25%，却占了两张卡。两卡各跑独立实例，总吞吐直接翻倍。
```

**核心原则**：能单卡跑就别拆。提吞吐优先 Data Parallel（复制多份），不是 Tensor Parallel（拆模型）。

---

<a id="s02"></a>

## 02 · 并行策略全景

```
1) Tensor Parallel (TP) -- 每一层切开，分给多卡
   ┌────────────────────────────────────┐
   │           Layer N                   │
   │ ┌────────┬────────┬────────┐       │  权重矩阵水平/垂直切分
   │ │ GPU 0  │ GPU 1  │ GPU 2  │       │  每卡算一部分 -> AllReduce
   │ │ 1/3权重 │ 1/3权重 │ 1/3权重 │       │
   │ └────────┴────────┴────────┘       │
   └────────────────────────────────────┘

2) Pipeline Parallel (PP) -- 不同层分给不同卡
   ┌────────┐     ┌────────┐     ┌────────┐
   │ GPU 0  │────>│ GPU 1  │────>│ GPU 2  │
   │ L0-L10 │     │ L11-21 │     │ L22-31 │
   └────────┘     └────────┘     └────────┘

3) Data Parallel (DP) -- 模型复制，请求分流
   ┌──────────┐  ┌──────────┐  ┌──────────┐
   │ Replica 0│  │ Replica 1│  │ Replica 2│
   │ 完整模型  │  │ 完整模型  │  │ 完整模型  │
   └──────────┘  └──────────┘  └──────────┘
   各副本独立，无通信，LB 分发请求

4) Expert Parallel (EP) -- MoE 专用，专家分布多卡
   ┌──────────┐  ┌──────────┐  ┌──────────┐
   │ Expert0-1│  │ Expert2-3│  │ Expert4-5│
   └──────────┘  └──────────┘  └──────────┘
   Router 选专家 -> Token 发往对应 GPU -> All-to-All 通信
```

| 策略 | 使用频率 | 典型场景 | 通信模式 |
|------|---------|---------|---------|
| TP   | 最常用   | 单节点内拆分大模型 | AllReduce / AllGather |
| PP   | 较少用   | 跨节点部署超大模型 | 点对点 Send/Recv |
| DP   | 极常用   | 吞吐扩展 | 无（各副本独立） |
| EP   | MoE 专用 | DeepSeek-V3、Mixtral | All-to-All |

**类比**：TP = 一个大 Pod 拆成多容器共享内存通信；PP = 微服务链式调用 A->B->C；DP = Deployment replicas=3 + LoadBalancer；EP = 按路由规则转发到不同后端。

---

<a id="s03"></a>

## 03 · Tensor Parallel 详解

### 权重矩阵怎么切

```
Y = X * W     (X: 输入, W: 权重, Y: 输出)

按列切分 W（Column Parallel）：
  W = [W0 | W1 | W2 | W3]   分到 4 卡
  GPU k: Yk = X * Wk         每卡要完整 X，只算部分 Y
  合并：Y = [Y0|Y1|Y2|Y3]   -> AllGather 操作

按行切分 W（Row Parallel）：
  W 按行切，X 按列切
  GPU k: Yk = Xk * Wk        每卡算出部分和
  合并：Y = Y0+Y1+Y2+Y3     -> AllReduce 操作
```

### Attention 和 FFN 的切法

Attention 按头切分（天然适合）：

```
Llama-3-70B: 64 Q 头, 8 KV 头 (GQA), TP=4
  GPU 0: Q头 0-15,  KV头 0-1     GPU 1: Q头 16-31, KV头 2-3
  GPU 2: Q头 32-47, KV头 4-5     GPU 3: Q头 48-63, KV头 6-7
```

FFN 按隐藏维度切分：gate/up 按列切，down 按行切。

**GQA 约束**：TP 必须整除 KV 头数。

```
Llama-3-70B 有 8 KV 头: TP=1/2/4/8 可以, TP=3/5/6 不行
这就是为什么 TP 通常是 2 的幂次。
```

### 通信模式：每层 2 次 AllReduce

```
一个 Transformer 层的 TP 执行流程：

  Input (所有 GPU 持有完整输入)
    |
  [Attention 按头切分，各卡独立算]
    |
  === AllReduce #1 ===    合并 Attention 输出
    |
  [FFN 按维度切分，各卡独立算]
    |
  === AllReduce #2 ===    合并 FFN 输出
    |
  Output -> 下一层
```

N 层模型，每个 decode step = 2N 次 AllReduce。

### 实例：Llama-3-70B, TP=4, 4xA100-80G

```
权重：140 GB / 4 = 35 GB/卡（剩 45 GB 给 KV Cache）

通信（每 decode step, batch=32）：
  每次 AllReduce 数据量 = 8192 x 32 x 2 = 512 KB
  80 层 x 2 = 160 次 AllReduce -> 总传输 ~80 MB

  NVLink 600 GB/s: 80MB / 600GB/s = 0.13 ms   可忽略
  PCIe   64 GB/s:  80MB / 64GB/s  = 1.25 ms   显著影响延迟
                   加上 160 次启动延迟，实际更高
```

### 铁律：TP 必须在 NVLink 互连的 GPU 间使用

```
┌────────────┬──────────────┬──────────────────┐
│            │   NVLink     │   PCIe Gen4/5    │
├────────────┼──────────────┼──────────────────┤
│ A100       │  600 GB/s    │  64 GB/s         │
│ H100       │  900 GB/s    │  128 GB/s        │
│ 带宽比      │              │  NVLink 约 7-9x  │
│ TP=4 开销   │  ~0.13 ms    │  ~1.25 ms        │
└────────────┴──────────────┴──────────────────┘
```

怎么确认互连类型：

```bash
nvidia-smi topo -m
# NV12 = NVLink 12 通道  -> TP 放心用
# PIX  = PCIe 同交换器    -> TP 效率低
# SYS  = 跨 NUMA         -> 更慢，别用 TP
```

---

<a id="s04"></a>

## 04 · Pipeline Parallel 详解

### 按层分配

```
Llama-3-70B (80 层), PP=4:
  GPU 0: Layer  0-19   GPU 1: Layer 20-39
  GPU 2: Layer 40-59   GPU 3: Layer 60-79

数据流：Input -> GPU0 -> GPU1 -> GPU2 -> GPU3 -> Output
通信：仅相邻 GPU 之间传一次 hidden_state（点对点）
  数据量 = 8192 x 32 x 2 = 512 KB/次, 仅 3 次/step
  远小于 TP 的 160 次 AllReduce
```

### 致命缺陷：流水线气泡

```
单请求场景下（PP=4）：

时间 -->
GPU 0: [计算 L0-19] [空闲.......] [空闲.......] [空闲.......]
GPU 1: [空闲.......] [计算 L20-39] [空闲.......] [空闲.......]
GPU 2: [空闲.......] [空闲.......] [计算 L40-59] [空闲.......]
GPU 3: [空闲.......] [空闲.......] [空闲.......] [计算 L60-79]

每卡只有 1/4 时间在干活！这就是流水线气泡 (Pipeline Bubble)。
训练（详见 千卡AI训练集群调度）和离线批处理可以用微批次填充流水线，但在线推理很难凑够。
```

**类比**：微服务调用链 A->B->C->D，每个 5ms，总延迟 20ms 不是 5ms。

### PP 适用场景

| 场景 | 是否适合 PP | 原因 |
|------|-----------|------|
| 单节点内多卡 | 不适合 | 有 NVLink，用 TP 更好 |
| 跨节点部署 | 适合 | PP 通信量小，容忍低带宽 |
| 在线实时推理 | 不太适合 | 气泡增大延迟 |
| 离线批处理 | 可以 | 大 batch 填充流水线 |
| 超大模型(8卡不够) | 必须用 | TP=8 后只能跨节点 PP |

---

<a id="s05"></a>

## 05 · Data Parallel（推理场景）

DP 在推理场景下就是"开多个副本"，最简单的策略：

```
             ┌──────────┐
             │    LB    │  (LiteLLM / Nginx / K8s Service)
             └────┬─────┘
        ┌─────────┼─────────┐
        v         v         v
   ┌────────┐ ┌────────┐ ┌────────┐
   │ vLLM#0 │ │ vLLM#1 │ │ vLLM#2 │   各副本完全独立
   │ GPU0,1 │ │ GPU2,3 │ │ GPU4,5 │   零通信开销
   │ (TP=2) │ │ (TP=2) │ │ (TP=2) │   吞吐线性扩展
   └────────┘ └────────┘ └────────┘
```

```
优点：零通信 / 吞吐线性扩展 / 部署简单(K8s replicas=N) / 故障隔离
缺点：每副本都要完整模型显存 / 不降低单请求延迟 / KV Cache 不共享
```

```bash
# 实际部署：多 vLLM 进程各用不同 GPU
CUDA_VISIBLE_DEVICES=0,1 python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3-70B --tensor-parallel-size 2 --port 8000
CUDA_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3-70B --tensor-parallel-size 2 --port 8001
# 或 K8s Deployment replicas=N，每 Pod 请求 2 GPU，Service 负载均衡
```

**核心原则**：TP 降延迟（一个请求多卡加速），DP 提吞吐（多副本并行处理）。两者可以组合。

---

<a id="s06"></a>

## 06 · Expert Parallel（MoE 模型）

### MoE 简介

```
传统 Dense 模型（Llama）：每 Token 经过全部 FFN 权重
MoE 模型（DeepSeek-V3, Mixtral）：FFN 替换为多个"专家"子网络，
  每 Token 只激活一小部分专家

DeepSeek-V3: 总参数 671B，每 Token 激活 ~37B（256 个专家选 8 个）
  -> 知识量巨大，计算量却和 70B Dense 模型相当
```

```
MoE 层结构：

  Input -> [Router 门控] -> 选中专家 -> 各专家独立计算 -> 加权合并 -> Output
```

### EP 怎么做

```
DeepSeek-V3, 256 专家, EP=8:
  GPU 0: Expert 0-31    GPU 1: Expert 32-63   ...   GPU 7: Expert 224-255

推理流程：
  1. Router 选中 Expert 5 (GPU0) 和 Expert 100 (GPU3)
  2. Token 隐藏状态发送到 GPU0 和 GPU3
  3. 对应 GPU 计算专家输出
  4. 结果发回，加权合并

通信模式：All-to-All（每卡可能向任何其他卡收发 Token）
```

**部署注意**：不是所有推理引擎都支持 EP。部署 MoE 模型前确认 vLLM/SGLang 版本支持情况，可能需要 TP+EP 组合。

---

<a id="s07"></a>

## 07 · NCCL 与通信原语

NCCL（NVIDIA Collective Communications Library）是多 GPU 通信的核心库。推理引擎通过 NCCL 发起集合通信，NCCL 自动选择最优路径（NVLink/PCIe/RDMA）。关于 NCCL 底层和 RDMA 集成，参见 [RDMA与RoCEv2](../DevOps/网络/RDMA与RoCEv2.md) 第五节。

**类比**：NCCL 之于 GPU 通信，就像 CNI 之于 K8s 网络——通过抽象层操作，不直接碰硬件。

### 核心通信原语（带 ASCII 示意）

```
1) AllReduce -- TP 核心操作：各卡部分结果求和，结果广播到所有卡
   GPU0:[1,2]  GPU1:[3,4]  GPU2:[2,3]  GPU3:[4,5]
     ====>  每卡都得到 [10, 14]

2) AllGather -- 各卡有一部分，拼成完整数据广播到所有卡
   GPU0:[A]  GPU1:[B]  GPU2:[C]  GPU3:[D]
     ====>  每卡都得到 [A,B,C,D]

3) ReduceScatter -- 规约后分散，每卡只拿结果的一块
   与 AllGather 组合等价于 AllReduce，中间可节省显存

4) All-to-All -- MoE/EP 专用：每卡向每个其他卡发送不同数据
   GPU0:[A0,A1,A2,A3]  ->  GPU0 收到 [A0,B0,C0,D0]
   GPU1:[B0,B1,B2,B3]  ->  GPU1 收到 [A1,B1,C1,D1]
   ...（矩阵转置式的全交换）

5) Send/Recv -- PP 专用：相邻 GPU 点对点传输
```

### 并行策略与原语对应

```
+-------------------+-----------------+--------------------------+
| 并行策略           | 通信原语         | 通信频率                  |
+-------------------+-----------------+--------------------------+
| Tensor Parallel   | AllReduce/Gather | 每层 2 次（极频繁）        |
| Pipeline Parallel | Send/Recv       | 每层边界 1 次（低频）       |
| Expert Parallel   | All-to-All      | 每 MoE 层 2 次（进出各一） |
| Data Parallel     | 无              | 推理时零通信               |
+-------------------+-----------------+--------------------------+
```

### 通信性能取决于互连带宽

```
带宽层级：
  节点内 NVLink/NVSwitch:  600-900 GB/s
  节点内 PCIe Gen4/5:      64-128 GB/s
  跨节点 RDMA (400Gbps):   ~50 GB/s
  跨节点 TCP:              ~10 GB/s
  --> 节点内 vs 跨节点差距：10-50 倍！
```

---

<a id="s08"></a>

## 08 · 跨节点推理（多机多卡）

### 什么时候需要跨节点

单节点通常最多 8 GPU。8 卡装不下才跨节点：

```
Llama-3-70B  FP16 140GB:  8xA100 TP=8 每卡 17.5GB -> 单节点够
Llama-3-405B FP16 810GB:  8xA100 TP=8 每卡 101GB  -> 单卡放不下，需 2+ 节点
DeepSeek-V3  FP16 1342GB: 需 3+ 节点
```

### 带宽鸿沟

这是 [RDMA与RoCEv2](../DevOps/网络/RDMA与RoCEv2.md) 中已深入理解的领域：

```
NVLink (A100):  600 GB/s          节点间 RDMA 400G: ~50 GB/s
带宽比 = 600/50 = 12x            跨节点做 TP（每层 2x AllReduce）极低效
```

### 黄金法则：节点内 TP，节点间 PP

```
4 节点 x 8 GPU 部署 Llama-3-405B:

  节点0 (GPU0-7): TP=8, Layer  0-30    节点1 (GPU0-7): TP=8, Layer 31-61
  节点2 (GPU0-7): TP=8, Layer 62-92    节点3 (GPU0-7): TP=8, Layer 93-126

  节点内 TP: NVLink 高频 AllReduce -> 需要 600 GB/s, NVLink 满足
  节点间 PP: RDMA 低频点对点 -> 仅 3 次/step, 50 GB/s 足够

拓扑：
  Node 0 (NVSwitch)  <=== RDMA/IB ===>  Node 1 (NVSwitch)
  Node 2 (NVSwitch)  <=== RDMA/IB ===>  Node 3 (NVSwitch)
       TP=8 内部                PP=4 跨节点
```

### 跨节点网络检查清单

部署前参考 [RDMA与RoCEv2](../DevOps/网络/RDMA与RoCEv2.md) 笔记确认：

```bash
# 1. RDMA 可用？
ibstat; ibv_devinfo; ib_write_bw

# 2. GPUDirect RDMA 启用？
nvidia-smi topo -m              # GPU-NIC 同 NUMA node？
lsmod | grep nvidia_peermem     # peermem 模块加载？

# 3. 无损网络配置？（RoCEv2）
mlnx_qos -i <iface>            # PFC 配置 -> 参见 [[RDMA与RoCEv2]] 7.2 节

# 4. NCCL 环境变量
NCCL_IB_DISABLE=0               # 启用 IB
NCCL_NET_GDR_LEVEL=5            # GPUDirect RDMA
NCCL_IB_HCA=mlx5                # HCA 设备
NCCL_DEBUG=INFO                 # 调试日志

# 5. 如果 TCP 回退（无 RDMA）：带宽降 4x，延迟升 10x，跨节点 TP 不可用
```

### 跨节点前先考虑替代方案

```
决策优先级：
  1. 能量化就量化（20.05）: 70B FP16 140GB -> INT4 35GB 单卡搞定
  2. 能用更小模型就换
  3. 实在不行才跨节点，TP 节点内 + PP 跨节点
```

---

<a id="s09"></a>

## 09 · tensor_parallel_size 选型指南

### 决策树

```
模型 FP16 大小 = M GB，单卡可用显存 = G GB

     M <= G ?  --是--> TP=1（最优）
        |否
     M <= 2G ? --是--> TP=2（需 NVLink）
        |否
     M <= 4G ? --是--> TP=4（需 NVLink）
        |否
     M <= 8G ? --是--> TP=8（单节点上限）
        |否
     跨节点 TP=8 + PP（或先试量化！）
```

### 约束条件

```
1. TP 必须整除 num_kv_heads（GQA 模型）和 num_attention_heads
   Llama-3-70B: 8 KV 头 -> TP 最大 = 8
2. TP 卡之间必须有 NVLink
3. TP 越大通信开销越大（TP=8 有 7 个通信对 vs TP=2 只有 1 个）
```

### 常见模型选型速查表

```
+--------------------+----------+--------+------------------+------------------+
|      模型           | FP16大小 | KV头数 | A100-80G 推荐     | H100-80G 推荐     |
+--------------------+----------+--------+------------------+------------------+
| Llama-3-8B         |  16 GB   |   8    | TP=1             | TP=1             |
| Qwen-2.5-14B       |  28 GB   |   8    | TP=1             | TP=1             |
| Llama-3-70B        | 140 GB   |   8    | TP=4 (或 TP=2+Q) | TP=2             |
| Qwen-2.5-72B       | 144 GB   |   8    | TP=4 (或 TP=2+Q) | TP=2             |
| Llama-3-405B       | 810 GB   |   8    | 2节点 TP=8+PP=2  | 2节点 TP=8+PP=2  |
| DeepSeek-V3 (MoE)  | 1342 GB  |  128   | 多节点 TP+EP     | 多节点 TP+EP     |
+--------------------+----------+--------+------------------+------------------+
说明："TP=2+Q" = TP=2 + INT4/INT8 量化
     H200 有 141GB 显存，70B 可 TP=1+量化
```

### vLLM / SGLang 参数

```bash
# vLLM 单节点
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3-70B-Instruct \
    --tensor-parallel-size 4 --gpu-memory-utilization 0.9

# SGLang
python -m sglang.launch_server \
    --model meta-llama/Llama-3-70B-Instruct --tp 4 --port 8000

# 跨节点 (vLLM + Ray)
ray start --head                              # head 节点
ray start --address=<head_ip>:6379            # worker 节点
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3-405B-Instruct \
    --tensor-parallel-size 8 --pipeline-parallel-size 4
```

---

<a id="s10"></a>

## 10 · 常见多卡问题与排查

### TP=2 反而比 TP=1 慢

```
原因：GPU 间是 PCIe 不是 NVLink，通信开销 > 计算收益
排查：nvidia-smi topo -m  看 NV* 还是 PIX/SYS
解决：小模型用 TP=1 + DP 扩展吞吐；需要低延迟考虑量化而非加卡
```

### NCCL 超时启动失败

```
报错：RuntimeError: NCCL communicator was aborted due to timeout

排查清单：
  1. echo $CUDA_VISIBLE_DEVICES; nvidia-smi     # GPU 可见？
  2. export NCCL_SOCKET_IFNAME=eth0              # 网卡对吗？
  3. export NCCL_DEBUG=INFO                      # 看详细日志
  4. iptables -L -n | grep DROP                  # 防火墙拦了？
  5. nvidia-smi topo -m                          # GPU 互相可见？
  6. 跨节点: ibstat; ibv_devinfo                 # RDMA 正常？
     -> 参见 RDMA与RoCEv2 7.1 节
```

### TP=4 吞吐不是 TP=1 的 4 倍

```
这是正常的！区分两个维度：
  延迟：TP=4 降低单请求延迟（约 2.5-3x，受通信开销限制）
  吞吐：TP=4 用 4 卡处理一个请求，不增加总吞吐
        同样 4 卡做 DP（4 个 TP=1 实例）吞吐翻 4 倍

结论：要延迟用 TP，要吞吐用 DP
```

### 跨节点推理极慢

```
排查步骤：
  1. NCCL_DEBUG=INFO 看日志: "NET/IB" = RDMA | "NET/Socket" = TCP 回退(慢10x)
  2. lsmod | grep nvidia_peermem   # GPUDirect RDMA 是否启用
  3. mlnx_qos / ethtool -S        # PFC/ECN 无损网络配置（RoCEv2）
  4. nvidia-smi topo -m            # GPU 和 NIC 在同一 NUMA node？
  5. 能否量化/换小模型避免跨节点？
  -> 详见 RDMA与RoCEv2 7.2 节
```

### 速查表

```
+---------------------------+----------------------------+-----------------------+
| 现象                       | 最可能原因                  | 解决方案               |
+---------------------------+----------------------------+-----------------------+
| TP=2 比 TP=1 慢            | PCIe 互连非 NVLink         | TP=1 + 量化/DP        |
| NCCL timeout              | 网卡/防火墙/RDMA 未启用     | 检查网络+NCCL_DEBUG   |
| TP=N 吞吐没翻 N 倍         | TP 降延迟不提吞吐           | 吞吐需求用 DP         |
| 跨节点极慢                  | TCP 回退/RDMA 未配好       | 配 RDMA+GPUDirect    |
| 显存 OOM                   | KV Cache 爆了              | 调 gpu-memory-util   |
| PP 下 GPU 利用率低          | 流水线气泡                  | 增大 batch / 改用 TP  |
+---------------------------+----------------------------+-----------------------+
```

---

<a id="s11"></a>

## 11 · 本章小结

```
+------------------------------------------------------------------+
|                      多卡推理核心要点                                |
+------------------------------------------------------------------+
|                                                                  |
| 1. 不得已才多卡：能单卡跑就别拆，通信开销是实实在在的代价            |
|                                                                  |
| 2. TP 是推理首选：每层权重切分到多卡，需 NVLink 高带宽互连          |
|    每层 2 次 AllReduce, PCIe 上做 TP 得不偿失                     |
|                                                                  |
| 3. PP 用于跨节点：按层分配，通信量小可容忍低带宽                    |
|    代价是流水线气泡，单请求场景 GPU 利用率低                       |
|                                                                  |
| 4. DP 用于吞吐扩展：复制多份零通信，最简单可靠                     |
|                                                                  |
| 5. EP 是 MoE 专用：专家分布多卡，All-to-All 通信                  |
|                                                                  |
| 6. 跨节点黄金法则：节点内 TP (NVLink) + 节点间 PP (RDMA)          |
|    确认 RDMA/GPUDirect 配好，否则 TCP 退化慢 10 倍                |
|                                                                  |
| 7. TP 选型口诀：能 1 不 2, 能 2 不 4; 必须整除 KV 头数;           |
|    必须在 NVLink 卡之间使用                                       |
|                                                                  |
+------------------------------------------------------------------+
```

---

[← 上一篇 · 连续批处理与请求调度](Day08-Continuous%20Batching与调度.md) · [本单元目录](../CATALOG.md#unit-20) · [下一篇 · FlashAttention、前缀缓存与投机解码 →](Day10-高级推理优化技术.md)
