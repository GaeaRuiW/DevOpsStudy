# Go 服务可观测性

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 12 课

> **学习目标**　沿着一次请求关联日志、指标与追踪信息。

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 可观测性三大支柱](#s01)
- [02 · 结构化日志（zap）](#s02)
- [03 · 请求日志中间件](#s03)
- [04 · Prometheus 指标埋点](#s04)
- [05 · 分布式链路追踪（OpenTelemetry）](#s05)
- [06 · SLI / SLO / SLA](#s06)
- [07 · Go pprof 性能分析](#s07)
- [08 · 可观测性技术栈总览](#s08)

</details>

> 可观测性（Observability）是指通过系统的外部输出来理解其内部状态的能力。由**日志（Logs）**、**指标（Metrics）**、**链路追踪（Traces）**三大支柱组成。在微服务架构中，一个请求可能经过多个服务，良好的可观测性体系是排障和性能优化的基础。本文涵盖三大支柱的 Go 实现、OpenTelemetry 集成、Prometheus 埋点、以及 SLI/SLO 实践。
>
> **延伸阅读**　[Go 项目分层与工程化](Day13-Go项目结构与工程化.md) | [Go 微服务通信与服务发现](Day22-微服务通信与服务发现.md) | [Go 服务容器化与 Kubernetes 部署](Day14-Go服务Docker与K8s部署.md) | [Prometheus](../../DevOps/可观测性/SLO与PromQL深度.md)

---

<a id="s01"></a>

## 01 · 可观测性三大支柱

```mermaid
graph TB
    Obs[可观测性] --> Logs[日志 Logs]
    Obs --> Metrics[指标 Metrics]
    Obs --> Traces[链路追踪 Traces]
    Logs --> L1[结构化日志]
    Logs --> L2[日志级别]
    Logs --> L3[日志聚合 ELK/Loki]
    Metrics --> M1[计数器 Counter]
    Metrics --> M2[仪表盘 Gauge]
    Metrics --> M3[直方图 Histogram]
    Traces --> T1[Span]
    Traces --> T2[TraceID]
    Traces --> T3[上下文传播]
```

| 支柱 | 作用 | 工具 | 数据特征 |
|------|------|------|---------|
| 日志 | 记录离散事件，排查具体问题 | zap、zerolog、ELK、Loki | 高基数，文本/JSON |
| 指标 | 聚合度量，监控趋势和告警 | Prometheus、Grafana | 低基数，数值型 |
| 链路追踪 | 跟踪请求在多服务间的调用链 | Jaeger、Zipkin、OpenTelemetry | 请求级，树状结构 |

---

<a id="s02"></a>

## 02 · 结构化日志（zap）

```go
package logging

import (
	"os"

	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
)

// InitLogger 初始化生产环境的结构化日志
func InitLogger(level string) (*zap.Logger, error) {
	// 解析日志级别
	var zapLevel zapcore.Level
	if err := zapLevel.UnmarshalText([]byte(level)); err != nil {
		zapLevel = zapcore.InfoLevel
	}

	// 配置编码器：JSON 格式，方便日志收集系统解析
	encoderConfig := zapcore.EncoderConfig{
		TimeKey:        "timestamp",
		LevelKey:       "level",
		NameKey:        "logger",
		CallerKey:      "caller",
		MessageKey:     "msg",
		StacktraceKey:  "stacktrace",
		LineEnding:     zapcore.DefaultLineEnding,
		EncodeLevel:    zapcore.LowercaseLevelEncoder,
		EncodeTime:     zapcore.ISO8601TimeEncoder,   // 时间格式 ISO8601
		EncodeCaller:   zapcore.ShortCallerEncoder,
	}

	// 创建 Core：写入标准输出（容器环境由日志收集器采集）
	core := zapcore.NewCore(
		zapcore.NewJSONEncoder(encoderConfig),
		zapcore.AddSync(os.Stdout),
		zapLevel,
	)

	logger := zap.New(core, zap.AddCaller(), zap.AddStacktrace(zapcore.ErrorLevel))
	return logger, nil
}

// 使用示例
func example() {
	logger, _ := InitLogger("info")
	defer logger.Sync()

	// 结构化日志：字段明确，便于检索
	logger.Info("用户登录成功",
		zap.String("user_id", "1001"),
		zap.String("ip", "192.168.1.100"),
		zap.Int("login_count", 5),
	)

	// 错误日志：自动附带调用栈
	logger.Error("数据库查询失败",
		zap.String("query", "SELECT * FROM users"),
		zap.Error(err),
	)
}
```

---

<a id="s03"></a>

## 03 · 请求日志中间件

```go
package middleware

import (
	"net/http"
	"time"

	"go.uber.org/zap"
)

// RequestLogger HTTP 请求日志中间件
func RequestLogger(logger *zap.Logger) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			start := time.Now()

			// 包装 ResponseWriter 以捕获状态码
			wrapper := &responseWrapper{ResponseWriter: w, statusCode: http.StatusOK}
			next.ServeHTTP(wrapper, r)

			// 请求完成后记录结构化日志
			logger.Info("HTTP 请求",
				zap.String("method", r.Method),
				zap.String("path", r.URL.Path),
				zap.Int("status", wrapper.statusCode),
				zap.Duration("latency", time.Since(start)),
				zap.String("remote_addr", r.RemoteAddr),
				zap.String("trace_id", r.Header.Get("X-Trace-Id")),
			)
		})
	}
}

// responseWrapper 包装 ResponseWriter 以捕获状态码
type responseWrapper struct {
	http.ResponseWriter
	statusCode int
}

func (w *responseWrapper) WriteHeader(code int) {
	w.statusCode = code
	w.ResponseWriter.WriteHeader(code)
}
```

---

<a id="s04"></a>

## 04 · Prometheus 指标埋点

```mermaid
graph LR
    App[Go 服务] -->|/metrics| Prom[Prometheus]
    Prom -->|PromQL 查询| Grafana[Grafana 面板]
    Prom -->|告警规则| AM[Alertmanager]
    AM -->|通知| Notify[钉钉/Slack/邮件]
```

| 指标类型 | 说明 | 使用场景 |
|---------|------|---------|
| Counter | 只增不减的累计值 | 请求总数、错误总数 |
| Gauge | 可增可减的瞬时值 | 当前连接数、内存使用量 |
| Histogram | 分布统计（桶计数） | 请求延迟分布、响应大小 |
| Summary | 分布统计（分位数） | P50/P90/P99 延迟 |

```go
package metrics

import (
	"net/http"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
	// 请求总数计数器
	httpRequestsTotal = promauto.NewCounterVec(
		prometheus.CounterOpts{
			Name: "http_requests_total",
			Help: "HTTP 请求总数",
		},
		[]string{"method", "path", "status"},
	)

	// 请求延迟直方图
	httpRequestDuration = promauto.NewHistogramVec(
		prometheus.HistogramOpts{
			Name:    "http_request_duration_seconds",
			Help:    "HTTP 请求延迟分布（秒）",
			Buckets: []float64{0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5},
		},
		[]string{"method", "path"},
	)

	// 当前活跃连接数
	activeConnections = promauto.NewGauge(
		prometheus.GaugeOpts{
			Name: "active_connections",
			Help: "当前活跃连接数",
		},
	)
)

// MetricsMiddleware Prometheus 埋点中间件
func MetricsMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		activeConnections.Inc() // 活跃连接 +1

		wrapper := &responseWrapper{ResponseWriter: w, statusCode: http.StatusOK}
		next.ServeHTTP(wrapper, r)

		activeConnections.Dec() // 活跃连接 -1
		duration := time.Since(start).Seconds()
		status := http.StatusText(wrapper.statusCode)

		// 记录请求计数和延迟
		httpRequestsTotal.WithLabelValues(r.Method, r.URL.Path, status).Inc()
		httpRequestDuration.WithLabelValues(r.Method, r.URL.Path).Observe(duration)
	})
}

// RegisterMetricsEndpoint 注册 /metrics 端点
func RegisterMetricsEndpoint(mux *http.ServeMux) {
	mux.Handle("/metrics", promhttp.Handler())
}
```

---

<a id="s05"></a>

## 05 · 分布式链路追踪（OpenTelemetry）

```mermaid
graph LR
    subgraph 服务A
        SA[Span A: 处理请求]
    end
    subgraph 服务B
        SB[Span B: 查询用户]
    end
    subgraph 服务C
        SC[Span C: 查询订单]
    end
    SA -->|TraceContext| SB
    SA -->|TraceContext| SC
    SB --> Jaeger[Jaeger Collector]
    SC --> Jaeger
    SA --> Jaeger
```

| 概念 | 说明 |
|------|------|
| Trace | 一次请求的完整调用链，包含多个 Span |
| Span | 一个操作单元（如 HTTP 调用、DB 查询） |
| TraceID | 全局唯一标识，贯穿整个调用链 |
| SpanID | 单个 Span 的标识 |
| ParentSpanID | 父 Span 标识，形成树状结构 |
| Baggage | 跨服务传递的键值对上下文 |

```go
package tracing

import (
	"context"
	"log"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.21.0"
	"go.opentelemetry.io/otel/trace"
)

// InitTracer 初始化 OpenTelemetry 追踪器
func InitTracer(ctx context.Context, serviceName, endpoint string) (func(), error) {
	// 创建 OTLP HTTP 导出器，将 Trace 数据发送到 Jaeger/Tempo
	exporter, err := otlptracehttp.New(ctx,
		otlptracehttp.WithEndpoint(endpoint),
		otlptracehttp.WithInsecure(),
	)
	if err != nil {
		return nil, err
	}

	// 配置资源信息（服务名、版本等）
	res, _ := resource.New(ctx,
		resource.WithAttributes(
			semconv.ServiceName(serviceName),
			semconv.ServiceVersion("1.0.0"),
		),
	)

	// 创建 TracerProvider
	tp := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exporter),  // 批量发送，减少网络开销
		sdktrace.WithResource(res),
		sdktrace.WithSampler(sdktrace.TraceIDRatioBased(0.1)), // 采样率 10%
	)
	otel.SetTracerProvider(tp)

	// 返回清理函数
	cleanup := func() {
		if err := tp.Shutdown(ctx); err != nil {
			log.Printf("关闭 TracerProvider 失败: %v", err)
		}
	}
	return cleanup, nil
}

// TraceExample 追踪示例：创建 Span 记录操作
func TraceExample(ctx context.Context) {
	tracer := otel.Tracer("order-service")

	// 创建父 Span
	ctx, span := tracer.Start(ctx, "处理订单请求",
		trace.WithAttributes(
			attribute.String("order.id", "ORD-1001"),
		),
	)
	defer span.End()

	// 创建子 Span：数据库查询
	queryOrder(ctx, tracer)

	// 创建子 Span：调用下游服务
	callPaymentService(ctx, tracer)
}

func queryOrder(ctx context.Context, tracer trace.Tracer) {
	ctx, span := tracer.Start(ctx, "查询订单数据库")
	defer span.End()
	span.SetAttributes(attribute.String("db.system", "postgresql"))
	span.SetAttributes(attribute.String("db.statement", "SELECT * FROM orders WHERE id = $1"))
	// 模拟数据库查询...
}

func callPaymentService(ctx context.Context, tracer trace.Tracer) {
	_, span := tracer.Start(ctx, "调用支付服务")
	defer span.End()
	span.SetAttributes(attribute.String("rpc.system", "grpc"))
	span.SetAttributes(attribute.String("rpc.service", "PaymentService"))
	// 模拟 RPC 调用...
}
```

---

<a id="s06"></a>

## 06 · SLI / SLO / SLA

```mermaid
graph LR
    SLI[SLI 服务水平指标] -->|设定目标| SLO[SLO 服务水平目标]
    SLO -->|写入合同| SLA[SLA 服务水平协议]
    SLI --> E1[可用性: 成功请求数/总请求数]
    SLI --> E2[延迟: P99 < 200ms]
    SLI --> E3[吞吐量: QPS]
    SLI --> E4[错误率: 5xx/总请求]
```

| 概念 | 定义 | 示例 |
|------|------|------|
| SLI | 量化的服务质量指标 | 可用性 = 成功请求 / 总请求 |
| SLO | SLI 的目标值 | 可用性 >= 99.9%，P99 延迟 < 200ms |
| SLA | 包含惩罚条款的正式协议 | 可用性低于 99.9% 赔偿 10% 费用 |
| Error Budget | 允许的错误预算 | 99.9% SLO → 每月允许 43 分钟不可用 |

```yaml
# Prometheus 告警规则示例
groups:
  - name: slo-alerts
    rules:
      # 可用性 SLO 告警：5 分钟内错误率超过 0.1%
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          / sum(rate(http_requests_total[5m])) > 0.001
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "服务错误率超过 SLO 阈值"

      # 延迟 SLO 告警：P99 延迟超过 500ms
      - alert: HighLatency
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
          ) > 0.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "P99 延迟超过 500ms"
```

---

<a id="s07"></a>

## 07 · Go pprof 性能分析

```go
package main

import (
	"net/http"
	_ "net/http/pprof" // 导入 pprof，自动注册 /debug/pprof/ 路由
)

func main() {
	// 在独立端口暴露 pprof（不要暴露到公网）
	go func() {
		http.ListenAndServe("localhost:6060", nil)
	}()
	// 启动主服务...
}

// 常用 pprof 命令：
// go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30  # CPU 分析
// go tool pprof http://localhost:6060/debug/pprof/heap                # 内存分析
// go tool pprof http://localhost:6060/debug/pprof/goroutine           # Goroutine 分析
// go tool pprof http://localhost:6060/debug/pprof/mutex               # 锁竞争分析
// curl http://localhost:6060/debug/pprof/trace?seconds=5 > trace.out  # 执行追踪
// go tool trace trace.out
```

| pprof 类型 | 用途 | 常见问题 |
|-----------|------|---------|
| CPU profile | 分析 CPU 热点函数 | 某函数消耗大量 CPU |
| Heap profile | 分析内存分配 | 内存泄漏、频繁 GC |
| Goroutine profile | 查看 goroutine 堆栈 | goroutine 泄漏 |
| Mutex profile | 分析锁竞争 | 锁粒度过大 |
| Block profile | 分析阻塞操作 | channel 阻塞 |

---

<a id="s08"></a>

## 08 · 可观测性技术栈总览

```mermaid
graph TB
    subgraph 数据采集
        App[Go 服务] -->|结构化日志| Loki[Loki/ELK]
        App -->|/metrics| Prom[Prometheus]
        App -->|OTLP| Jaeger[Jaeger/Tempo]
    end
    subgraph 存储与查询
        Loki --> Grafana[Grafana]
        Prom --> Grafana
        Jaeger --> Grafana
    end
    subgraph 告警
        Prom --> AM[Alertmanager]
        AM --> DingTalk[钉钉]
        AM --> PagerDuty[PagerDuty]
    end
```

| 组件 | 职责 | 数据来源 |
|------|------|---------|
| Prometheus | 时序数据存储、告警规则 | 应用 /metrics 端点 |
| Grafana | 统一可视化面板 | Prometheus、Loki、Jaeger |
| Jaeger/Tempo | 链路追踪存储与查询 | OpenTelemetry SDK |
| Loki | 日志聚合与查询 | 容器标准输出 |
| Alertmanager | 告警路由、去重、通知 | Prometheus 告警规则 |

---

[← 上一篇 · Go 缓存设计与并发回源](Day25-Go缓存设计.md) · [本单元目录](../../CATALOG.md#unit-18) · [选择下一条路线 →](../../README.md)
