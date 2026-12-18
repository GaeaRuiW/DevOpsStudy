# 推理服务监控与 SLA

[首页](../README.md) / [课程目录](../CATALOG.md) / [21 推理服务部署与运维](../CATALOG.md#unit-21) · 第 03 课

> **学习目标**　首字延迟上升时，怎样区分排队、计算和显存问题？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 推理服务可观测和传统 Web 服务的区别](#s01)
- [02 · vLLM / SGLang Prometheus 指标清单](#s02)
- [03 · GPU 指标层（DCGM 复用）](#s03)
- [04 · 推理服务 SLO 设计](#s04)
- [05 · Grafana Dashboard 设计（四层钻取）](#s05)
- [06 · 告警规则设计](#s06)
- [07 · 推理服务 On-Call 排障流程](#s07)
- [08 · 多模型、多集群的可观测性](#s08)
- [09 · 可观测性与 Benchmark 的闭环](#s09)
- [10 · 本章小结](#s10)

</details>

<a id="s01"></a>

## 01 · 推理服务可观测和传统 Web 服务的区别

你在 [SLO与PromQL深度](../DevOps/可观测性/SLO与PromQL深度.md) 里学过四大黄金信号，在 [告警工程与应急响应](../DevOps/可观测性/告警工程与应急响应.md)
里搭过 RED / USE Dashboard。这些方法论对推理服务完全适用——但指标内涵变了。

    传统 Web 服务                        LLM 推理服务
    +-----------+------------------+     +-----------+-------------------------+
    | Latency   | 请求延迟(一个值) |     | Latency   | TTFT + TPOT (两个值)    |
    | Traffic   | QPS (请求/秒)    |     | Traffic   | tokens/sec (不是QPS)    |
    | Errors    | HTTP 5xx         |     | Errors    | OOM / KV驱逐 / 超时     |
    | Saturation| CPU / Memory     |     | Saturation| GPU显存 / KVCache / 队列|
    +-----------+------------------+     +-----------+-------------------------+

三个根本性差异：

**差异一：延迟不再是一个数字**

    传统 Web：  [请求] -------- 延迟 ---------> [响应]

    LLM 推理：  [请求] --- TTFT ---> [首token] --- TPOT x N ---> [末token]
                          (等多久才              (每个 token
                           开始输出)              间隔多久)

TTFT 反映用户等待感知——"提交问题后多久开始出字"。
TPOT 反映阅读体验——"字出得够不够快"。
TTFT 好但 TPOT 差 = "响应快但吐字像挤牙膏"；反过来 = "等半天然后哗哗出来"。
两种都不理想，必须分开监控、分别设 SLO。

**差异二：吞吐量的单位是 token，不是 request**

一个请求可能生成 10 个 token 也可能 2000 个——QPS 毫无意义。正确指标：
- Prompt throughput（每秒处理多少输入 token，反映 Prefill 能力）
- Generation throughput（每秒生成多少输出 token，反映 Decode 能力）

**差异三：GPU 硬件指标和应用指标同等重要**

传统服务出问题很少查 CPU 微架构。推理服务出问题，GPU SM 利用率、显存、
NVLink 带宽、XID 错误码都是第一手线索——这正是你 [DCGM与GPU可观测](../DevOps/可观测性/DCGM与GPU可观测.md)
里学过的内容。

### 指标层次总览（四层钻取模型）

    +-----------------------------------------------------+
    |  Layer 4: 系统层                                      |
    |  CPU / Memory / Network / Disk（node_exporter）       |
    +-----------------------------------------------------+
    |  Layer 3: GPU 硬件层                                  |
    |  GPU_UTIL / FB_USED / TEMP / POWER / NVLink / XID    |
    +-----------------------------------------------------+
    |  Layer 2: 推理引擎层                                  |
    |  Running / Waiting / Swapped / KV Cache / Preemption |
    +-----------------------------------------------------+
    |  Layer 1: 服务层（面向用户）                           |
    |  TTFT / TPOT / E2E / Error Rate / tokens/sec         |
    +-----------------------------------------------------+

告警基于 Layer 1（用户体验），排障从 Layer 1 向下钻取到 Layer 4（找根因）。

---

<a id="s02"></a>

## 02 · vLLM / SGLang Prometheus 指标清单

vLLM 默认暴露 /metrics 端点，无需额外配置：

    curl http://localhost:8000/metrics

### 请求级指标（Layer 1 -- 面向 SLO）

    指标名称                                类型        含义
    ──────────────────────────────────────────────────────────────────
    vllm:e2e_request_latency_seconds       histogram   端到端延迟（收到请求
                                                        到最后一个 token）
    vllm:time_to_first_token_seconds       histogram   TTFT（Prefill+排队）
    vllm:time_per_output_token_seconds     histogram   TPOT（Decode 性能）
    vllm:request_prompt_tokens             histogram   输入长度分布
    vllm:request_generation_tokens         histogram   输出长度分布
    vllm:request_success_total             counter     成功请求计数
    vllm:request_failure_total             counter     失败请求计数

histogram 类型自动生成 _bucket/_sum/_count，用 histogram_quantile() 算
分位数——你在 [SLO与PromQL深度](../DevOps/可观测性/SLO与PromQL深度.md) 里已经熟练掌握。

### 引擎级指标（Layer 2 -- 排障与容量规划）

    指标名称                                    类型      含义
    ──────────────────────────────────────────────────────────────────
    vllm:num_requests_running                  gauge    正在处理的请求数
    vllm:num_requests_waiting                  gauge    排队中的请求数
    vllm:num_requests_swapped                  gauge    被换出到 CPU 的请求数
    vllm:gpu_cache_usage_perc                  gauge    KV Cache 占用率(核心!)
    vllm:cpu_cache_usage_perc                  gauge    CPU swap 空间占用率
    vllm:num_preemptions_total                 counter  抢占事件计数
    vllm:avg_prompt_throughput_toks_per_s      gauge    Prefill 吞吐(tok/s)
    vllm:avg_generation_throughput_toks_per_s  gauge    Decode 吞吐(tok/s)

关键洞察：

- **gpu_cache_usage_perc** 是推理特有的饱和度指标，类比传统服务的内存使用率。
  KV Cache 满 --> 排队或抢占 --> TTFT 飙升。
- **num_requests_swapped > 0** 意味着显存不足，KV Cache 被换出到 CPU，
  类比传统服务的 swap 抖动——性能必然严重劣化。
- **num_preemptions_total** 增速反映资源压力。偶尔抢占正常，持续高频说明
  gpu-memory-utilization 设太高或流量超容量。

### SGLang 指标

SGLang 同样暴露 /metrics，核心指标语义对应：

    vLLM                                SGLang 对应
    ──────────────────────────────────────────────────────────────
    vllm:time_to_first_token_seconds    sglang:time_to_first_token_seconds
    vllm:gpu_cache_usage_perc           sglang:token_usage
    vllm:num_requests_waiting           sglang:num_requests_waiting

同时运维两种引擎时，在 Grafana 用变量切换指标前缀，共用 Dashboard 模板。

---

<a id="s03"></a>

## 03 · GPU 指标层（DCGM 复用）

你在 [DCGM与GPU可观测](../DevOps/可观测性/DCGM与GPU可观测.md) 里已掌握 DCGM Exporter 架构、指标、XID 和
故障自愈。本节只聚焦 DCGM 指标在推理场景下的特殊解读。

### 推理场景的 DCGM 解读

    DCGM 指标                         推理场景解读
    ──────────────────────────────────────────────────────────────
    DCGM_FI_DEV_GPU_UTIL              SM 利用率。推理时通常 70-90%
                                      低于 50% 说明没喂饱 GPU
    DCGM_FI_DEV_FB_USED               显存 = 权重 + KVCache + 缓冲
                                      接近上限 --> OOM 风险
    DCGM_FI_DEV_GPU_TEMP              持续 > 83C 触发热节流，性能骤降
    DCGM_FI_DEV_POWER_USAGE           接近 TDP 上限时 GPU 降频
    DCGM_FI_DEV_NVLINK_BANDWIDTH      多卡(TP>1)时必须监控，下降=通信瓶颈
    XID Errors                        XID 48=双位ECC, XID 79=GPU掉卡
                                      (你已有完整 XID 知识，直接复用)

### DCGM + 推理指标关联分析

单独看一层是盲人摸象，两层放在一起才能定位瓶颈：

    +-------------------+-------------------+---------------------------+
    | GPU Util (DCGM)   | Queue (vLLM)      | 诊断结论                   |
    +-------------------+-------------------+---------------------------+
    | 低 (< 50%)        | 低 (= 0)          | 流量不足，系统空闲          |
    | 低 (< 50%)        | 高 (> 0 持续)     | CPU 瓶颈 (tokenizer/预处理)|
    | 高 (> 85%)        | 低 (= 0)          | 健康满载，接近容量上限       |
    | 高 (> 85%)        | 高 (> 0 持续)     | GPU 饱和，需扩容或减 batch  |
    +-------------------+-------------------+---------------------------+

同理，KV Cache 使用率 + 显存使用率一起看：
- 两者都高 --> KV Cache 吃完了可用显存
- KV Cache 低但显存高 --> 模型权重太大，留给 KV Cache 的空间不足
  （考虑量化或换更大显存 GPU）

---

<a id="s04"></a>

## 04 · 推理服务 SLO 设计

你在 [SLO与PromQL深度](../DevOps/可观测性/SLO与PromQL深度.md) 里学过 SLI/SLO/SLA 和 Error Budget。
概念完全适用——只需换一套推理特有的 SLI。

### 推理 SLI / SLO 定义

    SLI              SLO 目标           为什么选这个值
    ──────────────────────────────────────────────────────────────────
    TTFT P99         < 500ms           500ms 内开始出字感觉"快"
                                       > 1s 感觉"卡了"
    TPOT P99         < 50ms            50ms/tok = 20tok/s ~ 30汉字/秒
                                       舒适阅读速度
    错误率           < 0.1%            1000 请求最多 1 个失败
    可用性           99.9%             每月约 43 分钟允许停机
    吞吐量           > X tok/s @Y并发  X/Y 由容量测试确定

TTFT 和 TPOT 的 SLO 独立跟踪。TTFT 达标不代表 TPOT 达标，反之亦然。

### Error Budget

计算方法与 SLO 笔记一致：

    SLO 99.9% --> Budget = 0.1% --> 月 1,000,000 请求 --> 允许 1,000 次失败

    Budget 剩余         行动
    ──────────────────────────────────────────────────
    > 50%（月中前）      正常发版、正常实验
    30% - 50%           减少发版，优先稳定性
    < 30%               冻结非关键发版，排查原因
    耗尽                 停止所有变更，全力恢复

推理服务常见 Budget 消耗源：模型更新后 TTFT 回归、流量突增 KV Cache 打满、
GPU 硬件故障（XID）、引擎升级 bug（可通过 [混沌工程与故障注入](../DevOps/可观测性/混沌工程与故障注入.md) 提前验证）。

### SLO 分层

    场景               TTFT P99    TPOT P99    可用性     优化方向
    ──────────────────────────────────────────────────────────────────
    交互式聊天          < 500ms     < 50ms      99.9%     延迟优先
    流式 API            < 1s        < 80ms      99.9%     延迟吞吐平衡
    批量处理            < 5s        < 200ms     99.5%     吞吐优先
    内部工具            < 2s        < 100ms     99.0%     成本优先

SLO 越严格成本越高——需要更多 GPU 冗余。SLO 是可靠性和成本的权衡。

---

<a id="s05"></a>

## 05 · Grafana Dashboard 设计（四层钻取）

和你在 [告警工程与应急响应](../DevOps/可观测性/告警工程与应急响应.md) 里搭建的 RED/USE Dashboard 逻辑一致，
把推理特有指标放进去。

### 架构

    Layer 1: 服务总览（一屏看全局）
    +--------+--------+--------+--------+--------+
    | 总 QPS | 成功率  | TTFT   | TPOT   | tok/s  |
    |        |        | P50/99 | P50/99 |        |
    +--------+--------+--------+--------+--------+
    | SLO Burn Rate   | Error Budget 剩余          |
    +-----------------+----------------------------+
              | 发现异常，下钻
              v
    Layer 2: 引擎内部
    +-----------+-----------+-----------+-----------+
    | Running   | Waiting   | Swapped   | KV Cache  |
    | Requests  | Requests  | Requests  | Usage %   |
    +-----------+-----------+-----------+-----------+
    | Batch Size 曲线       | Preemption 事件         |
    +-----------------------+------------------------+
              | 继续下钻
              v
    Layer 3: GPU 硬件
    +----------+----------+----------+----------+
    | GPU Util | GPU Temp | GPU Mem  | Power    |
    | (per GPU)| (per GPU)| (per GPU)| (per GPU)|
    +----------+----------+----------+----------+
    | NVLink Bandwidth    | XID Error Events     |
    +---------------------+----------------------+
              | 继续下钻
              v
    Layer 4: 系统层
    +----------+----------+----------+----------+
    | CPU %    | Memory   | Net I/O  | Disk I/O |
    +----------+----------+----------+----------+
    | Container Restarts  | OOM Kill Events      |
    +---------------------+----------------------+

### Layer 1 核心 PromQL

你对 PromQL 已经很熟，直接给查询：

    # TTFT P99
    histogram_quantile(0.99,
      sum(rate(vllm:time_to_first_token_seconds_bucket[5m])) by (le))

    # TPOT P99
    histogram_quantile(0.99,
      sum(rate(vllm:time_per_output_token_seconds_bucket[5m])) by (le))

    # 请求成功率
    sum(rate(vllm:request_success_total[5m]))
    / (sum(rate(vllm:request_success_total[5m]))
       + sum(rate(vllm:request_failure_total[5m])))

    # SLO Burn Rate (过去1h内 TTFT > 500ms 的比例)
    (sum(rate(vllm:time_to_first_token_seconds_count[1h]))
     - sum(rate(vllm:time_to_first_token_seconds_bucket{le="0.5"}[1h])))
    / sum(rate(vllm:time_to_first_token_seconds_count[1h]))

### Layer 2 核心面板

    # 并发请求分布 (Stacked Area)
    vllm:num_requests_running          -- Running（绿）
    vllm:num_requests_waiting          -- Waiting（黄）
    vllm:num_requests_swapped          -- Swapped（红）

    # KV Cache 使用率 (加阈值线：80% 黄，95% 红)
    vllm:gpu_cache_usage_perc

    # 抢占速率
    rate(vllm:num_preemptions_total[5m])

### Layer 3 和 Layer 4

Layer 3 复用 [DCGM与GPU可观测](../DevOps/可观测性/DCGM与GPU可观测.md) 的 GPU Dashboard。
Layer 4 复用标准 node_exporter Dashboard。
在推理 Dashboard 用 Grafana Dashboard Links 一键跳转：

    Dashboard Settings -> Links -> 添加到 GPU Dashboard
    传递变量：instance=$instance, gpu=$gpu

---

<a id="s06"></a>

## 06 · 告警规则设计

你在 [告警工程与应急响应](../DevOps/可观测性/告警工程与应急响应.md) 里学过告警原则：基于症状、避免风暴、路由到人。
这里直接给推理服务的规则，不重复 AlertManager 配置。

### Critical 告警（立即响应）

    规则名称                  PromQL 条件                               for
    ─────────────────────────────────────────────────────────────────────────
    TTFT_P99_SLO_Breach      histogram_quantile(0.99, sum(rate(        5m
                               vllm:time_to_first_token_seconds_bucket
                               [5m])) by (le)) > 0.5
    High_Error_Rate          failure_rate > 0.01                       5m
    GPU_Memory_Critical      DCGM_FI_DEV_FB_USED/FB_TOTAL > 0.95      10m
    KV_Cache_Saturated       vllm:gpu_cache_usage_perc > 0.95          5m
    Queue_Depth_High         vllm:num_requests_waiting > 50            5m
    Preemption_Spike         rate(preemptions_total[5m]) > 10          3m
    GPU_Thermal_Throttle     DCGM_FI_DEV_GPU_TEMP > 85                3m
    GPU_XID_Error            DCGM_FI_DEV_XID_ERRORS != 0              0m

### Warning 告警（关注）

    规则名称                  PromQL 条件                               for
    ─────────────────────────────────────────────────────────────────────────
    TTFT_P99_Approaching     histogram_quantile(0.99, ...) > 0.4       10m
    KV_Cache_High            gpu_cache_usage_perc > 0.80               10m
    GPU_Memory_Warning       FB_USED/FB_TOTAL > 0.85                   15m
    Error_Budget_Half        budget_remaining < 0.5 (月前半段)          --
    Swap_Active              num_requests_swapped > 0                  5m

### 告警路由与 Runbook

复用 [告警工程与应急响应](../DevOps/可观测性/告警工程与应急响应.md) 的 AlertManager 路由树，增加推理分支：

    route:
      routes:
        - match: {service: inference, severity: critical}
          receiver: 'inference-oncall-pagerduty'
          group_wait: 30s
          repeat_interval: 1h
        - match: {service: inference, severity: warning}
          receiver: 'inference-team-slack'
          repeat_interval: 4h

每条规则的 annotations 必须包含 runbook_url：

    annotations:
      summary: "TTFT P99 超过 SLO 阈值"
      runbook_url: "https://wiki.example.com/runbooks/inference-ttft-breach"
      description: "当前 TTFT P99 = {{ $value }}s，阈值 0.5s"

---

<a id="s07"></a>

## 07 · 推理服务 On-Call 排障流程

### 排障总流程

    告警触发
        |
        v
    [1] 服务存活：curl /health, /v1/models
        +-- 不通 --> 检查 Pod / 容器日志 / OOM Kill
        v (通)
    [2] GPU 状态：nvidia-smi / DCGM Dashboard
        +-- 异常 --> XID? 高温? 掉卡? --> [DCGM与GPU可观测](../DevOps/可观测性/DCGM与GPU可观测.md)
        v (正常)
    [3] 排队深度：vllm:num_requests_waiting
        +-- 高 --> 流量突增? 扩容? 限流?
        v (正常)
    [4] KV Cache：vllm:gpu_cache_usage_perc
        +-- > 95% --> 请求太长? 并发太高? max_model_len 过大?
        v (正常)
    [5] 最近变更：部署 / 配置 / 模型 / 引擎版本?
        +-- 有 --> 回滚验证
        v (无)
    [6] 流量模式：QPS / 输入长度分布异常?
        +-- 异常 --> 超长请求? 爬虫? 攻击?
        v
    [7] 缓解 --> 根因 --> Postmortem（详见 [IncidentResponse与RCA](../DevOps/可观测性/IncidentResponse与RCA.md)）

### 常见场景速查

**场景 A：TTFT 飙升**

    1. num_requests_waiting 升高?  --> 流量突增或 GPU 性能下降
    2. gpu_cache_usage_perc ~100%? --> KV Cache 满，Prefill 被阻塞
    3. GPU_UTIL 异常低?            --> CPU 瓶颈（tokenizer）
    缓解：限流 / 减小 max_model_len / 扩容

**场景 B：TPOT 偏高**

    1. GPU 利用率 > 95%?           --> GPU 饱和
    2. num_requests_running 超预期?--> batch 太大，算力被稀释
    3. 模型刚更新?                 --> 新模型更大更慢
    缓解：降并发上限 / 降 gpu-memory-utilization

**场景 C：间歇性失败**

    1. 失败类型：OOM / 超时 / 内部错误?
    2. 失败请求共同特征？（超长输入？特定模型？）
    3. DCGM 有 XID 错误?
    缓解：隔离故障 GPU / 降 max_model_len / 重启引擎

**场景 D：GPU 温度告警**

    1. 数据中心温度 / 风扇正常?
    2. GPU 功耗达 TDP?
    3. 相邻 GPU 也升温?
    缓解：降并发减负载 / 联系基础设施团队

---

<a id="s08"></a>

## 08 · 多模型、多集群的可观测性

### 标签设计

所有推理指标必须携带 model_name 标签：

    标签               含义                    示例
    ──────────────────────────────────────────────────────
    model_name         模型名称                Qwen2.5-72B-Instruct
    cluster            集群名称                prod-gpu-east
    instance           实例地址                10.0.1.5:8000
    gpu_id             GPU 编号(DCGM自带)      0, 1, 2, 3

vLLM 默认将 --model 参数值作为 model_name label。

### 多模型 Dashboard

Grafana Variables 添加 model_name 下拉框：

    Variable: model_name
    Query: label_values(vllm:e2e_request_latency_seconds_count, model_name)

所有面板 PromQL 加 {model_name="$model_name"} 过滤。

### 成本归因

按模型计算 GPU-hours，建议在 OpenTelemetry Collector 中为每个请求打上
model_name 标签，在后端（ClickHouse）做精确成本核算。

### 跨集群聚合

直接复用你已学过的 [Thanos与VictoriaMetrics](../DevOps/可观测性/Thanos与VictoriaMetrics.md) 方案：

    集群 A Prometheus ──+
                        +--> Thanos/VM 全局查询 --> Grafana
    集群 B Prometheus ──+

确保 external_labels 区分集群：

    global:
      external_labels:
        cluster: "prod-gpu-east"

### 请求级链路追踪

指标告诉你"有问题"，Trace 定位"哪个请求有问题"：

    客户端 --> Gateway --> LB --> 推理引擎 --> 返回
    |----- 通过 request_id 串联整条链路 ------|

    # 传入自定义 request_id
    curl -H "X-Request-Id: req-abc123" http://localhost:8000/v1/chat/completions

    # 日志中追踪
    grep "req-abc123" /var/log/vllm/vllm.log

配合 [OpenTelemetry](../DevOps/可观测性/OpenTelemetry生产实战.md)（你已有笔记）实现端到端追踪，日志聚合详见 [分布式日志平台](../DevOps/系统设计/分布式日志平台.md)。

---

<a id="s09"></a>

## 09 · 可观测性与 Benchmark 的闭环

21.02 的 benchmark 建立性能基线，21.03 的监控跟踪生产性能。两者闭环。

### 基线对比

    +------------------+         +------------------+
    | 21.02 Benchmark  | ------> | 21.03 Monitoring |
    | TTFT P99 = 380ms |         | TTFT P99 = ???   |
    +------------------+         +--------+---------+
                                          |
                                 偏差 > 20% --> 触发调查

把 benchmark 基线推送到 Pushgateway 作为参考线：

    echo 'inference_benchmark_ttft_p99{model="Qwen2.5-72B"} 0.38' \
      | curl --data-binary @- http://pushgateway:9091/metrics/job/benchmark

Grafana 面板中画基线参考线，和生产指标放在同一图。

### 持续 Benchmark

以下变更后必须重新跑 benchmark：模型更新、引擎升级、GPU 驱动更新、
参数调整、硬件变更。

### CI/CD 集成

    代码提交 --> 构建镜像 --> 运行 Benchmark --> 对比基线
                                                   |
                                          达标 --> 继续部署
                                          回归 --> 阻断发布

    # CI pipeline
    benchmark:
      script:
        - python run_benchmark.py --model $MODEL --duration 300
        - python compare_baseline.py --current results.json --baseline baseline.json
        # TTFT/TPOT 在基线 120% 以内则 pass，否则 exit 1 阻断 deploy

---

<a id="s10"></a>

## 10 · 本章小结

### 核心认知

1. **推理可观测性 = vLLM 指标 + DCGM + 标准 Prometheus/Grafana**
   不需要另起炉灶，在已有监控体系上扩展。

2. **SLO 用 TTFT 和 TPOT 定义，不是简单的请求延迟**
   传统服务一个 P99 够了，推理服务必须拆成两个独立 SLO。

3. **四层 Dashboard 逐层钻取：服务 --> 引擎 --> GPU --> 系统**
   告警基于 Layer 1（用户感知），排障向下钻取到 Layer 4。

4. **告警是 SLO 驱动的，不是阈值拍脑袋**
   TTFT P99 > 500ms 的依据是"用户可接受的首字延迟"。

5. **监控和 Benchmark 形成闭环**
   Benchmark 建基线，监控检测偏差，偏差触发调查。

### 知识串联

    你已有的监控知识              本章补充的推理特有知识
    ────────────────────────────────────────────────────────
    Prometheus/Grafana           vLLM /metrics 指标清单
    SLO/SLI/Error Budget         TTFT + TPOT 双 SLO 设计
    DCGM GPU 监控                GPU 与推理指标关联分析
    AlertManager 路由树          推理告警规则 + Runbook
    RED/USE Dashboard            四层钻取 Dashboard
    OpenTelemetry                request_id 端到端追踪

---

[← 上一篇 · 推理性能测试与瓶颈分析](Day13-性能测试与瓶颈分析.md) · [本单元目录](../CATALOG.md#unit-21) · [下一篇 · 大模型推理服务架构 →](../AI应用开发/AI-Infra/Day01-LLM推理基础与服务架构.md)
