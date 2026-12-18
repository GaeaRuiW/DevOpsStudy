# Go 接口与错误处理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [16 Go 并发与语言基础](../../CATALOG.md#unit-16) · 第 05 课

> **学习目标**　错误被包装以后，如何判定其类型和来源？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · Interface 基础：隐式实现与鸭子类型](#s01)
- [02 · Interface 底层结构：iface 与 eface](#s02)
- [03 · 空接口 interface{} / any 与类型断言](#s03)
- [04 · 经典陷阱：nil interface vs interface holding nil](#s04)
- [05 · Error 作为 Interface](#s05)
- [06 · Error Wrapping：错误链](#s06)
- [07 · Sentinel Error vs 自定义类型 vs Error Wrapping 决策](#s07)
- [08 · 为什么 Go 没有 try-catch](#s08)
- [09 · panic / recover：最后的防线](#s09)
- [10 · Interface 使用的性能考量](#s10)

</details>

> 关联知识：[Go 内存分配与垃圾回收](Day06-Go内存管理与GC.md)（interface 导致逃逸分析）、[slice、map 与底层存储](Day07-slice与map底层.md)（类型系统基础）、[sync 包与并发原语](Day03-sync包与并发原语.md)（error group 模式）

---

<a id="s01"></a>

## 01 · Interface 基础：隐式实现与鸭子类型

Go 的 interface 采用**隐式实现**——不需要 `implements` 关键字。只要一个类型实现了 interface 定义的所有方法，它就自动满足该 interface。这是 Go 与 Java/C++ 最大的区别之一。

```go
// 定义 interface
type Writer interface {
    Write(data []byte) (int, error)
}

// FileWriter 没有声明 "implements Writer"，但它实现了 Write 方法
type FileWriter struct {
    Path string
}

func (fw *FileWriter) Write(data []byte) (int, error) {
    // 写文件逻辑...
    return len(data), nil
}

// 编译期自动满足 Writer interface
var w Writer = &FileWriter{Path: "/tmp/log"}
```

**为什么这样设计？** 解耦定义方和实现方。你写的 Gin auth 服务中，`gin.HandlerFunc` 本质就是一个函数签名约束，不需要显式声明实现关系。这种设计让第三方库之间可以互相适配，而不需要相互依赖。

---

<a id="s02"></a>

## 02 · Interface 底层结构：iface 与 eface

Go runtime 中 interface 变量有两种内部表示：

```mermaid
graph LR
    subgraph "iface（非空接口）"
        A[tab *itab] --> C[itab: 接口类型 + 具体类型 + 方法表]
        B[data unsafe.Pointer] --> D[实际数据]
    end

    subgraph "eface（空接口 interface{}/any）"
        E[_type *_type] --> G[类型元数据]
        F[data unsafe.Pointer] --> H[实际数据]
    end
```

| 结构 | 字段 | 含义 | 使用场景 |
|------|------|------|----------|
| `iface` | `tab *itab` + `data *unsafe.Pointer` | tab 包含接口类型信息、具体类型信息和方法表 | 有方法定义的 interface，如 `io.Writer`、`error` |
| `eface` | `_type *_type` + `data *unsafe.Pointer` | 只存类型元信息，无方法表 | 空接口 `interface{}` / `any` |

源码层面（`runtime/runtime2.go`）：

```go
// 非空接口的内部结构
type iface struct {
    tab  *itab          // itab = 接口类型 + 具体类型 + 方法地址表
    data unsafe.Pointer // 指向实际值的指针
}

// 空接口的内部结构
type eface struct {
    _type *_type         // 类型元数据
    data  unsafe.Pointer // 指向实际值的指针
}

// itab 缓存了具体类型对接口方法的实现
type itab struct {
    inter *interfacetype // 接口的类型描述
    _type *_type         // 具体类型描述
    hash  uint32         // _type.hash 的副本，用于快速类型断言
    _     [4]byte
    fun   [1]uintptr     // 方法表（变长数组，存放方法地址）
}
```

**关键理解**：interface 变量 = 类型信息 + 数据指针，两个字段都为 nil 时 interface 才是 nil。

---

<a id="s03"></a>

## 03 · 空接口 interface{} / any 与类型断言

`any` 是 Go 1.18 引入的 `interface{}` 别名。空接口可以持有任何类型的值。

```go
// 类型断言 —— 安全模式（推荐）
func process(i interface{}) {
    // v, ok 模式不会 panic
    if s, ok := i.(string); ok {
        fmt.Println("字符串:", s)
        return
    }
    if n, ok := i.(int); ok {
        fmt.Println("整数:", n)
        return
    }
}

// type switch —— 多类型判断的优雅写法
func describe(i any) string {
    switch v := i.(type) {
    case string:
        return "string: " + v
    case int:
        return fmt.Sprintf("int: %d", v)
    case error:
        return "error: " + v.Error()
    default:
        return fmt.Sprintf("unknown: %T", v)
    }
}
```

**何时使用空接口**：JSON 解析未知结构（`map[string]interface{}`）、通用容器。但泛型（Go 1.18+）出来后，应优先考虑泛型以保留类型安全。

---

<a id="s04"></a>

## 04 · 经典陷阱：nil interface vs interface holding nil

这是 Go 常见的陷阱，也是实际生产中的 bug 来源：

```go
type MyError struct {
    Code int
    Msg  string
}

func (e *MyError) Error() string {
    return fmt.Sprintf("code=%d, msg=%s", e.Code, e.Msg)
}

func doSomething(fail bool) error {
    var err *MyError  // nil 指针，类型是 *MyError
    if fail {
        err = &MyError{Code: 500, Msg: "内部错误"}
    }
    return err // 即使 err == nil，返回后 error 也不是 nil！
}

func main() {
    err := doSomething(false) // 没有出错
    if err != nil {
        // 会进到这里！因为 interface 的 tab != nil
        fmt.Println("出错了:", err) // panic: nil pointer dereference
    }
}
```

**为什么？** 用 iface 结构来解释：

```mermaid
graph TB
    subgraph "return err 之后的 error interface"
        A["tab: *itab"] -->|"不是 nil！"| B["inter=error, _type=*MyError, fun=Error方法地址"]
        C["data: unsafe.Pointer"] -->|"nil"| D["nil"]
    end
    E["err != nil ?"] -->|"tab != nil 所以 true"| F["进入 if 分支"]
```

| 场景 | tab | data | `== nil` 结果 |
|------|-----|------|---------------|
| `var err error`（真正的 nil interface） | nil | nil | `true` |
| `var err error = (*MyError)(nil)` | 非 nil（有类型信息） | nil | `false` |

**正确写法**：

```go
func doSomething(fail bool) error {
    if fail {
        return &MyError{Code: 500, Msg: "内部错误"}
    }
    return nil // 直接返回 nil，不要返回具体类型的 nil 指针
}
```

**记忆口诀**：永远不要把一个具体类型的 nil 指针赋给 interface 变量再返回，直接返回 `nil`。

---

<a id="s05"></a>

## 05 · Error 作为 Interface

Go 的 error 就是一个最简单的 interface：

```go
// 标准库定义
type error interface {
    Error() string
}
```

任何实现了 `Error() string` 方法的类型都是 error。这就是 Go 的错误处理哲学——**error 是值（errors are values）**，不是异常。

```go
// 自定义错误类型
type APIError struct {
    StatusCode int
    Message    string
    RequestID  string
}

func (e *APIError) Error() string {
    return fmt.Sprintf("[%d] %s (request_id=%s)", e.StatusCode, e.Message, e.RequestID)
}

// 可以携带结构化信息，方便日志和监控
func callAPI() error {
    return &APIError{
        StatusCode: 503,
        Message:    "service unavailable",
        RequestID:  "req-abc-123",
    }
}
```

---

<a id="s06"></a>

## 06 · Error Wrapping：错误链

Go 1.13 引入了错误链机制，这是现代 Go 错误处理的核心：

```go
import (
    "errors"
    "fmt"
    "os"
)

// %w 包装错误，形成错误链
func readConfig(path string) error {
    _, err := os.ReadFile(path)
    if err != nil {
        return fmt.Errorf("读取配置文件 %s 失败: %w", path, err) // %w 是关键
    }
    return nil
}

func initApp() error {
    err := readConfig("/etc/app/config.yaml")
    if err != nil {
        return fmt.Errorf("应用初始化失败: %w", err)
    }
    return nil
}

func main() {
    err := initApp()

    // errors.Is —— 沿着错误链判断是否包含某个特定错误
    if errors.Is(err, os.ErrNotExist) {
        fmt.Println("配置文件不存在，使用默认配置")
    }

    // errors.As —— 沿着错误链提取某个特定类型的错误
    var apiErr *APIError
    if errors.As(err, &apiErr) {
        fmt.Printf("API 错误: status=%d, request=%s\n", apiErr.StatusCode, apiErr.RequestID)
    }

    // 打印完整错误链
    fmt.Println(err)
    // 输出: 应用初始化失败: 读取配置文件 /etc/app/config.yaml 失败: open ...: no such file or directory
}
```

---

<a id="s07"></a>

## 07 · Sentinel Error vs 自定义类型 vs Error Wrapping 决策

| 方案 | 示例 | 适用场景 | 注意事项 |
|------|------|----------|----------|
| **Sentinel Error** | `var ErrNotFound = errors.New("not found")` | 简单的、全局的错误标识 | 用 `errors.Is()` 判断，不要用 `==` |
| **自定义 Error 类型** | `type ValidationError struct{...}` | 需要携带结构化上下文信息 | 用 `errors.As()` 提取 |
| **Error Wrapping** | `fmt.Errorf("context: %w", err)` | 添加上下文，保留原始错误 | 形成链，Is/As 可穿透 |

```mermaid
graph TD
    A["需要处理错误？"] --> B{"需要判断具体错误类型？"}
    B -->|"是：固定几种错误"| C["Sentinel Error + errors.Is"]
    B -->|"是：需要错误详情"| D["自定义 Error 类型 + errors.As"]
    B -->|"否：只需添加上下文"| E["Error Wrapping + fmt.Errorf %w"]
```

---

<a id="s08"></a>

## 08 · 为什么 Go 没有 try-catch

Go 的设计哲学：**错误是正常的控制流，不是异常**。

| 对比 | try-catch（Java/Python） | Go error 返回值 |
|------|---------------------------|-----------------|
| 错误可见性 | 隐式，调用者可能不知道会抛什么异常 | 显式，返回值中清楚标明 |
| 控制流 | 跳跃式，可能跨越多层调用栈 | 线性，就地处理 |
| 性能 | 抛异常有栈展开开销 | 返回值几乎零开销 |
| 代码风格 | 集中处理 | 逐层处理并添加上下文 |

代价是 `if err != nil` 会比较啰嗦，但好处是**每个调用点的错误处理都是显式的**，适合构建高可靠的后端服务。

---

<a id="s09"></a>

## 09 · panic / recover：最后的防线

`panic` 不是常规错误处理手段，只用于**真正不可恢复的情况**：

```go
// 不要这样用 panic
func divide(a, b int) int {
    if b == 0 {
        panic("除零错误") // 应该返回 error
    }
    return a / b
}

// panic 的合理使用：程序初始化阶段
func mustLoadConfig() *Config {
    cfg, err := loadConfig()
    if err != nil {
        panic("无法加载核心配置，服务无法启动: " + err.Error())
    }
    return cfg
}

// defer + recover：防止 goroutine panic 导致整个进程崩溃
func safeHandler(w http.ResponseWriter, r *http.Request) {
    defer func() {
        if rec := recover(); rec != nil {
            // 记录 panic 堆栈，返回 500
            log.Printf("panic recovered: %v\n%s", rec, debug.Stack())
            http.Error(w, "Internal Server Error", 500)
        }
    }()

    // 业务逻辑...可能 panic
    handleRequest(w, r)
}
```

**实际场景**：你写 Gin 服务时，Gin 框架内部就用了 `Recovery()` 中间件做 defer+recover，保证单个请求 panic 不会打垮整个服务。

```go
// Gin 中间件就是这个原理
router := gin.Default() // Default() 自带 Logger + Recovery 中间件
```

---

<a id="s10"></a>

## 10 · Interface 使用的性能考量

interface 调用涉及**动态分派**（通过 itab 方法表查找），比直接调用慢。在热路径上需要注意：

```go
// 直接调用 —— 编译器可以内联
buf.Write(data)

// 通过 interface 调用 —— 无法内联，多一次间接寻址
var w io.Writer = buf
w.Write(data)
```

另外，把值类型赋给 interface 会触发**逃逸到堆**（因为 interface 的 data 字段存指针），这与 [Go 内存分配与垃圾回收](Day06-Go内存管理与GC.md) 中的逃逸分析直接相关。

---

[← 上一篇 · context 与任务取消](Day04-context包.md) · [本单元目录](../../CATALOG.md#unit-16) · [下一篇 · Go 内存分配与垃圾回收 →](Day06-Go内存管理与GC.md)
