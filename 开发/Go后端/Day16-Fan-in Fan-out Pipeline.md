# Fan-in、Fan-out 与并发流水线

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 02 课

> **学习目标**　如何并行处理任务并安全地关闭结果通道？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 三种模式的定义](#s01)
- [02 · Pipeline 模式：stage 就是函数](#s02)
- [03 · Fan-out：并行加速 CPU 密集型 stage](#s03)
- [04 · Fan-in：合并多个 channel](#s04)
- [05 · 完整实战：日志处理 Pipeline](#s05)
- [06 · 超时控制：`select` + `context.WithTimeout`](#s06)
- [07 · 错误传播](#s07)
- [08 · Pipeline 与 CI/CD DAG 的对应关系](#s08)

</details>

> **延伸阅读**　Pipeline 模式的每个 stage 就是一个 goroutine + channel，组合起来就是数据流水线。CI/CD 的 DAG 流水线在概念上完全一致——详见 [DAG流水线与质量门禁](../../DevOps/CICD/DAG流水线与质量门禁.md)。超时控制依赖 context 机制，并发消费涉及 [Worker Pool 与并发上限](Day15-Worker%20Pool模式.md)。

---

<a id="s01"></a>

## 01 · 三种模式的定义

```mermaid
graph TB
    subgraph PIPELINE ["Pipeline（串行流水线）"]
        direction LR
        S1["Stage 1<br/>读取"] --> CH1["chan"] --> S2["Stage 2<br/>解析"] --> CH2["chan"] --> S3["Stage 3<br/>聚合"]
    end

    subgraph FANOUT ["Fan-out（一对多）"]
        direction LR
        P["Producer"] --> W1["Worker 1"]
        P --> W2["Worker 2"]
        P --> W3["Worker 3"]
    end

    subgraph FANIN ["Fan-in（多对一）"]
        direction LR
        WA["Source A"] --> M["Merge"]
        WB["Source B"] --> M
        WC["Source C"] --> M
    end

    style PIPELINE fill:#d6eaf8,stroke:#2980b9
    style FANOUT fill:#fdebd0,stroke:#e67e22
    style FANIN fill:#d5f5e3,stroke:#27ae60
```

| 模式 | 方向 | 作用 | 典型场景 |
|------|------|------|---------|
| **Pipeline** | A → B → C 串行 | 每个 stage 做一步转换 | 日志处理：读 → 解析 → 过滤 → 写 |
| **Fan-out** | 1 → N 并行 | 一个输入分发给多个 worker 并行处理 | CPU 密集任务并行加速 |
| **Fan-in** | N → 1 合并 | 多个 channel 合并成一个 | 聚合多个数据源的结果 |

---

<a id="s02"></a>

## 02 · Pipeline 模式：stage 就是函数

Pipeline 的核心设计：**每个 stage 是一个函数，接收输入 channel，返回输出 channel**。

```go
// Stage 1：生成数据
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out) // 关键：stage 结束时 close 输出 channel
        for _, n := range nums {
            out <- n
        }
    }()
    return out
}

// Stage 2：平方计算
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in { // 上游 close 后自动退出
            out <- n * n
        }
    }()
    return out
}

// Stage 3：转成字符串
func toString(in <-chan int) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for n := range in {
            out <- fmt.Sprintf("result: %d", n)
        }
    }()
    return out
}

func main() {
    // 管道组装：generate → square → toString
    pipeline := toString(square(generate(1, 2, 3, 4, 5)))

    for s := range pipeline {
        fmt.Println(s) // result: 1, result: 4, result: 9, ...
    }
}
```

**设计要点**：
- 每个 stage 返回 `<-chan T`（只读 channel），上游 `close` 后下游 `range` 自动退出
- stage 内部用 goroutine 异步执行，所以**所有 stage 同时运行** —— 流水线并行
- 如果 Stage 2 处理慢，它的输入 channel 满了 → Stage 1 的写入会被阻塞 → **自然背压**

---

<a id="s03"></a>

## 03 · Fan-out：并行加速 CPU 密集型 stage

当某个 stage 是性能瓶颈时，启动多个 goroutine 同时从同一个输入 channel 消费：

```go
// Fan-out：多个 worker 从同一个 input channel 读取
func fanOut(in <-chan LogEntry, numWorkers int) []<-chan ParsedLog {
    workers := make([]<-chan ParsedLog, numWorkers)
    for i := 0; i < numWorkers; i++ {
        workers[i] = parseWorker(in) // 每个 worker 读同一个 in channel
    }
    return workers
}

func parseWorker(in <-chan LogEntry) <-chan ParsedLog {
    out := make(chan ParsedLog)
    go func() {
        defer close(out)
        for entry := range in {
            // CPU 密集：正则解析、JSON 反序列化
            parsed := parseLog(entry)
            out <- parsed
        }
    }()
    return out
}
```

> **关键机制**：多个 goroutine 从同一个 channel 读取是安全的 —— Go 的 channel 保证每条消息只被一个接收者消费。这就是天然的负载均衡。

---

<a id="s04"></a>

## 04 · Fan-in：合并多个 channel

```go
// Fan-in：将多个 channel 合并成一个
func fanIn(channels ...<-chan ParsedLog) <-chan ParsedLog {
    merged := make(chan ParsedLog)
    var wg sync.WaitGroup

    // 为每个输入 channel 启动一个转发 goroutine
    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan ParsedLog) {
            defer wg.Done()
            for v := range c {
                merged <- v
            }
        }(ch)
    }

    // 所有输入 channel 关闭后，关闭合并 channel
    go func() {
        wg.Wait()
        close(merged)
    }()

    return merged
}
```

---

<a id="s05"></a>

## 05 · 完整实战：日志处理 Pipeline

```mermaid
graph LR
    subgraph S1 ["Stage 1: 读取"]
        READ["readLogs()<br/>从文件/Kafka 读原始日志"]
    end
    subgraph S2 ["Stage 2: 解析（Fan-out x3）"]
        P1["parser-1"]
        P2["parser-2"]
        P3["parser-3"]
    end
    subgraph S3 ["Stage 3: Fan-in 合并"]
        MERGE["merge()"]
    end
    subgraph S4 ["Stage 4: 过滤 + 聚合"]
        FILTER["filter(level>=ERROR)"]
        AGG["aggregate(count by service)"]
    end

    READ --> P1
    READ --> P2
    READ --> P3
    P1 --> MERGE
    P2 --> MERGE
    P3 --> MERGE
    MERGE --> FILTER --> AGG

    style S2 fill:#fdebd0,stroke:#e67e22
    style S3 fill:#d5f5e3,stroke:#27ae60
```

```go
func logPipeline(ctx context.Context, filePath string) (map[string]int, error) {
    // Stage 1: 读取
    rawLogs := readLogs(ctx, filePath)

    // Stage 2: Fan-out 解析（3 个并行 parser）
    parsers := fanOut(rawLogs, 3)

    // Stage 3: Fan-in 合并
    merged := fanIn(parsers...)

    // Stage 4: 过滤
    errors := filter(merged, func(log ParsedLog) bool {
        return log.Level >= LevelError
    })

    // Stage 5: 聚合
    return aggregate(ctx, errors)
}
```

---

<a id="s06"></a>

## 06 · 超时控制：`select` + `context.WithTimeout`

Pipeline 中每个 stage 都必须支持超时和取消，否则一个慢 stage 会阻塞整个管道：

```go
func parseWithTimeout(ctx context.Context, in <-chan LogEntry) <-chan ParsedLog {
    out := make(chan ParsedLog)
    go func() {
        defer close(out)
        for {
            select {
            case <-ctx.Done():
                return // 超时或被取消，立即退出
            case entry, ok := <-in:
                if !ok {
                    return // 上游关闭
                }
                parsed := parseLog(entry)
                // 写入也要 select，防止下游阻塞导致 goroutine 泄漏
                select {
                case out <- parsed:
                case <-ctx.Done():
                    return
                }
            }
        }
    }()
    return out
}

// 使用：3 秒超时
func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel()

    result, err := logPipeline(ctx, "/var/log/app.log")
    if err != nil {
        if errors.Is(err, context.DeadlineExceeded) {
            log.Println("pipeline 超时，返回部分结果")
        }
    }
}
```

**超时的两种方式对比**：

| 方式 | 优点 | 缺点 |
|------|------|------|
| `context.WithTimeout` | 全链路传播，任何 stage 可感知 | 需要每个 stage 都 `select ctx.Done()` |
| `time.After` 在 select 中 | 简单，单点超时 | 每次循环创建 timer 有 GC 开销 |

> **最佳实践**：用 `context.WithTimeout` 做全局超时，`time.After` 仅用于单次操作的局部超时。

---

<a id="s07"></a>

## 07 · 错误传播

Pipeline 中的错误需要沿管道向下游传播。两种策略：

**策略一：结果结构体包含 error**

```go
type Result[T any] struct {
    Value T
    Err   error
}

// 下游 stage 遇到 Err != nil 直接透传
func filterStage(in <-chan Result[ParsedLog]) <-chan Result[ParsedLog] {
    out := make(chan Result[ParsedLog])
    go func() {
        defer close(out)
        for r := range in {
            if r.Err != nil {
                out <- r // 透传错误
                continue
            }
            if r.Value.Level >= LevelError {
                out <- r
            }
        }
    }()
    return out
}
```

**策略二：errgroup + context 取消（推荐）**

```go
func pipeline(ctx context.Context) error {
    g, ctx := errgroup.WithContext(ctx)

    logCh := make(chan LogEntry, 100)
    parsedCh := make(chan ParsedLog, 100)

    // Stage 1
    g.Go(func() error {
        defer close(logCh)
        return readLogs(ctx, logCh)
    })

    // Stage 2
    g.Go(func() error {
        defer close(parsedCh)
        return parseLogs(ctx, logCh, parsedCh)
    })

    // Stage 3
    g.Go(func() error {
        return writeLogs(ctx, parsedCh)
    })

    return g.Wait() // 任何 stage 出错 → cancel ctx → 其他 stage 退出
}
```

---

<a id="s08"></a>

## 08 · Pipeline 与 CI/CD DAG 的对应关系

| Go Pipeline 概念 | CI/CD DAG 对应 | 说明 |
|-----------------|---------------|------|
| Stage 函数 | Pipeline Task（Tekton Task） | 独立执行单元 |
| Channel | Artifact / Workspace | 上下游数据传递 |
| Fan-out | 并行 Job（lint ∥ test） | 无依赖任务并行执行 |
| Fan-in | `needs: [lint, test]` → build | 等待所有上游完成 |
| `ctx.Done()` | 超时 / 手动取消 Pipeline | 全链路取消机制 |
| `close(ch)` | Task 完成 → 触发下游 | 级联触发 |

> **[DAG流水线与质量门禁](../../DevOps/CICD/DAG流水线与质量门禁.md)** 中 Tekton 的 `runAfter` 和 Argo 的 `dependencies` 字段，本质上就是 Go Pipeline 中 channel 依赖关系的声明式表达。

---

[← 上一篇 · Worker Pool 与并发上限](Day15-Worker%20Pool模式.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go 并发故障与泄漏排查 →](Day17-Go并发陷阱.md)
