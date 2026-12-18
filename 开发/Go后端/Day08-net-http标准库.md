# net/http 请求处理与连接复用

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [17 Go 服务开发与部署](../../CATALOG.md#unit-17) · 第 01 课

> **学习目标**　一次 HTTP 请求怎样从监听端口到达 Handler？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 核心架构概览](#s01)
- [02 · 三大核心接口](#s02)
- [03 · 请求生命周期](#s03)
- [04 · DefaultServeMux vs 自定义 Mux](#s04)
- [05 · 中间件模式（HandlerFunc 链）](#s05)
- [06 · http.Client 配置详解](#s06)
- [07 · 常见陷阱与最佳实践](#s07)
- [08 · 优雅关闭（Graceful Shutdown）](#s08)
- [09 · 请求并发处理模型](#s09)

</details>

> Go 的 `net/http` 是构建 HTTP 服务的基石，无需任何第三方依赖即可搭建高性能 Web 服务。理解其底层架构是掌握 [Gin 路由与中间件](Day09-Gin框架实战.md) 等上层框架的前提，同时与 [gRPC 与 Protobuf 接口设计](Day10-gRPC与Protobuf.md) 的 HTTP/2 传输层紧密关联。每个请求由独立 goroutine 处理，涉及 [goroutine 与 GMP 调度模型](Day01-goroutine与GMP调度.md) 的核心知识。

---

<a id="s01"></a>

## 01 · 核心架构概览

```mermaid
graph TB
    Client[客户端请求] --> Listener[net.Listener TCP监听]
    Listener --> Server[http.Server]
    Server --> |每个连接| Goroutine[go conn.serve]
    Goroutine --> ServeMux[ServeMux 路由匹配]
    ServeMux --> Handler[Handler.ServeHTTP]
    Handler --> Response[ResponseWriter 写响应]

    subgraph Server核心组件
        ServeMux
        Handler
    end
```

<a id="s02"></a>

## 02 · 三大核心接口

| 接口/类型 | 定义 | 作用 |
|-----------|------|------|
| `Handler` | `ServeHTTP(ResponseWriter, *Request)` | 所有 HTTP 处理的核心接口 |
| `HandlerFunc` | `type HandlerFunc func(ResponseWriter, *Request)` | 函数适配器，让普通函数实现 Handler |
| `ServeMux` | 路由多路复用器 | URL 模式匹配与分发 |
| `ResponseWriter` | 接口 | 构建 HTTP 响应（Header/Body/StatusCode） |
| `Server` | 结构体 | 配置监听地址、超时、TLS 等 |

<a id="s03"></a>

## 03 · 请求生命周期

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Listener
    participant S as Server
    participant G as Goroutine
    participant M as ServeMux
    participant H as Handler

    C->>L: TCP 连接建立
    L->>S: Accept 连接
    S->>G: go conn.serve() 启动新 goroutine
    G->>G: 读取/解析 HTTP 请求
    G->>M: ServeHTTP(w, r) 路由匹配
    M->>H: 调用匹配的 Handler
    H->>G: 写入 ResponseWriter
    G->>C: 发送 HTTP 响应
    Note over G: Keep-Alive 时循环处理下一个请求
```

<a id="s04"></a>

## 04 · DefaultServeMux vs 自定义 Mux

```go
// ========== 方式一：DefaultServeMux（不推荐用于生产） ==========
// 全局默认路由器，任何导入的包都可能注册路由（安全隐患）
func main() {
    http.HandleFunc("/hello", helloHandler) // 注册到 DefaultServeMux
    http.ListenAndServe(":8080", nil)       // nil 表示使用 DefaultServeMux
}

// ========== 方式二：自定义 ServeMux（推荐） ==========
// 隔离路由，避免全局污染
func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/hello", helloHandler)
    mux.HandleFunc("/api/users", usersHandler)

    server := &http.Server{
        Addr:         ":8080",
        Handler:      mux, // 使用自定义路由器
        ReadTimeout:  5 * time.Second,
        WriteTimeout: 10 * time.Second,
        IdleTimeout:  120 * time.Second,
    }
    log.Fatal(server.ListenAndServe())
}

func helloHandler(w http.ResponseWriter, r *http.Request) {
    // 设置响应头
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusOK)
    // 写入响应体
    json.NewEncoder(w).Encode(map[string]string{"message": "你好"})
}
```

<a id="s05"></a>

## 05 · 中间件模式（HandlerFunc 链）

```go
// 中间件本质：接收 Handler，返回新的 Handler
type Middleware func(http.Handler) http.Handler

// 日志中间件
func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        // 请求前逻辑
        log.Printf("开始处理: %s %s", r.Method, r.URL.Path)

        next.ServeHTTP(w, r) // 调用下一个处理器

        // 请求后逻辑
        log.Printf("处理完成: %s %s 耗时: %v", r.Method, r.URL.Path, time.Since(start))
    })
}

// 认证中间件
func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        if token == "" {
            http.Error(w, "未授权访问", http.StatusUnauthorized)
            return // 不调用 next，中断链条
        }
        // 验证 token 逻辑...
        next.ServeHTTP(w, r)
    })
}

// 中间件链式组装
func Chain(handler http.Handler, middlewares ...Middleware) http.Handler {
    // 从后往前包装，确保执行顺序正确
    for i := len(middlewares) - 1; i >= 0; i-- {
        handler = middlewares[i](handler)
    }
    return handler
}

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/api/data", dataHandler)

    // 请求流向：Logging -> Auth -> dataHandler
    wrapped := Chain(mux, LoggingMiddleware, AuthMiddleware)
    http.ListenAndServe(":8080", wrapped)
}
```

<a id="s06"></a>

## 06 · http.Client 配置详解

```go
// ========== 生产级 HTTP 客户端配置 ==========
func NewHTTPClient() *http.Client {
    transport := &http.Transport{
        // 连接池配置
        MaxIdleConns:        100,              // 全局最大空闲连接数
        MaxIdleConnsPerHost: 10,               // 每个 Host 最大空闲连接
        MaxConnsPerHost:     50,               // 每个 Host 最大连接数（含活跃+空闲）
        IdleConnTimeout:     90 * time.Second, // 空闲连接超时回收

        // 连接建立超时
        DialContext: (&net.Dialer{
            Timeout:   5 * time.Second,  // TCP 连接超时
            KeepAlive: 30 * time.Second, // TCP Keep-Alive 间隔
        }).DialContext,

        // TLS 握手超时
        TLSHandshakeTimeout: 5 * time.Second,

        // HTTP/2 支持（默认开启）
        ForceAttemptHTTP2: true,
    }

    return &http.Client{
        Timeout:   30 * time.Second, // 请求总超时（含连接+读写）
        Transport: transport,
    }
}
```

| 超时参数 | 默认值 | 建议值 | 说明 |
|---------|--------|--------|------|
| `Client.Timeout` | 0（无超时） | 10-30s | 整个请求生命周期超时 |
| `DialContext.Timeout` | 30s | 3-5s | TCP 连接建立超时 |
| `TLSHandshakeTimeout` | 10s | 3-5s | TLS 握手超时 |
| `IdleConnTimeout` | 90s | 60-90s | 空闲连接存活时间 |
| `MaxIdleConnsPerHost` | 2 | 10-50 | 默认值太小，高并发必须调大 |

<a id="s07"></a>

## 07 · 常见陷阱与最佳实践

```go
// ========== 陷阱一：不关闭 Response Body 导致连接泄漏 ==========
// 错误写法
func bad() {
    resp, err := http.Get("https://api.example.com/data")
    if err != nil {
        log.Fatal(err)
    }
    // 忘记关闭 Body！TCP 连接无法复用，连接池耗尽
    data, _ := io.ReadAll(resp.Body)
    fmt.Println(string(data))
}

// 正确写法
func good() {
    resp, err := http.Get("https://api.example.com/data")
    if err != nil {
        log.Fatal(err)
    }
    defer resp.Body.Close() // 必须关闭，即使不读取内容

    // 即使不需要 Body 内容，也要 drain 掉确保连接可复用
    // io.Copy(io.Discard, resp.Body)

    data, _ := io.ReadAll(resp.Body)
    fmt.Println(string(data))
}

// ========== 陷阱二：使用 http.DefaultClient（无超时） ==========
// http.Get() 内部使用 DefaultClient，Timeout 为 0
// 请求可能无限阻塞，拖垮整个服务
resp, _ := http.Get("https://slow-api.com") // 危险！

// ========== 陷阱三：高并发下 MaxIdleConnsPerHost 过小 ==========
// 默认值为 2，意味着每个 Host 只复用 2 个连接
// 大量短连接创建/销毁，TIME_WAIT 暴增

// ========== 陷阱四：Server 不设置超时 ==========
// 慢客户端可发起 Slowloris 攻击
server := &http.Server{
    Addr:         ":8080",
    ReadTimeout:  5 * time.Second,  // 必须设置
    WriteTimeout: 10 * time.Second, // 必须设置
    IdleTimeout:  120 * time.Second,
}
```

<a id="s08"></a>

## 08 · 优雅关闭（Graceful Shutdown）

```go
func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/", homeHandler)

    server := &http.Server{
        Addr:    ":8080",
        Handler: mux,
    }

    // 在 goroutine 中启动服务
    go func() {
        log.Println("服务启动于 :8080")
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("服务异常退出: %v", err)
        }
    }()

    // 监听系统信号
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit
    log.Println("收到关闭信号，开始优雅关闭...")

    // 给正在处理的请求最多 30 秒完成
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatalf("优雅关闭失败: %v", err)
    }
    log.Println("服务已安全退出")
}
```

<a id="s09"></a>

## 09 · 请求并发处理模型

```mermaid
graph LR
    A[Listener.Accept] --> B[conn1 - goroutine]
    A --> C[conn2 - goroutine]
    A --> D[conn3 - goroutine]
    A --> E[... connN - goroutine]

    B --> B1[读请求 -> 路由 -> Handler -> 写响应]
    C --> C1[读请求 -> 路由 -> Handler -> 写响应]
    D --> D1[读请求 -> 路由 -> Handler -> 写响应]

    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style C fill:#bbf,stroke:#333
    style D fill:#bbf,stroke:#333
```

---

[← 上一篇 · slice、map 与底层存储](Day07-slice与map底层.md) · [本单元目录](../../CATALOG.md#unit-17) · [下一篇 · Gin 路由与中间件 →](Day09-Gin框架实战.md)
