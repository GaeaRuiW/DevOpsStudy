# Day 13 / 15

## 性能测试与瓶颈分析 —— 用数据说话的调优方法论

> **关键词**：GenAI-Perf / vLLM Benchmark / 测试矩阵 / TTFT / TPOT / tokens/sec / 瓶颈定位 / Benchmark 报告
> **前置知识**：[[Day03-LLM推理全链路]]、[[Day04-GPU架构与计算原理]]、[[Day11-推理引擎部署实战]]、[[DCGM与GPU可观测]]
> **和部署的关系**：不做 benchmark 就说"性能好"是耍流氓。这一天教你用标准工具测、用正确方法分析、用可复现报告说服人。

---

## 一、为什么 benchmark 是推理部署的核心技能

### 1.1 没有 benchmark vs 有 benchmark

    没有 benchmark 的工程师：
    "我部署了 vLLM，试了几个问题，感觉挺快的。"

    有 benchmark 的工程师：
    "4xA100-80G / Qwen2.5-72B-AWQ / vLLM 0.8.5 / TP4
     输入 512 / 输出 256 场景下：
     并发 32 时 TTFT P99 = 120ms, TPOT P50 = 18ms
     吞吐 2850 tok/s, KV Cache 75%, GPU Util 82%
     建议：可支撑到并发 48，超过后 P99 明显退化。"

凭感觉做不了任何严肃的工程决策：

    - 选型：vLLM 和 SGLang 到底谁快？快多少？在什么场景下快？
    - 调参：max_num_seqs 从 64 改到 128，是变好还是变差？
    - 扩容：客户要求 200 并发，需要几张卡？
    - 交付：给客户的性能报告怎么写？
    - 回归：模型升级后性能有没有退化？

### 1.2 benchmark 在工作流中的位置

    +----------+     +-----------+     +----------+     +-----------+
    | 引擎选型 | --> | 部署配置  | --> | 压测验证 | --> | 参数调优  |
    +----------+     +-----------+     +----------+     +-----------+
                                            |                |
                                            v                v
                                       +-----------+   +-----------+
                                       | 瓶颈分析  |   | 再次压测  |
                                       +-----------+   +-----------+
                                            |                |
                                            v                v
                                       +-----------+   +-----------+
                                       | 调优方案  |   | 报告交付  |
                                       +-----------+   +-----------+

类比：你不会在没有压测的情况下就把微服务上线（参考 [[百万并发秒杀系统]]），LLM 推理也一样。

---

## 二、推理性能指标体系

LLM 请求的"工作量"差异巨大（输入 100 vs 10000 tokens），不能套用传统 Web 指标。

### 2.1 请求侧指标（Request-side Metrics）

    +--- 一个完整请求的时间线 ------------------------------------+
    |                                                             |
    |  [排队] [Prefill] [Decode token 1] [token 2] ... [token N]  |
    |  <---->  <------>  <------->                                 |
    |  queue    prefill   TPOT (每个 token 的生成时间)             |
    |  wait     time                                               |
    |  <------------>                                              |
    |      TTFT (首 token 延迟)                                    |
    |  <-------------------------------------------------------->  |
    |                    E2E Latency (端到端延迟)                   |
    +--------------------------------------------------------------+

    TTFT (Time To First Token)
      从请求到达到第一个 token 返回的时间 = 排队等待 + Prefill 计算
      对流式场景极其重要：用户看到第一个字要等多久？

    TPOT (Time Per Output Token)
      输出 token 的平均生成间隔 = (E2E - TTFT) / (output_tokens - 1)
      决定用户感知的"打字速度"

    ITL (Inter-Token Latency)
      每两个相邻 token 之间的实际间隔（逐个记录，非平均）
      ITL 方差大 = 有卡顿

    E2E Latency
      从请求发送到最后一个 token 返回的总时间，非流式场景最重要

    Output tokens/sec（输出吞吐量）
      整个系统每秒生成的 output token 总数（所有请求合计），衡量系统"产能"

    Input tokens/sec（输入处理速率）
      系统每秒处理的 input token 总数，反映 Prefill 能力

    百分位指标
      P50 = 中位数 / P95 = 95% 在此之内 / P99 = 99% 在此之内
      生产环境关注 P95/P99，平均值会掩盖长尾问题

### 2.2 引擎侧指标（Engine-side Metrics）

来自推理引擎本身（如 vLLM 的 /metrics 端点）：

    Batch Size        当前正在一起处理的请求数，反映资源利用效率
    KV Cache Util     已分配 Block / 总 Block，理想范围 60%-85%
    Waiting/Running   队列中等待 / 正在处理的请求数
    Swapped           被换出到 CPU 内存的请求数（有 = 显存压力大）
    Preemption Count  抢占次数，多 = KV Cache 严重不足 = 性能抖动

### 2.3 硬件侧指标（Hardware-side Metrics）

    GPU Utilization   nvidia-smi GPU-Util，反映计算单元忙碌程度
    GPU Memory        模型参数 + KV Cache + 临时缓冲 = 总显存使用
    GPU Temp/Power    A100 超过 83 度开始降频；功耗接近 TDP = 满负荷
    CPU Usage         tokenizer 编解码 + API 服务器消耗 CPU
    Network I/O       多卡 AllReduce 通信，NVLink vs PCIe 差异巨大（详见 [[RDMA与RoCEv2]]）

### 2.4 为什么 QPS 对 LLM 推理没有意义

    请求 A：输入 50 tokens，输出 20 tokens    --> 工作量小
    请求 B：输入 8000 tokens，输出 4000 tokens --> 工作量巨大

    10 个请求 A + 1 个请求 B，QPS = 11 / 总时间 --> 毫无意义
    请求 B 的资源消耗可能是请求 A 的 100 倍

正确做法：用 tokens/sec 衡量吞吐量，同时标注输入/输出长度分布。

---

## 三、标准 benchmark 工具

### 3.1 GenAI-Perf（NVIDIA 出品）

基于 Triton perf_analyzer，支持任何 OpenAI 兼容 API。

    # 安装
    pip install genai-perf

    # 基本用法
    genai-perf profile \
      --model qwen2.5-72b \
      --backend openai-chat \
      --endpoint-type chat \
      --url localhost:8000 \
      --concurrency 16 \
      --synthetic-input-tokens-mean 512 \
      --output-tokens-mean 256 \
      --streaming

    关键参数：
      --concurrency     并发数（可写多值：1,4,8,16,32）
      --streaming       启用流式（测量 TTFT 和 ITL）
      --num-requests    总请求数

    输出：Request/Output Throughput, TTFT/ITL/Latency 的 P50/P95/P99

优点：报告格式规范，支持多并发一次跑完。
缺点：依赖 perf_analyzer，安装环境稍重。

### 3.2 vLLM 自带 benchmark 脚本

    # benchmark_serving.py -- 在线服务压测
    python benchmarks/benchmark_serving.py \
      --backend vllm \
      --model Qwen/Qwen2.5-72B-Instruct-AWQ \
      --base-url http://localhost:8000 \
      --dataset-name random \
      --random-input-len 512 \
      --random-output-len 256 \
      --num-prompts 200 \
      --request-rate 10 \
      --concurrency 32

    关键参数：
      --request-rate    每秒发送请求数（inf = 尽快发送）
      --dataset-name    数据集（random / sharegpt / sonnet）

    # benchmark_throughput.py -- 离线吞吐量
    python benchmarks/benchmark_throughput.py \
      --model Qwen/Qwen2.5-72B-Instruct-AWQ \
      --input-len 512 --output-len 256 \
      --num-prompts 100 --tensor-parallel-size 4

    不走 HTTP API，直接调用引擎接口，测量"引擎裸性能"。

### 3.3 SGLang benchmark

    python -m sglang.bench_serving \
      --backend sglang \
      --base-url http://localhost:30000 \
      --dataset-name random \
      --random-input-len 512 --random-output-len 256 \
      --num-prompts 200 --request-rate 10

参数与 vLLM benchmark_serving.py 高度兼容，方便做引擎对比。

### 3.4 自定义脚本

什么时候需要自己写：
- 使用客户真实数据集（合成数据不能代表真实分布）
- 参数矩阵自动化（多组 max_num_seqs / max_model_len 组合）
- 格式化报告生成（自动生成 Markdown 报告和图表）
- CI 回归测试（引擎升级后自动跑 benchmark，对比历史数据）

    自定义脚本的典型结构：

    benchmark_runner.sh
    +-- 启动推理引擎（等待 ready）
    +-- 运行 warm-up 请求（丢弃结果）
    +-- for concurrency in 1 4 8 16 32 64; do
    |     benchmark_serving.py --concurrency $concurrency
    |     收集 GPU 指标 + 引擎指标 --> 保存 JSON
    |   done
    +-- 合并 JSON --> 生成 Markdown 报告

核心原则："标准工具保证测得准，自定义脚本保证测得勤。"

---

## 四、测试矩阵设计

### 4.1 矩阵维度

    输入长度: 128(短问答) / 512(中等) / 2048(长文档) / 8192(超长上下文)
    输出长度: 128(简短) / 256(中等) / 1024(详细) / 2048(长篇)
    并发数:   1(基线) / 4(轻) / 8(中) / 16(较高) / 32(高) / 64(压力)

### 4.2 标准测试场景

    +----------+---------+---------+-------------+------------------+
    | 场景     | 输入    | 输出    | 并发        | 测试目标         |
    +----------+---------+---------+-------------+------------------+
    | 短问答   | 128     | 128     | 1/8/32/64   | 延迟基线         |
    | 长输入   | 4K/8K   | 256     | 1/8/16      | Prefill 压力     |
    | 长输出   | 512     | 2K/4K   | 1/8/16      | Decode 压力      |
    | 混合     | 真实    | 真实    | 逐步加压    | 生产模拟         |
    | 离线批量 | 固定    | 固定    | 最大        | 最大吞吐         |
    +----------+---------+---------+-------------+------------------+

业务对应：

    短问答 --> 聊天/客服，关注 TTFT + TPOT 在高并发下的表现
    长输入 --> RAG/文档摘要，关注 TTFT（prefill 大量 token 耗时）
    长输出 --> 代码生成/写作，关注 TPOT 和总吞吐
    混合   --> 生产模拟（ShareGPT 数据集），关注 P95/P99 稳定性
    离线   --> 数据标注/批量翻译，只关注 tokens/sec

### 4.3 矩阵不需要跑满

全排列 = 4 x 4 x 6 = 96 组。实际策略：先跑 5 个标准场景，再按业务需求展开。

---

## 五、压测步骤（标准流程）

### 5.1 六步流程

    Step 1: 冒烟测试
      发 1 个请求，验证服务正常返回、输出无乱码、流式正常。
      不要在服务有问题时跑压测。

    Step 2: 单请求基线（并发=1）
      测量无竞争下的 TTFT 和 TPOT，这是性能的理论最优值。

    Step 3: 固定输入输出，逐步加压
      并发: 1 --> 4 --> 8 --> 16 --> 32 --> 64
      每级记录: TTFT/TPOT (P50/P95/P99) / tok/s / GPU Util / KV Cache%

    Step 4: 寻找拐点
      吞吐量
      (tok/s)     ______.-------.
                 /                \
                /                  \
               /       拐点         \
              /                      \
      ------+--------+--------+------+--->  并发数
            8       16       32     64

      拐点 = 吞吐饱和 或 P99 急剧上升的并发级别
      拐点之前 = 安全区域，拐点之后 = 过载区域

    Step 5: 调参验证
      根据瓶颈分析调整参数，重新跑 Step 3-4。

    Step 6: 撰写报告
      整理所有数据，形成标准化 benchmark 报告。

### 5.2 关键注意事项

    Warm-up（预热）
      前 5-10 个请求可能偏慢（CUDA JIT、内存池初始化），丢弃后再正式测量。

    重复测试
      每组参数至少跑 3 次，报告中位数和范围。
      3 次差异 > 10% 说明系统不稳定，需排查。

    请求数量
      每个并发级别至少 100 个请求（最好 200+），否则 P99 没有统计意义。

    隔离环境
      压测时不要有其他 GPU/IO/网络密集任务。类比：压测时不要同时跑 Jenkins。

---

## 六、瓶颈定位方法论

### 6.1 诊断决策树

    TTFT 过高？
    |
    +-- 检查 Waiting 队列
    |   +-- 排队长 --> 请求太多，处理不过来
    |   |   +-- 扩容 / 降低并发上限 / 增大 max_num_seqs
    |   +-- 排队短 --> Prefill 本身慢
    |       +-- 输入很长(4K+)? --> 正常，启用 Chunked Prefill
    |       +-- 输入不长仍慢?  --> 检查 GPU Util、多卡通信、CPU 瓶颈
    |
    TPOT 过高？
    |
    +-- 检查 GPU 利用率
    |   +-- 高(>85%) --> 计算瓶颈（decode 阶段少见）
    |   |   +-- batch 太大？开了不必要的 logprobs？
    |   +-- 中低(<70%) --> 内存带宽瓶颈（decode 常见）
    |       +-- batch 太小? --> 增大 max_num_seqs
    |       +-- HBM 带宽瓶颈? --> 量化(AWQ/GPTQ/FP8)减少数据搬运
    |       +-- 多卡通信开销大? --> NVLink vs PCIe，减少 TP 度数
    |
    总吞吐量过低？
    |
    +-- Batch size 太小 --> 增大 max_num_seqs
    +-- KV Cache 接近 100% --> 显存瓶颈，量化/减 max_model_len
    +-- GPU Util 低 --> 请求速率不够 / 引擎调度问题
    +-- Preemption 频繁 --> KV Cache 抢占，减 max_num_seqs 或加显存

### 6.2 瓶颈类型速查表

    +----------------+------------------+---------------------------+
    | 瓶颈类型       | 典型表现         | 典型解决方案              |
    +----------------+------------------+---------------------------+
    | 计算瓶颈       | GPU Util 高      | 量化 / 减小 batch /      |
    | (Compute)      | SM 占用率高      | 增加算力                  |
    +----------------+------------------+---------------------------+
    | 显存带宽瓶颈   | GPU Util 中低    | 量化减少数据量 /          |
    | (Memory BW)    | TPOT 随 batch    | 增大 batch 提高计算密度   |
    |                | 增大而改善       |                           |
    +----------------+------------------+---------------------------+
    | 显存容量瓶颈   | KV Cache 满      | 量化 / 减 max_model_len   |
    | (Memory Cap)   | Preemption 频繁  | 加显存 / 加卡             |
    +----------------+------------------+---------------------------+
    | 网络瓶颈       | 多卡效率低       | NVLink / 减少 TP 度数     |
    | (Network)      | AllReduce 耗时   | 优化 NCCL 配置            |
    +----------------+------------------+---------------------------+
    | CPU 瓶颈       | CPU Util 高      | 优化 tokenizer / 增加     |
    | (CPU)          | GPU 等 CPU       | API server worker 数      |
    +----------------+------------------+---------------------------+

核心原则：先诊断瓶颈类型，再对症下药（系统层排查可参考 [[Linux网络与系统排障]]）。不要无脑改 max_num_seqs。

---

## 七、常见瓶颈场景与解决方案

### 场景 1：GPU Util 30%，吞吐量低

    原因：并发不够，GPU 在"等活干"
    诊断：curl /metrics | grep running_requests  --> 数值很小
    解决：增大并发 / 增大 max_num_seqs / 检查网关是否限流

### 场景 2：GPU Util 90%，但 TPOT 过高

    原因：Batch 太大，每个 decode step 处理太多请求
    权衡：吞吐量可能不低，但单个用户体验差
    解决：减小 max_num_seqs（牺牲吞吐换延迟）
          在线对话 --> 优先 TPOT / 离线批量 --> 优先吞吐

### 场景 3：TTFT 周期性飙升

    原因：长 prompt 的 prefill 阻塞整个 batch
    诊断：TTFT 分布呈双峰（大部分低、少数极高）
    解决：启用 Chunked Prefill（--enable-chunked-prefill）
          把长 prefill 拆成小块与 decode 交替执行

### 场景 4：性能随时间衰减

    可能原因：
      GPU 温度过高降频 --> nvidia-smi -q -d TEMPERATURE,PERFORMANCE
                          P0=最高性能, P2=已降频 --> 改善散热
      内存泄漏         --> 监控显存/内存随时间变化 --> 升级引擎/定期重启
      KV Cache 碎片化  --> 长时间分配/释放导致碎片 --> 定期重启

### 场景 5：多卡性能不及预期

    4 卡 TP 吞吐量不到单卡 2 倍（理论应接近 4 倍）

    原因 1：PCIe 而非 NVLink --> nvidia-smi topo -m 检查拓扑
    原因 2：NCCL 配置问题   --> NCCL_DEBUG=INFO 检查通信算法
    原因 3：TP 度数过大     --> 小模型 TP=4 通信开销 > 计算收益，试 TP=2

---

## 八、Benchmark 报告模板

### 8.1 报告十要素

    1. 测试环境：GPU 型号x数量/CPU/内存/NVLink or PCIe/OS/Driver/CUDA
    2. 模型信息：名称/版本(commit)/参数规模/量化方式
    3. 引擎配置：名称/版本/完整启动命令/关键参数
    4. 测试工具：名称/版本/完整测试命令
    5. 测试数据集：合成(长度分布) 或 真实(来源/样本数/长度统计)
    6. 测试结果（示例表格）：

    条件: Input=512, Output=256, Qwen2.5-72B-AWQ, TP=4

    +------+----------+----------+----------+----------+---------+-------+
    | 并发 | TTFT P50 | TTFT P99 | TPOT P50 | TPOT P99 | tok/s   | GPU%  |
    |      | (ms)     | (ms)     | (ms)     | (ms)     |         |       |
    +------+----------+----------+----------+----------+---------+-------+
    |   1  |    35    |    38    |    16    |    18    |    62   |  15   |
    |   4  |    37    |    42    |    17    |    20    |   235   |  38   |
    |   8  |    40    |    55    |    18    |    22    |   444   |  55   |
    |  16  |    48    |    75    |    19    |    25    |   842   |  72   |
    |  32  |    65    |   120    |    20    |    28    |  1600   |  82   |
    |  64  |   150    |   380    |    24    |    42    |  2680   |  91   |
    +------+----------+----------+----------+----------+---------+-------+

    7. 趋势分析：TTFT/TPOT/吞吐随并发变化趋势，标注拐点
    8. 瓶颈分析：并发 32 后 P99 退化，GPU 82% 未到计算瓶颈，KV 75% 有余量
    9. 建议：生产并发上限 32-40 / 更高吞吐需加卡 / 启用 Chunked Prefill
    10. 可复现性：完整启动命令 + 测试命令 + 环境搭建步骤 + 数据集获取方式

### 8.2 核心原则

    "别人无法复现的 benchmark，价值为零。"

    - 不能只说"4xA100" --> 要说明 40G/80G、SXM/PCIe
    - 不能只说"vLLM 最新版" --> 写明确切版本号
    - 不能只给平均值 --> 要给百分位数
    - 不能只给数据表 --> 要给结论和建议

---

## 九、引擎对比测试方法

### 9.1 公平对比检查清单

对比不同引擎（vLLM vs SGLang）时，必须控制所有其他变量：

    [x] 相同的模型权重（同一份文件、同一种量化）
    [x] 相同的硬件（同一台机器、同一组 GPU）
    [x] 相同的并行策略（如都用 TP4）
    [x] 相同的输入/输出长度分布
    [x] 相同的并发级别
    [x] 相同的采样参数（temperature / top_p / max_tokens）
    [x] 相同的测试工具和方法
    [x] 都做过预热，都跑相同次数取中位数

以上任何一项不一致，对比结果不可信。

### 9.2 对比维度

    TTFT          首 token 延迟（prefill 效率）
    TPOT          逐 token 延迟（decode 效率）
    Output tok/s  总吞吐量（系统产能）
    显存使用      同等配置下谁更省显存
    最大并发      在延迟约束下能支持多少并发
    稳定性        长时间运行后性能是否衰减
    部署难度      安装配置复杂度、文档质量

### 9.3 对比报告示例

    条件: Qwen2.5-72B-AWQ, 4xA100-80G-SXM, TP4, In=512, Out=256, C=32

    +------------+----------+----------+----------+----------+
    | 引擎       | TTFT P50 | TPOT P50 | tok/s    | 显存(GB) |
    +------------+----------+----------+----------+----------+
    | vLLM 0.8.5 |    65    |    20    |   1600   |  68.2    |
    | SGLang 0.4 |    58    |    19    |   1680   |  67.8    |
    +------------+----------+----------+----------+----------+
    (示例数据，非真实测试结果)

### 9.4 常见对比陷阱

    陷阱 1：不同量化方式 --> 这是量化对比，不是引擎对比
    陷阱 2：不同 max_num_seqs --> 差异可能只因这一个参数
    陷阱 3：只测一个场景 --> A 短文本快 / B 长文本快，片面结论
    陷阱 4：不控制采样参数 --> temperature=0 vs 0.8 计算量不同
    陷阱 5：用引擎自带工具测对手 --> 用中立工具（GenAI-Perf）更公平

---

## 十、本章小结

    +---------------------------------------------------------------+
    |  Day 13 核心要点                                               |
    +---------------------------------------------------------------+
    |                                                               |
    |  1. Benchmark 是系统化过程，不是随手测测                        |
    |     标准指标 + 标准流程 + 标准报告                              |
    |                                                               |
    |  2. 工具选择                                                   |
    |     GenAI-Perf / vLLM bench / SGLang bench / 自定义脚本        |
    |     "标准工具测得准，自定义脚本测得勤"                          |
    |                                                               |
    |  3. 测试矩阵覆盖多维度                                        |
    |     输入长度 x 输出长度 x 并发数                               |
    |     5 大标准场景：短问答 / 长输入 / 长输出 / 混合 / 离线       |
    |                                                               |
    |  4. 瓶颈定位先诊断后开药                                      |
    |     计算 / 显存带宽 / 显存容量 / 网络 / CPU                    |
    |     每种瓶颈有不同的症状和解决方案                              |
    |                                                               |
    |  5. 报告必须可复现                                             |
    |     "别人无法复现的 benchmark，价值为零"                        |
    |                                                               |
    +---------------------------------------------------------------+

### 与前后章节的关系

    Day 11 部署实战    --> 部署完了怎么知道好不好？--> benchmark
    Day 12 配置调优    --> 调优效果怎么量化？--> benchmark
    Day 13 本章        --> 系统化 benchmark 方法论
    Day 14 监控与告警  --> benchmark 指标要持续监控，拐点就是告警阈值

### 预告：Day 14

    把 benchmark 成果对接生产监控体系：
    - TTFT/TPOT/throughput 接入 Prometheus + Grafana
    - 基于 benchmark 拐点设置告警阈值
    - 建立 SLA 与监控的对应关系（详见 [[SLO与PromQL深度]]）

---

> 本章核心方法论：基线 --> 加压 --> 拐点 --> 诊断 --> 调优 --> 复测 --> 报告
> 这是一个闭环，每次部署变更都应该走一遍。
