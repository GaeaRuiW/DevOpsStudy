# Gin 路由与中间件

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [17 Go 服务开发与部署](../../CATALOG.md#unit-17) · 第 02 课

> **学习目标**　鉴权失败时，如何阻止后续处理器继续执行？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么选择 Gin](#s01)
- [02 · 中间件链实现原理](#s02)
- [03 · 请求绑定与验证](#s03)
- [04 · 统一响应包装](#s04)
- [05 · JWT 认证中间件](#s05)
- [06 · 项目分层结构](#s06)
- [07 · 路由分组与中间件挂载](#s07)
- [08 · 优雅关闭](#s08)
- [09 · 错误处理与 Recovery](#s09)

</details>

> Gin 是 Go 生态中最流行的 HTTP 框架，基于 radix tree 路由实现高性能请求分发。它在 [net/http 请求处理与连接复用](Day08-net-http标准库.md) 之上提供了路由分组、中间件链、请求绑定等生产级特性。掌握 Gin 需要同时理解 [Go 与消息队列、缓存集成](Day12-Go中间件集成.md)（日志/认证/限流）和 [Go 项目分层与工程化](Day13-Go项目结构与工程化.md)（分层架构设计）。

---

<a id="s01"></a>

## 01 · 为什么选择 Gin

```mermaid
graph LR
    A[Gin 核心优势] --> B[Radix Tree 路由<br/>O(len) 匹配]
    A --> C[中间件链<br/>洋葱模型]
    A --> D[请求绑定/验证<br/>一行搞定]
    A --> E[错误恢复<br/>Recovery 中间件]
    A --> F[高性能<br/>零内存分配路由]
```

| 特性 | net/http | Gin | 说明 |
|------|----------|-----|------|
| 路由匹配 | 前缀匹配 | Radix Tree | Gin 支持路径参数 `:id`、通配符 `*path` |
| 中间件 | 手动包装 | 内置链式调用 | `c.Next()` / `c.Abort()` |
| 参数绑定 | 手动解析 | `ShouldBind` 系列 | JSON/Form/URI/Query 一键绑定 |
| 路由分组 | 不支持 | `Group()` | 支持按前缀和中间件分组 |
| 性能 | 基准 | ~40x 更快 | httprouter 基础上优化 |

<a id="s02"></a>

## 02 · 中间件链实现原理

```mermaid
sequenceDiagram
    participant R as 请求进入
    participant M1 as Logger 中间件
    participant M2 as Auth 中间件
    participant H as Handler
    participant M2R as Auth 返回
    participant M1R as Logger 返回

    R->>M1: 进入 Logger（c.Next 前）
    M1->>M2: c.Next() → 进入 Auth（c.Next 前）
    M2->>H: c.Next() → 执行 Handler
    H->>M2R: Handler 返回 → Auth（c.Next 后）
    M2R->>M1R: Auth 返回 → Logger（c.Next 后）
    Note over M1,M1R: 洋葱模型：请求穿入，响应穿出
```

```go
// Gin 中间件链核心实现（简化版）
type Context struct {
    handlers HandlersChain // 所有中间件+最终 Handler 的切片
    index    int8          // 当前执行到的位置
}

// Next 方法：递增 index 并依次调用后续 handler
func (c *Context) Next() {
    c.index++
    for c.index < int8(len(c.handlers)) {
        c.handlers[c.index](c) // 执行下一个中间件
        c.index++
    }
}

// Abort 方法：将 index 设为最大值，阻止后续中间件执行
func (c *Context) Abort() {
    c.index = abortIndex // const abortIndex = 63
}

// AbortWithStatusJSON：中断并返回错误响应
func (c *Context) AbortWithStatusJSON(code int, obj interface{}) {
    c.Abort()
    c.JSON(code, obj)
}
```

<a id="s03"></a>

## 03 · 请求绑定与验证

```go
// 请求模型定义（使用 validator 标签）
type CreateUserReq struct {
    Username string `json:"username" binding:"required,min=3,max=20"`  // 必填，3-20 字符
    Email    string `json:"email" binding:"required,email"`            // 必填，邮箱格式
    Age      int    `json:"age" binding:"required,gte=18,lte=120"`     // 必填，18-120
    Role     string `json:"role" binding:"oneof=admin user guest"`     // 枚举值验证
}

func CreateUser(c *gin.Context) {
    var req CreateUserReq

    // ShouldBindJSON：绑定 JSON 并验证，失败不会自动写响应
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{
            "code":    400,
            "message": "参数验证失败",
            "errors":  translateErrors(err), // 翻译验证错误为中文
        })
        return
    }

    // 业务逻辑处理...
    c.JSON(http.StatusCreated, gin.H{
        "code":    0,
        "message": "创建成功",
        "data":    map[string]string{"username": req.Username},
    })
}

// 路径参数和查询参数绑定
type ListUsersReq struct {
    Page     int    `form:"page" binding:"required,min=1"`      // 查询参数 ?page=1
    PageSize int    `form:"page_size" binding:"required,max=100"` // 查询参数 ?page_size=10
    Keyword  string `form:"keyword"`                              // 可选参数
}

type UserIDURI struct {
    ID uint64 `uri:"id" binding:"required,min=1"` // 路径参数 /users/:id
}

func GetUser(c *gin.Context) {
    var uri UserIDURI
    if err := c.ShouldBindUri(&uri); err != nil {
        c.JSON(400, gin.H{"error": "无效的用户 ID"})
        return
    }
    // 使用 uri.ID 查询...
}
```

<a id="s04"></a>

## 04 · 统一响应包装

```go
// 统一响应结构体
type Response struct {
    Code    int         `json:"code"`              // 业务状态码：0 成功，非 0 失败
    Message string      `json:"message"`           // 提示信息
    Data    interface{} `json:"data,omitempty"`     // 响应数据
    TraceID string      `json:"trace_id,omitempty"` // 链路追踪 ID
}

// 成功响应
func Success(c *gin.Context, data interface{}) {
    c.JSON(http.StatusOK, Response{
        Code:    0,
        Message: "success",
        Data:    data,
        TraceID: c.GetString("trace_id"),
    })
}

// 错误响应
func Error(c *gin.Context, httpCode int, bizCode int, msg string) {
    c.JSON(httpCode, Response{
        Code:    bizCode,
        Message: msg,
        TraceID: c.GetString("trace_id"),
    })
}

// 在 Handler 中使用
func GetUserHandler(c *gin.Context) {
    user, err := userService.GetByID(c, id)
    if err != nil {
        Error(c, 500, 50001, "查询用户失败")
        return
    }
    Success(c, user)
}
```

<a id="s05"></a>

## 05 · JWT 认证中间件

```go
func JWTAuthMiddleware(secret string) gin.HandlerFunc {
    return func(c *gin.Context) {
        // 从 Header 提取 token
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.AbortWithStatusJSON(401, gin.H{"code": 40100, "message": "缺少认证令牌"})
            return
        }

        // 解析 Bearer Token
        parts := strings.SplitN(authHeader, " ", 2)
        if len(parts) != 2 || parts[0] != "Bearer" {
            c.AbortWithStatusJSON(401, gin.H{"code": 40101, "message": "令牌格式错误"})
            return
        }

        // 验证并解析 JWT
        claims, err := ParseToken(parts[1], secret)
        if err != nil {
            c.AbortWithStatusJSON(401, gin.H{"code": 40102, "message": "令牌无效或已过期"})
            return
        }

        // 将用户信息存入 Context，后续 Handler 可通过 c.Get 获取
        c.Set("user_id", claims.UserID)
        c.Set("username", claims.Username)
        c.Next() // 放行，继续执行后续中间件和 Handler
    }
}
```

<a id="s06"></a>

## 06 · 项目分层结构

```mermaid
graph TB
    subgraph Gin应用分层架构
        Router[Router 路由层<br/>路由定义 + 中间件绑定] --> Handler[Handler 控制器层<br/>参数绑定/验证 + 调用 Service]
        Handler --> Service[Service 业务层<br/>核心业务逻辑 + 事务编排]
        Service --> Repo[Repository 数据层<br/>数据库/缓存 CRUD 操作]
        Repo --> DB[(MySQL / Redis)]
    end
```

```
project/
├── cmd/
│   └── server/
│       └── main.go          // 入口：初始化配置、路由、启动服务
├── internal/
│   ├── handler/             // 控制器层：参数校验、调用 service、返回响应
│   │   ├── user.go
│   │   └── order.go
│   ├── service/             // 业务层：核心逻辑、事务编排
│   │   ├── user.go
│   │   └── order.go
│   ├── repository/          // 数据层：数据库操作封装
│   │   ├── user.go
│   │   └── order.go
│   ├── model/               // 数据模型定义
│   │   ├── user.go
│   │   └── order.go
│   ├── middleware/           // 中间件：JWT、日志、限流、CORS
│   │   ├── auth.go
│   │   ├── logger.go
│   │   └── ratelimit.go
│   └── router/              // 路由注册
│       └── router.go
├── pkg/                     // 可复用工具包
│   ├── response/            // 统一响应封装
│   └── errcode/             // 错误码定义
├── configs/                 // 配置文件
└── go.mod
```

<a id="s07"></a>

## 07 · 路由分组与中间件挂载

```go
func SetupRouter(engine *gin.Engine) {
    // 全局中间件
    engine.Use(middleware.Logger(), middleware.Recovery())

    // 公开接口（无需认证）
    public := engine.Group("/api/v1")
    {
        public.POST("/register", handler.Register)
        public.POST("/login", handler.Login)
        public.GET("/health", handler.HealthCheck)
    }

    // 需要认证的接口
    auth := engine.Group("/api/v1")
    auth.Use(middleware.JWTAuthMiddleware("my-secret"))
    {
        auth.GET("/users/me", handler.GetCurrentUser)
        auth.PUT("/users/me", handler.UpdateUser)
        auth.GET("/orders", handler.ListOrders)
        auth.POST("/orders", handler.CreateOrder)
    }

    // 管理员接口（认证 + 权限校验）
    admin := engine.Group("/api/v1/admin")
    admin.Use(middleware.JWTAuthMiddleware("my-secret"), middleware.AdminOnly())
    {
        admin.GET("/users", handler.AdminListUsers)
        admin.DELETE("/users/:id", handler.AdminDeleteUser)
    }
}
```

<a id="s08"></a>

## 08 · 优雅关闭

```go
func main() {
    engine := gin.Default()
    SetupRouter(engine)

    server := &http.Server{
        Addr:    ":8080",
        Handler: engine,
    }

    // 后台启动 HTTP 服务
    go func() {
        if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatalf("启动失败: %v", err)
        }
    }()

    // 等待中断信号
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Println("正在关闭服务...")

    // 给予 10 秒处理剩余请求
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatalf("优雅关闭失败: %v", err)
    }
    log.Println("服务已退出")
}
```

<a id="s09"></a>

## 09 · 错误处理与 Recovery

```go
// 自定义 Recovery 中间件，捕获 panic 并返回 JSON 格式错误
func CustomRecovery() gin.HandlerFunc {
    return func(c *gin.Context) {
        defer func() {
            if err := recover(); err != nil {
                // 记录堆栈信息
                stack := string(debug.Stack())
                log.Printf("[PANIC RECOVERY] err=%v\nstack:\n%s", err, stack)

                // 返回 500 错误（不暴露内部细节）
                c.AbortWithStatusJSON(500, gin.H{
                    "code":    50000,
                    "message": "服务器内部错误",
                })
            }
        }()
        c.Next()
    }
}
```

---

[← 上一篇 · net/http 请求处理与连接复用](Day08-net-http标准库.md) · [本单元目录](../../CATALOG.md#unit-17) · [下一篇 · gRPC 与 Protobuf 接口设计 →](Day10-gRPC与Protobuf.md)
