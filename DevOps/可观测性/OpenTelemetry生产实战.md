# OpenTelemetry 与分布式追踪

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [11 可观测性与可靠性](../../CATALOG.md#unit-11) · 第 02 课

> **学习目标**　同一次请求的日志、指标和链路如何关联？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 为什么需要 OpenTelemetry？](#s01)
- [02 · OTel Collector 架构](#s02)
- [03 · Collector 部署模式](#s03)
- [04 · K8s 零代码注入](#s04)
- [05 · 三信号关联（Metrics ↔ Traces ↔ Logs）](#s05)
- [06 · AI 推理链路追踪](#s06)
- [07 · 采样策略生产调优](#s07)
- [08 · 后端选型](#s08)
- [09 · 成本控制](#s09)
- [10 · 知识地图](#s10)

</details>

> **思考题**　OpenTelemetry 和 Jaeger/Prometheus 什么关系？Collector 怎么部署最合理？怎么做到业务零代码改动就有追踪能力？三信号怎么关联？AI 推理链路的 Trace 怎么设计？采样策略怎么平衡成本和覆盖率？
>
> **前置知识**：[分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md)（Trace/Span 基础）、[安全与可观测性](../kubernetes/安全与可观测性.md)（09.08 Prometheus 基础）、[SLO与PromQL深度](SLO与PromQL深度.md)（11.01）

---

<a id="s01"></a>

## 01 · 为什么需要 OpenTelemetry？

### 三大信号各自为战的痛点

在 OpenTelemetry（OTel）出现之前，可观测性三大信号各有各的采集方案、协议和 SDK——排障时要在三个系统之间反复跳转：

| 信号 | 传统方案 | 问题 |
|------|---------|------|
| Metrics | Prometheus Client | 各语言独立 SDK |
| Traces | Jaeger/Zipkin SDK | 各家协议不兼容 |
| Logs | log4j/logback | 无统一标准 |

**痛点**：告警来了 → Grafana 看 Metrics → 切 Jaeger 查 Trace → 切 Kibana 搜日志 → 三个系统来回跳，排障 30 分钟。

### OTel 的统一愿景

```mermaid
graph TB
    subgraph OLD ["传统：三套独立体系"]
        SDK1["Prometheus SDK"] -->|"私有协议"| PROM_OLD["Prometheus"]
        SDK2["Jaeger SDK"] -->|"Jaeger Protocol"| JAEGER_OLD["Jaeger"]
        SDK3["Log SDK"] -->|"各不相同"| ES_OLD["Elasticsearch"]
    end

    subgraph NEW ["OTel：统一 SDK + 统一协议 + 自由选后端"]
        OTEL_SDK["OTel SDK<br/>（一套 SDK 产生三种信号）"]
        OTEL_COL["OTel Collector<br/>（统一收集 + 处理）"]
        PROM_NEW["Prometheus<br/>（Metrics）"]
        JAEGER_NEW["Jaeger / Tempo<br/>（Traces）"]
        LOKI_NEW["Loki / ES<br/>（Logs）"]

        OTEL_SDK -->|"OTLP 协议"| OTEL_COL
        OTEL_COL --> PROM_NEW
        OTEL_COL --> JAEGER_NEW
        OTEL_COL --> LOKI_NEW
    end

    style OLD fill:#fadbd8,stroke:#e74c3c
    style NEW fill:#d5f5e3,stroke:#27ae60
```

| OTel 核心理念 | 说明 |
|-------------|------|
| **统一 SDK** | 一套 API 产生 Metrics + Traces + Logs，不用集成三种 SDK |
| **统一协议（OTLP）** | OpenTelemetry Protocol，gRPC/HTTP，所有后端都支持 |
| **后端自由选择** | OTel 只负责"产生和传输"数据，后端可以是 Prometheus、Jaeger、Loki 或任何兼容系统 |
| **无厂商锁定** | 从 Datadog 切到 Jaeger？只改 Collector 配置，不改一行业务代码 |

> **一句话**：OpenTelemetry = 可观测性领域的"USB-C 统一接口"——不管后端是什么品牌，数据线都一样。

---

<a id="s02"></a>

## 02 · OTel Collector 架构

### 三段 Pipeline

OTel Collector 是整个架构的**数据枢纽**——接收数据、处理数据、导出到后端。核心是 Receivers → Processors → Exporters 三段管道：

```mermaid
graph LR
    subgraph RECV ["Receivers 接收器"]
        R1["OTLP Receiver<br/>gRPC :4317 / HTTP :4318"]
        R2["Prometheus Receiver<br/>Pull 兼容"]
        R3["Jaeger Receiver<br/>兼容旧 SDK"]
    end

    subgraph PROC ["Processors 处理器"]
        P1["batch<br/>攒批发送，减少网络开销"]
        P2["memory_limiter<br/>防 OOM，背压控制"]
        P3["k8sattributes<br/>注入 Pod/Namespace 标签"]
        P4["tail_sampling<br/>尾采样（保留异常链路）"]
    end

    subgraph EXPO ["Exporters 导出器"]
        E1["OTLP Exporter<br/>→ Tempo / Jaeger"]
        E2["Prometheus Exporter<br/>→ Prometheus"]
        E3["Loki Exporter<br/>→ Loki / ES"]
    end

    R1 --> P1
    R2 --> P1
    R3 --> P1
    P1 --> P2 --> P3 --> P4
    P4 --> E1
    P4 --> E2
    P4 --> E3

    style RECV fill:#d6eaf8,stroke:#2980b9
    style PROC fill:#fdebd0,stroke:#e67e22
    style EXPO fill:#d5f5e3,stroke:#27ae60
```

### 完整 Collector 配置示例

```yaml
# otel-collector-config.yaml（核心片段）
receivers:
  otlp:
    protocols:
      grpc: { endpoint: "0.0.0.0:4317" }
      http: { endpoint: "0.0.0.0:4318" }

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  memory_limiter:
    check_interval: 1s
    limit_mib: 2048
    spike_limit_mib: 512
  k8sattributes:
    extract:
      metadata: [k8s.pod.name, k8s.namespace.name, k8s.deployment.name]
  filter:
    traces:
      span:
        - 'attributes["http.route"] == "/healthz"'

exporters:
  otlp/tempo:
    endpoint: "tempo.monitoring:4317"
    tls: { insecure: true }
  prometheusremotewrite:
    endpoint: "http://prometheus.monitoring:9090/api/v1/write"
  loki:
    endpoint: "http://loki.monitoring:3100/loki/api/v1/push"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, filter, batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, batch]
      exporters: [prometheusremotewrite]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, batch]
      exporters: [loki]
```

> **一句话**：Collector 配置就是在画"数据管道"——从哪接收（receivers）、怎么处理（processors）、送到哪（exporters），三段式声明清晰明了。

---

<a id="s03"></a>

## 03 · Collector 部署模式

生产环境中 Collector 怎么部署需要考虑运行环境。三种模式各有适用场景：

| 模式 | 部署方式 | 特点 | 适用场景 |
|------|---------|------|---------|
| **Agent** | DaemonSet | 每个 Node 一个，收集本地 Pod 数据，低延迟 | 标准方案，覆盖全部节点 |
| **Gateway** | Deployment（多副本） | 集中式，适合跨集群聚合、尾采样 | 中心化处理、跨集群 |
| **Sidecar** | 每个 Pod 一个 | 最精细隔离，但资源开销大 | 特殊需求（多租户强隔离） |

### 生产推荐：Agent + Gateway 混合架构

```mermaid
graph TB
    subgraph NODE1 ["Node-1"]
        POD_A["Pod A<br/>OTel SDK"] --> AGENT1["OTel Agent<br/>(DaemonSet)<br/>初步处理 + 转发"]
        POD_B["Pod B<br/>OTel SDK"] --> AGENT1
    end

    subgraph NODE2 ["Node-2"]
        POD_C["Pod C<br/>OTel SDK"] --> AGENT2["OTel Agent<br/>(DaemonSet)<br/>初步处理 + 转发"]
        POD_D["Pod D<br/>OTel SDK"] --> AGENT2
    end

    subgraph GATEWAY ["OTel Gateway (Deployment × 3)"]
        GW1["Gateway-1<br/>尾采样 + 富化"]
        GW2["Gateway-2<br/>尾采样 + 富化"]
    end

    subgraph BACKENDS ["后端"]
        TEMPO["Tempo<br/>(Traces)"]
        PROM["Prometheus<br/>(Metrics)"]
        LOKI["Loki<br/>(Logs)"]
    end

    AGENT1 -->|"OTLP gRPC"| GW1
    AGENT2 -->|"OTLP gRPC"| GW2
    GW1 --> TEMPO
    GW1 --> PROM
    GW2 --> LOKI
    GW2 --> TEMPO

    style NODE1 fill:#d6eaf8,stroke:#2980b9
    style NODE2 fill:#d6eaf8,stroke:#2980b9
    style GATEWAY fill:#fdebd0,stroke:#e67e22
    style BACKENDS fill:#d5f5e3,stroke:#27ae60
```

**为什么要分两层？**

| 层级 | 职责 | 关键处理器 |
|------|------|----------|
| **Agent（DaemonSet）** | 本地采集、初步过滤、添加 K8s 元数据 | `k8sattributes`、`filter`、`batch` |
| **Gateway（Deployment）** | 集中式尾采样、跨 Pod 关联、全局路由 | `tail_sampling`、`transform`、`loadbalancing` |

> **一句话**：Agent 解决"数据怎么收上来"，Gateway 解决"数据怎么精加工"——分层处理，各司其职。

---

<a id="s04"></a>

## 04 · K8s 零代码注入

### OTel Operator + Instrumentation CRD

这是 OTel 在 K8s 中最强大的能力——**业务不改一行代码，运维 apply 一个 YAML 就能注入追踪能力**。

原理：OTel Operator 通过 MutatingWebhook 拦截 Pod 创建请求 → 自动注入 init-container（下载 OTel SDK Agent）+ 环境变量（配置 Collector 地址）。

### Instrumentation CRD 示例

```yaml
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: otel-instrumentation
  namespace: production
spec:
  exporter:
    endpoint: http://otel-collector.monitoring:4317
  propagators: [tracecontext, baggage]
  sampler:
    type: parentbased_traceidratio
    argument: "0.1"                # 10% Head-based 采样率
  java:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:latest
  python:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-python:latest
    env:
      - name: OTEL_PYTHON_LOG_CORRELATION
        value: "true"              # 自动在日志中注入 TraceID
  nodejs:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:latest
```

### 在 Pod 上启用注入

```yaml
# 只需给 Deployment 加一个 annotation 即可
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  template:
    metadata:
      annotations:
        instrumentation.opentelemetry.io/inject-java: "true"
        # Python: inject-python / Node.js: inject-nodejs
    spec:
      containers:
        - name: order-service
          image: order-service:v1.2.0
```

| 语言 | 注入方式 | 覆盖范围 | 注意事项 |
|------|---------|---------|---------|
| **Java** | javaagent 注入 | HTTP/gRPC/JDBC/Redis/Kafka | 启动时间增加 2~5s |
| **Python** | sitecustomize 注入 | Flask/Django/FastAPI/requests | 需要 Python 3.8+ |
| **Node.js** | --require 注入 | Express/Koa/http | ESM 需额外配置 |
| **Go** | **不支持自动注入** | — | 编译型语言，必须手动 |

> **一句话**：业务不改一行代码，运维 `kubectl apply -f instrumentation.yaml` → Pod 自动获得 Trace 能力。这就是 OTel Operator 的魔法。

---

<a id="s05"></a>

## 05 · 三信号关联（Metrics ↔ Traces ↔ Logs）

这是可观测性体系的**终极目标**——三种信号不是孤立的，而是通过 TraceID 串联成一条完整的排障链路。

### 三种关联方式

| 关联 | 机制 | 效果 |
|------|------|------|
| **Metrics → Traces** | Exemplars：Prometheus 指标点附带 TraceID | Grafana 点击指标异常点 → 直接跳转到对应 Trace |
| **Traces → Logs** | TraceID 注入日志：Logger MDC 自动填入 | Loki/Kibana 按 TraceID 过滤该请求全部日志 |
| **Logs → Traces** | 日志中的 TraceID 超链接 | Grafana Explore 中日志行点击 → 跳转 Trace 详情 |

### 三信号联动排障流程

```mermaid
sequenceDiagram
    participant AM as AlertManager
    participant SRE as SRE 工程师
    participant GF as Grafana Metrics
    participant TEMPO as Tempo (Traces)
    participant LOKI as Loki (Logs)

    AM ->> SRE: 🚨 告警: order-service P99 > 3s
    SRE ->> GF: 打开 Dashboard 确认延迟飙升
    Note over GF: 看到异常数据点<br/>Exemplar 标记: TraceID=abc123
    SRE ->> TEMPO: 点击 Exemplar → 跳转 Trace
    Note over TEMPO: Trace 显示:<br/>Payment → Bank API Span 3000ms
    SRE ->> LOKI: 点击 Span → 跳转关联日志
    Note over LOKI: 日志: "Bank API timeout<br/>retry 3 times failed"<br/>trace_id=abc123
    Note over SRE: 🎯 根因: 银行 API 超时<br/>处理: 配置熔断降级
```

### Exemplar 配置

```yaml
# Prometheus 开启 Exemplar: features: [exemplar-storage]
# Grafana 数据源配置跳转目标：
jsonData:
  exemplarTraceIdDestinations:
    - name: trace_id
      datasourceUid: tempo-datasource
```

> 详细的 Exemplar 原理和 PromQL Exemplar 查询参见 [SLO与PromQL深度](SLO与PromQL深度.md)。Prometheus → Tempo 的联动是 [安全与可观测性](../kubernetes/安全与可观测性.md) 监控体系的关键升级。

---

<a id="s06"></a>

## 06 · AI 推理链路追踪

> **联动知识**：AI 推理平台的四层架构详见 [大模型推理平台](../系统设计/大模型推理平台.md)（22.08），GPU 调度详见 [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md)（22.09）。本节聚焦推理链路的 Trace 设计。

### 典型 AI 推理链路

```mermaid
graph LR
    subgraph TRACE_AI ["AI 推理 Trace (TraceID: xyz-789)"]
        GW["API Gateway<br/>Span: gateway<br/>认证+限流 50ms"]
        LB["Load Balancer<br/>Span: route<br/>模型路由 5ms"]
        ENGINE["vLLM Engine<br/>Span: engine"]
        PREFILL["Prefill 阶段<br/>Span: prefill<br/>处理 Prompt<br/>200ms~2s"]
        DECODE["Decode 阶段<br/>Span: decode<br/>逐 Token 生成<br/>1~30s"]
        SSE["SSE 返回<br/>Span: stream<br/>流式推送"]

        GW --> LB --> ENGINE
        ENGINE --> PREFILL --> DECODE --> SSE
    end

    style PREFILL fill:#fdebd0,stroke:#e67e22
    style DECODE fill:#d6eaf8,stroke:#2980b9
```

### 关键 Span 属性设计

| Span 属性 | 类型 | 说明 | 告警阈值建议 |
|-----------|------|------|------------|
| `model_name` | string | 模型名称 | — |
| `prompt_tokens` | int | 输入 Token 数 | > 8192 告警 |
| `completion_tokens` | int | 输出 Token 数 | — |
| `ttft_ms` | float | Time To First Token（首字延迟） | > 2000ms |
| `tpot_ms` | float | Time Per Output Token（每字耗时） | > 100ms |
| `kv_cache_usage_pct` | float | KV Cache 使用率 | > 90% |
| `queue_wait_ms` | float | 排队等待时间 | > 5000ms |

### 自定义 Span 代码示例（Python）

```python
from opentelemetry import trace
tracer = trace.get_tracer("vllm-inference")

async def inference(request):
    with tracer.start_as_current_span("inference_request") as span:
        span.set_attribute("model_name", request.model)
        span.set_attribute("prompt_tokens", len(request.prompt_tokens))

        with tracer.start_as_current_span("prefill") as prefill_span:
            result = await engine.prefill(request)
            prefill_span.set_attribute("ttft_ms", result.ttft)
            prefill_span.set_attribute("kv_cache_usage_pct", engine.kv_cache_usage)

        with tracer.start_as_current_span("decode") as decode_span:
            tokens = []
            async for token in engine.decode(result):
                tokens.append(token)
                yield token  # SSE 流式返回
            decode_span.set_attribute("completion_tokens", len(tokens))
            decode_span.set_attribute("tpot_ms", result.avg_tpot)
```

### 慢请求定位实战

```
用户反馈：AI 助手首字等了 5 秒才出来
→ Grafana 看 TTFT P99 指标 → 确认飙升到 5s
→ 点 Exemplar 跳到 Trace → 发现 Prefill Span 3s + Queue Span 2s
→ Prefill 3s → KV Cache 使用率 95% → Cache Miss 严重 → 需要扩容 GPU
→ Queue 2s → 所有 Pod 排队满 → KEDA 扩容阈值设太高 → 调低到 3
```

> 这就是 Trace 的价值：不是告诉你"慢了"（Metrics 已经告诉你了），而是告诉你"慢在哪里、为什么慢"。与 [大模型推理平台](../系统设计/大模型推理平台.md) 中 KEDA 扩容指标联动，形成"发现 → 定位 → 修复"的闭环。

---

<a id="s07"></a>

## 07 · 采样策略生产调优

### 三种采样策略对比

| 策略 | 决策时机 | 优点 | 缺点 | 适用场景 |
|------|---------|------|------|---------|
| **Head-based** | 入口处（Root Span 创建时） | 简单、低开销 | 可能错过异常请求 | 大部分生产环境 |
| **Tail-based** | Trace 完成后（看完整结果） | 100% 保留异常链路 | Collector 需缓存全量 Span | 金融/支付关键链路 |
| **混合策略** | Head 1% + Tail 保留异常 | 平衡成本和覆盖率 | 配置复杂度中等 | **推荐生产方案** |

### Tail-based Sampling 配置

```yaml
# Collector Gateway 的 tail_sampling processor
processors:
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    policies:
      - name: errors-policy            # 所有错误链路全采
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: latency-policy           # 慢请求全采（> 3s）
        type: latency
        latency: { threshold_ms: 3000 }
      - name: probabilistic-policy     # 正常请求 1% 采样
        type: probabilistic
        probabilistic: { sampling_percentage: 1 }
```

> **一句话**：正常请求 1% 采样省成本，异常请求 100% 采样保覆盖——这是生产环境采样的黄金法则。

---

<a id="s08"></a>

## 08 · 后端选型

| 后端 | 存储引擎 | 特点 | 成本 | 适用场景 |
|------|---------|------|------|---------|
| **Tempo** | 对象存储（S3/MinIO） | 无索引设计，Grafana 原生集成 | 极低（S3 $0.023/GB） | 已用 Grafana 栈 + 大规模 |
| **Jaeger** | ES / Cassandra | 全功能 UI，搜索能力强 | 中（ES 成本高） | 需要强搜索、已有 ES |
| **SigNoz** | ClickHouse | 一体化（Metrics+Traces+Logs） | 中 | 全新建设、不想多套系统 |

```mermaid
graph TB
    Q1{"已有 Grafana 栈？"}
    Q1 -->|"是"| TEMPO["✅ Tempo<br/>无索引、S3 存储<br/>成本极低、Grafana 无缝"]
    Q1 -->|"否"| Q2{"需要 All-in-one？"}
    Q2 -->|"是"| SIGNOZ["✅ SigNoz<br/>ClickHouse 后端<br/>三信号一体化"]
    Q2 -->|"否"| Q3{"需要强搜索？"}
    Q3 -->|"是"| JAEGER["✅ Jaeger + ES<br/>全功能 UI"]
    Q3 -->|"否"| TEMPO2["✅ Tempo<br/>低成本首选"]

    style TEMPO fill:#d5f5e3,stroke:#27ae60
    style TEMPO2 fill:#d5f5e3,stroke:#27ae60
    style JAEGER fill:#d6eaf8,stroke:#2980b9
    style SIGNOZ fill:#fdebd0,stroke:#e67e22
```

> **成本对比关键数字**：同样存储 1 TB Trace 数据，Tempo（S3）月成本 ~$23，Jaeger（ES）月成本 ~$100+。Tempo 的"无索引"设计是成本杀手——它只靠 TraceID 查询，不建倒排索引。

---

<a id="s09"></a>

## 09 · 成本控制

在千万级 QPS 系统中，全量 Trace 存储成本会失控。三层成本控制缺一不可：

| 层级 | 手段 | 效果 | 配置位置 |
|------|------|------|---------|
| **采样降量** | Head 1% + Tail 异常全采 | 数据量降 99% | Collector `tail_sampling` |
| **噪音过滤** | 丢弃健康检查、readiness probe Span | 减少 10~30% | Collector `filter` processor |
| **低成本存储** | Tempo + S3 替代 Jaeger + ES | 成本降 70%+ | 后端选型 |

```yaml
# 噪音过滤配置示例
processors:
  filter:
    traces:
      span:
        # 丢弃 K8s 健康检查产生的 Span
        - 'attributes["http.route"] == "/healthz"'
        - 'attributes["http.route"] == "/readyz"'
        - 'attributes["http.route"] == "/livez"'
        # 丢弃内部 metrics 抓取
        - 'attributes["http.route"] == "/metrics"'
```

> **一句话**：99% 的正常请求不需要存储 Trace——只保留异常和慢请求，就能覆盖 99% 的排障场景，而成本只有全量的 1%。

---

<a id="s10"></a>

## 10 · 知识地图

| 本文概念 | 关联主题 | 关联方式 |
|---------|---------|---------|
| OTel SDK 三信号统一 | [分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md) | Trace/Span/Context 基础理论 |
| Collector Pipeline | [分布式日志平台](../系统设计/分布式日志平台.md) | 类似 Fluent Bit → Kafka → ES 的分层管道 |
| Exemplar 关联 | [SLO与PromQL深度](SLO与PromQL深度.md) | Prometheus Exemplar 查询语法 |
| Prometheus 采集 | [安全与可观测性](../kubernetes/安全与可观测性.md) | ServiceMonitor 与 Prometheus 架构 |
| AI 推理链路追踪 | [大模型推理平台](../系统设计/大模型推理平台.md) | vLLM Prefill/Decode 两阶段与 TTFT/TPOT |
| GPU 监控指标 | [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md) | DCGM Exporter 与 GPU 可观测性 |
| 长期 Metrics 存储 | [Thanos与VictoriaMetrics](Thanos与VictoriaMetrics.md) | Trace 后端选型与 Metrics 后端选型同类思考 |
| K8s 零代码注入 | [Device Plugin](../kubernetes/Device%20Plugin.md) | Webhook 注入机制与 Device Plugin 注册同为 K8s 扩展模式 |
| 尾采样策略 | [分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md) | Head-based vs Tail-based 采样理论 |
| Tempo 对象存储 | [Thanos与VictoriaMetrics](Thanos与VictoriaMetrics.md) | S3 低成本存储是 Trace 和 Metrics 共同的降本利器 |

---

[← 上一篇 · SLI、SLO 与 PromQL 查询](SLO与PromQL深度.md) · [本单元目录](../../CATALOG.md#unit-11) · [下一篇 · Thanos 与 VictoriaMetrics 选型 →](Thanos与VictoriaMetrics.md)
