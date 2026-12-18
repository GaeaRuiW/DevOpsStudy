# Worker Pool 与并发上限

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 01 课

> **学习目标**　任务产生速度超过处理速度时，怎样避免无限创建 goroutine？

<details>
<summary>本篇目录 · 6 节</summary>

- [01 · Worker Pool 核心概念](#s01)
- [02 · 基础 Worker Pool 实现](#s02)
- [03 · Semaphore 模式：`chan struct{}` 限制并发](#s03)
- [04 · `errgroup.Group`：带错误收集的并发控制（生产首选）](#s04)
- [05 · Context 集成：首个错误取消全部](#s05)
- [06 · 优雅关闭流程](#s06)

</details>

> **延伸阅读**　Worker Pool 本质上是生产者-消费者模型，底层依赖 channel 调度。epoll 事件循环可以看作"单线程 Worker Pool"——详见 [IO模型](../../DevOps/操作系统/IO模型.md)。在你的 CLI 工具中，并发 bump 多个服务本质上就是 Worker Pool——job = 每个服务，worker = 并发 goroutine。并发控制与 [锁](../../基础概念/锁.md) 的信号量概念一脉相承。

---

<a id="s01"></a>

## 01 · Worker Pool 核心概念

Worker Pool 的本质：**固定 N 个 goroutine 从共享 job channel 中消费任务**，避免为每个任务都启动一个 goroutine 导致资源失控。

```mermaid
graph LR
    subgraph Producer ["生产者"]
        P["main goroutine<br/>发送 job 到 channel"]
    end

    subgraph Pool ["Worker Pool（N=3）"]
        W1["Worker 1"]
        W2["Worker 2"]
        W3["Worker 3"]
    end

    subgraph Collect ["结果收集"]
        R["result channel<br/>汇聚处理结果"]
    end

    P -->|"job channel<br/>buffered"| W1
    P -->|"job channel"| W2
    P -->|"job channel"| W3
    W1 --> R
    W2 --> R
    W3 --> R

    style Pool fill:#d6eaf8,stroke:#2980b9
    style Collect fill:#d5f5e3,stroke:#27ae60
```

| 组件 | 作用 | 实现 |
|------|------|------|
| **Job Channel** | 任务队列，生产者写入，worker 消费 | `make(chan Job, bufSize)` |
| **Result Channel** | 结果汇聚，worker 写入，收集者消费 | `make(chan Result, bufSize)` |
| **Worker Goroutine** | 固定数量的消费者，`for job := range jobs` | `go worker(jobs, results)` |
| **WaitGroup** | 等待所有 worker 结束后关闭 result channel | `sync.WaitGroup` |

---

<a id="s02"></a>

## 02 · 基础 Worker Pool 实现

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

// Job 和 Result 定义
type Job struct {
    ID      int
    Payload string
}

type Result struct {
    JobID  int
    Output string
    Err    error
}

// worker：从 jobs channel 读取任务，处理后写入 results channel
func worker(id int, jobs <-chan Job, results chan<- Result, wg *sync.WaitGroup) {
    defer wg.Done()
    for job := range jobs { // channel 关闭后自动退出循环
        // 模拟处理
        time.Sleep(100 * time.Millisecond)
        results <- Result{
            JobID:  job.ID,
            Output: fmt.Sprintf("worker-%d processed: %s", id, job.Payload),
        }
    }
}

func main() {
    const numWorkers = 3
    const numJobs = 10

    jobs := make(chan Job, numJobs)       // buffered：生产者不阻塞
    results := make(chan Result, numJobs)

    // 启动固定数量的 worker
    var wg sync.WaitGroup
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go worker(i, jobs, results, &wg)
    }

    // 生产者：发送所有任务
    for i := 0; i < numJobs; i++ {
        jobs <- Job{ID: i, Payload: fmt.Sprintf("task-%d", i)}
    }
    close(jobs) // 关键：关闭 job channel，通知 worker 没有更多任务

    // 等待所有 worker 完成后关闭 result channel
    go func() {
        wg.Wait()
        close(results) // 所有 worker 结束后才能关闭
    }()

    // 收集结果
    for r := range results {
        fmt.Println(r.Output)
    }
}
```

**要点**：
- `close(jobs)` 触发所有 worker 的 `range` 循环退出 —— 这就是优雅退出
- `wg.Wait()` 确保所有 worker 处理完毕后才 `close(results)`
- 顺序：先 close(jobs) → worker 处理完剩余 → wg.Wait() 返回 → close(results)

---

<a id="s03"></a>

## 03 · Semaphore 模式：`chan struct{}` 限制并发

当你不需要完整的 Worker Pool 架构，只想**限制并发数**时，信号量模式更轻量：

```go
func concurrentBump(services []string, maxConcurrency int) error {
    // 用 buffered channel 充当信号量
    sem := make(chan struct{}, maxConcurrency)
    var wg sync.WaitGroup

    for _, svc := range services {
        wg.Add(1)
        sem <- struct{}{} // 获取信号量（满了就阻塞）
        go func(s string) {
            defer wg.Done()
            defer func() { <-sem }() // 释放信号量

            // 执行 bump 操作
            bumpService(s)
        }(svc)
    }
    wg.Wait()
    return nil
}
```

| 对比 | Worker Pool | Semaphore |
|------|-------------|-----------|
| **goroutine 数量** | 固定 N 个，复用 | 每个任务一个，但同时运行 ≤ N 个 |
| **适用场景** | 长期运行的任务消费 | 短期批量并发控制 |
| **代码复杂度** | 较高（channel + WaitGroup） | 较低（一个 chan struct{}） |
| **goroutine 创建开销** | 低（只创建 N 个） | 高（任务数 = goroutine 数） |
| **实际使用** | 服务端持续消费队列 | CLI 工具批量操作 |

> **你的 CLI 工具场景**：并发 bump 几十个服务时，Semaphore 模式更合适 —— 任务数有限，用完即走。

---

<a id="s04"></a>

## 04 · `errgroup.Group`：带错误收集的并发控制（生产首选）

`golang.org/x/sync/errgroup` 是 Worker Pool 的高级封装，**自动处理 WaitGroup + 错误收集 + Context 取消**：

```go
import (
    "context"
    "fmt"
    "golang.org/x/sync/errgroup"
)

func processServices(ctx context.Context, services []string) error {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(5) // 最多 5 个 goroutine 同时运行（Go 1.20+）

    for _, svc := range services {
        svc := svc // Go 1.22 之前必须拷贝循环变量！详见 [[Day17-Go并发陷阱]]
        g.Go(func() error {
            select {
            case <-ctx.Done():
                return ctx.Err() // 其他 goroutine 出错后快速退出
            default:
            }

            if err := bumpService(ctx, svc); err != nil {
                return fmt.Errorf("bump %s failed: %w", svc, err)
            }
            return nil
        })
    }

    return g.Wait() // 返回第一个错误，且自动 cancel context
}
```

**`errgroup` 核心机制**：

| 方法 | 作用 |
|------|------|
| `errgroup.WithContext(ctx)` | 创建 group + 派生 context；任意 goroutine 返回 error 时自动 cancel |
| `g.SetLimit(N)` | 限制并发数，内部用信号量实现（等价于 `chan struct{}`） |
| `g.Go(func() error)` | 启动 goroutine，自动管理 WaitGroup |
| `g.Wait()` | 等待所有 goroutine 完成，返回第一个 non-nil error |

**与手写 Worker Pool 的对比**：

| 维度 | 手写 Worker Pool | errgroup |
|------|-----------------|----------|
| **错误处理** | 需要自己通过 result channel 收集 | 自动收集第一个错误 |
| **Context 取消** | 需要自己传递和检查 ctx | `WithContext` 自动 cancel |
| **并发控制** | `make(chan Job, N)` 或信号量 | `SetLimit(N)` 一行搞定 |
| **代码量** | 30-50 行 | 10-15 行 |
| **适用场景** | 需要细粒度控制、结果收集 | 只关心"全部成功 or 第一个错误" |

---

<a id="s05"></a>

## 05 · Context 集成：首个错误取消全部

在生产环境中，**一个 worker 失败 → 取消所有其他 worker** 是常见需求：

```go
func workerWithContext(ctx context.Context, id int, jobs <-chan Job, results chan<- Result) {
    for {
        select {
        case <-ctx.Done():
            return // 收到取消信号，立即退出
        case job, ok := <-jobs:
            if !ok {
                return // channel 已关闭
            }
            result := process(ctx, job) // 处理也要传 ctx
            select {
            case results <- result:
            case <-ctx.Done():
                return
            }
        }
    }
}
```

> **关键**：每个阻塞操作（channel 读写、网络调用）都必须用 `select` 搭配 `ctx.Done()`，否则 cancel 信号到了 goroutine 还在阻塞 —— 就变成了 goroutine 泄漏。

---

<a id="s06"></a>

## 06 · 优雅关闭流程

```mermaid
sequenceDiagram
    participant Main as main()
    participant Jobs as job channel
    participant W as Workers (N个)
    participant Results as result channel

    Main->>Jobs: 1. 发送所有任务
    Main->>Jobs: 2. close(jobs)
    Note over W: 3. range jobs 循环<br/>消费剩余任务后退出
    W-->>Main: 4. wg.Done()（每个 worker）
    Main->>Main: 5. wg.Wait() 返回
    Main->>Results: 6. close(results)
    Main->>Main: 7. 收集完所有结果
```

**优雅关闭三步走**：
1. **停止生产**：`close(jobs)` —— worker 的 `range` 循环会在消费完剩余任务后自然退出
2. **等待消费**：`wg.Wait()` —— 确保所有 worker 都处理完毕
3. **关闭结果**：`close(results)` —— 收集者可以 `range` 读完所有结果

> **连接 [IO模型](../../DevOps/操作系统/IO模型.md)**：epoll 的事件循环就是一个"单线程 Worker Pool" —— 一个线程从 Ready List 中取出就绪的 fd 逐个处理。Go runtime 的 netpoll 则把这个模型多路复用到所有 goroutine 上。

---

[← 上一篇 · Go 服务容器化与 Kubernetes 部署](Day14-Go服务Docker与K8s部署.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Fan-in、Fan-out 与并发流水线 →](Day16-Fan-in%20Fan-out%20Pipeline.md)
