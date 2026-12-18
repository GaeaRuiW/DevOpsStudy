# context 与任务取消

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [16 Go 并发与语言基础](../../CATALOG.md#unit-16) · 第 04 课

> **学习目标**　上游请求取消后，如何让下游 goroutine 及时退出？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么需要 context？](#s01)
- [02 · Context 接口](#s02)
- [03 · 四个构造函数](#s03)
- [04 · Context 树与取消传播](#s04)
- [05 · 代码示例：取消传播](#s05)
- [06 · 代码示例：超时控制](#s06)
- [07 · context.WithValue：请求作用域值传递](#s07)
- [08 · Context 使用规范](#s08)
- [09 · 超时传播的实际链路](#s09)

</details>

> **延伸阅读**　[goroutine 与 GMP 调度模型](Day01-goroutine与GMP调度.md)、[channel 与 CSP 并发模型](Day02-channel与CSP并发模型.md)、[熔断与降级](../分布式系统/熔断与降级.md)、[sync 包与并发原语](Day03-sync包与并发原语.md)

---

<a id="s01"></a>

## 01 · 为什么需要 context？

一个 HTTP 请求进来，可能会启动多个 goroutine。如果客户端断开了连接，这些 goroutine 应该**全部停止**。

**问题**：Go 没有办法从外部"杀死"一个 goroutine。goroutine 只能**自己退出**。

**解决方案**：`context` 包——提供一种**从上到下传播取消信号**的标准机制。

```mermaid
graph TB
    REQ["HTTP 请求进入"] --> CTX["context.WithTimeout(5s)"]
    CTX --> G1["goroutine: 查 DB"]
    CTX --> G2["goroutine: 调用下游 RPC"]
    CTX --> G3["goroutine: 写 Redis 缓存"]

    CTX -.->|"超时！cancel 信号传播"| G1
    CTX -.->|"cancel"| G2
    CTX -.->|"cancel"| G3

    style CTX fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s02"></a>

## 02 · Context 接口

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key interface{}) interface{}
}
```

| 方法 | 用途 |
|------|------|
| `Done()` | 返回一个 channel。context 被取消或超时时被 close |
| `Err()` | Done 关闭后返回原因：`Canceled` 或 `DeadlineExceeded` |
| `Deadline()` | 返回截止时间（如果有） |
| `Value()` | 获取请求作用域的值 |

---

<a id="s03"></a>

## 03 · 四个构造函数

```mermaid
graph TB
    BG["context.Background()<br/>根节点，永远不取消"] --> CANCEL["WithCancel(parent)<br/>手动取消"]
    BG --> TIMEOUT["WithTimeout(parent, 5s)<br/>超时自动取消"]
    BG --> DEADLINE["WithDeadline(parent, time)<br/>到达绝对时间取消"]
    BG --> VALUE["WithValue(parent, k, v)<br/>携带请求作用域值"]

    style BG fill:#d6eaf8,stroke:#2980b9
    style CANCEL fill:#fadbd8,stroke:#e74c3c
    style TIMEOUT fill:#fadbd8,stroke:#e74c3c
    style DEADLINE fill:#fadbd8,stroke:#e74c3c
    style VALUE fill:#d5f5e3,stroke:#27ae60
```

---

<a id="s04"></a>

## 04 · Context 树与取消传播

context 构成一棵树——parent 取消时，所有子孙自动取消：

### 内部实现：cancelCtx

```go
type cancelCtx struct {
    Context
    mu       sync.Mutex
    done     atomic.Value          // chan struct{}
    children map[canceler]struct{} // 所有可取消的子 context
    err      error
}
```

取消流程：
1. 关闭 `done` channel → 所有 `<-ctx.Done()` 的 goroutine 立刻收到信号
2. 遍历 `children` map，逐个调用子 context 的 `cancel()`
3. 将自己从 parent 的 `children` 中移除

---

<a id="s05"></a>

## 05 · 代码示例：取消传播

```go
func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    go worker(ctx, "DB查询")
    go worker(ctx, "RPC调用")

    time.Sleep(2 * time.Second)
    cancel() // 手动取消

    time.Sleep(time.Second)
}

func worker(ctx context.Context, name string) {
    for {
        select {
        case <-ctx.Done():
            fmt.Printf("[%s] 收到取消信号: %v\n", name, ctx.Err())
            return
        default:
            fmt.Printf("[%s] 工作中...\n", name)
            time.Sleep(500 * time.Millisecond)
        }
    }
}
```

---

<a id="s06"></a>

## 06 · 代码示例：超时控制

```go
func queryDB(ctx context.Context, query string) (string, error) {
    ch := make(chan string, 1)
    go func() {
        time.Sleep(3 * time.Second) // 模拟慢查询
        ch <- "查询结果"
    }()

    select {
    case result := <-ch:
        return result, nil
    case <-ctx.Done():
        return "", fmt.Errorf("查询超时: %w", ctx.Err())
    }
}

func handler(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
    defer cancel()

    result, err := queryDB(ctx, "SELECT * FROM users")
    if err != nil {
        http.Error(w, err.Error(), http.StatusGatewayTimeout)
        return
    }
    fmt.Fprint(w, result)
}
```

---

<a id="s07"></a>

## 07 · context.WithValue：请求作用域值传递

```go
type contextKey string

const (
    userIDKey  contextKey = "userID"
    traceIDKey contextKey = "traceID"
)

func authMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        userID, err := parseJWT(token)
        if err != nil {
            c.AbortWithStatus(401)
            return
        }
        ctx := context.WithValue(c.Request.Context(), userIDKey, userID)
        c.Request = c.Request.WithContext(ctx)
        c.Next()
    }
}
```

| 规则 | 原因 |
|------|------|
| **key 必须用自定义类型** | 防止不同包用相同字符串 key 冲突 |
| **不要滥用传参** | Value 是 O(n) 链表查找，且类型不安全 |
| **只放请求作用域的值** | 如 traceID、userID。不要放数据库连接 |

---

<a id="s08"></a>

## 08 · Context 使用规范

| 规范 | 说明 |
|------|------|
| **永远作为函数第一个参数** | `func DoSomething(ctx context.Context, ...)` |
| **不要存在 struct 里** | context 是请求级的 |
| **不要传 nil** | 用 `context.TODO()` 代替 |
| **总是 defer cancel()** | 即使会自动超时，也要 defer cancel 释放资源 |
| **子超时不能超过父** | `WithTimeout(parent3s, 5s)` → 实际还是 3s |

---

<a id="s09"></a>

## 09 · 超时传播的实际链路

```mermaid
graph LR
    A["API Gateway<br/>ctx: 10s"] -->|"WithTimeout(ctx, 5s)"| B["Auth Service<br/>ctx: 5s"]
    B -->|"WithTimeout(ctx, 3s)"| C["User DB<br/>ctx: 3s"]
    B -->|"WithTimeout(ctx, 2s)"| D["Redis<br/>ctx: 2s"]

    style A fill:#d6eaf8,stroke:#2980b9
    style B fill:#fdebd0,stroke:#e67e22
```

> **关键**：子 context 的超时不能超过 parent。如果 parent 还剩 3 秒，你创建 `WithTimeout(parent, 10s)`，实际超时还是 3 秒。

---

[← 上一篇 · sync 包与并发原语](Day03-sync包与并发原语.md) · [本单元目录](../../CATALOG.md#unit-16) · [下一篇 · Go 接口与错误处理 →](Day05-interface与error.md)
