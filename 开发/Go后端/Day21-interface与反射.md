# Go 接口表示与反射

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 07 课

> **学习目标**　接口保存空指针时，为什么与 nil 比较可能为假？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · Interface 内部结构](#s01)
- [02 · nil interface 陷阱](#s02)
- [03 · Type Assertion 内部机制](#s03)
- [04 · 反射基础](#s04)
- [05 · 反射修改值：CanSet 陷阱](#s05)
- [06 · 反射的性能开销](#s06)
- [07 · 反射的正确使用场景](#s07)
- [08 · Interface 组合与泛型](#s08)

</details>

> **延伸阅读**　interface 的动态分派涉及方法表查找，与 C++ vtable 概念类似但实现不同。反射在 JSON 序列化（`encoding/json`）和 ORM 中大量使用。空 interface `any` 在 Go 1.18 泛型出现后，很多场景可以被 `[T any]` 替代。

---

<a id="s01"></a>

## 01 · Interface 内部结构

Go 的 interface 在 runtime 中有两种表示：

| 类型 | 内部结构 | 使用场景 |
|------|---------|---------|
| **iface** | `(itab*, data*)` | 有方法的 interface（如 `io.Reader`） |
| **eface** | `(_type*, data*)` | 空 interface（`interface{}` / `any`） |

```mermaid
graph LR
    subgraph IFACE ["iface（有方法的 interface）"]
        direction TB
        TAB["itab*<br/>接口类型 + 具体类型 + 方法表"]
        DATA1["data*<br/>指向具体值"]
    end

    subgraph EFACE ["eface（空 interface）"]
        direction TB
        TYPE["_type*<br/>具体类型信息"]
        DATA2["data*<br/>指向具体值"]
    end

    subgraph ITAB ["itab 结构体"]
        direction TB
        INTER["inter: 接口类型描述<br/>（如 io.Reader 的方法列表）"]
        CTYPE["_type: 具体类型描述<br/>（如 *os.File 的类型信息）"]
        HASH["hash: 类型 hash<br/>（加速 type assertion）"]
        FUN["fun[]: 方法表<br/>具体类型实现接口方法的函数指针"]
    end

    TAB --> ITAB

    style IFACE fill:#d6eaf8,stroke:#2980b9
    style EFACE fill:#d5f5e3,stroke:#27ae60
    style ITAB fill:#fdebd0,stroke:#e67e22
```

**关键理解**：
- `itab` 是 `(接口类型, 具体类型)` 的组合，**全局缓存**在哈希表中，只计算一次
- `data` 指针指向具体值——如果具体值小于等于一个指针大小，直接存在 data 中（优化）
- `fun[]` 是方法表——存的是具体类型实现接口各方法的函数指针

---

<a id="s02"></a>

## 02 · nil interface 陷阱

这是 Go 中最臭名昭著的陷阱之一：

```go
type MyError struct {
    Code int
    Msg  string
}

func (e *MyError) Error() string {
    return fmt.Sprintf("error %d: %s", e.Code, e.Msg)
}

func getError(hasErr bool) error {
    var err *MyError // *MyError 类型的零值 = nil 指针
    if hasErr {
        err = &MyError{Code: 500, Msg: "internal error"}
    }
    return err // 即使 err == nil，也返回了非 nil 的 error interface！
}

func main() {
    err := getError(false)
    if err != nil {
        fmt.Println("got error!") // 会执行！因为 err 的 itab 不为 nil
    }
}
```

**原理解剖**：

| 情况 | iface.itab | iface.data | `== nil` |
|------|-----------|------------|----------|
| `var err error`（未赋值） | nil | nil | **true** |
| `var err error = (*MyError)(nil)` | `*MyError` 的 itab | nil | **false** |
| `var err error = &MyError{500, "oops"}` | `*MyError` 的 itab | → MyError 实例 | false |

> **核心**：interface 判 nil 需要 `itab == nil && data == nil`。当你把一个 nil 的具体类型指针赋给 interface 时，itab 被填上了具体类型信息，所以 `!= nil`。

**修复方案**：

```go
// 方案 1：直接返回 error interface 类型的 nil
func getError(hasErr bool) error {
    if hasErr {
        return &MyError{Code: 500, Msg: "internal error"}
    }
    return nil // 直接返回 nil，不经过具体类型变量
}

// 方案 2：在调用方检查具体值
func isReallyNil(err error) bool {
    if err == nil {
        return true
    }
    // 用反射检查 data 是否为 nil
    v := reflect.ValueOf(err)
    return v.Kind() == reflect.Ptr && v.IsNil()
}
```

---

<a id="s03"></a>

## 03 · Type Assertion 内部机制

```go
var r io.Reader = os.Stdin

// type assertion：检查 interface 的具体类型
f, ok := r.(*os.File) // 成功：f = *os.File 具体值，ok = true
```

**内部过程**：
1. 取出 iface 的 itab
2. 比较 itab 中的 `_type`（具体类型）与目标类型是否匹配
3. 利用 itab 中的 `hash` 字段加速比较
4. 匹配成功 → 返回 data 指针；失败 → `ok = false`

**Type Switch 的性能**：

```go
switch v := i.(type) {
case *os.File:
    // itab 比较
case *bytes.Buffer:
    // itab 比较
default:
    // fallthrough
}
```

> **性能**：type assertion/switch 在 Go 中很快（几纳秒级），因为 itab 是全局缓存的，比较只需对比指针。

---

<a id="s04"></a>

## 04 · 反射基础

```go
import "reflect"

type User struct {
    Name string `json:"name" validate:"required"`
    Age  int    `json:"age"`
}

func inspectStruct(v interface{}) {
    t := reflect.TypeOf(v)
    val := reflect.ValueOf(v)

    // 如果传入的是指针，获取元素类型
    if t.Kind() == reflect.Ptr {
        t = t.Elem()
        val = val.Elem()
    }

    fmt.Printf("Type: %s, NumField: %d\n", t.Name(), t.NumField())

    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        value := val.Field(i)
        tag := field.Tag.Get("json")
        fmt.Printf("  %s (%s) = %v [json:%s]\n",
            field.Name, field.Type, value.Interface(), tag)
    }
}

func main() {
    u := User{Name: "Alice", Age: 30}
    inspectStruct(u)
    // Type: User, NumField: 2
    //   Name (string) = Alice [json:name]
    //   Age (int) = 30 [json:age]
}
```

---

<a id="s05"></a>

## 05 · 反射修改值：CanSet 陷阱

```go
// 错误：传值 → reflect.Value 不可寻址 → CanSet() == false
func wrongSet(v interface{}) {
    val := reflect.ValueOf(v)
    val.Field(0).SetString("Bob") // panic: reflect.Value.SetString using unaddressable value
}

// 正确：传指针 → Elem() 获取可寻址的 Value
func rightSet(v interface{}) {
    val := reflect.ValueOf(v).Elem() // 指针解引用 → 可寻址
    if val.Field(0).CanSet() {
        val.Field(0).SetString("Bob") // 成功
    }
}

func main() {
    u := User{Name: "Alice", Age: 30}
    rightSet(&u) // 必须传指针！
    fmt.Println(u.Name) // "Bob"
}
```

**CanSet 规则**：
- 必须传指针，通过 `Elem()` 解引用后才可寻址
- 字段必须是**导出的**（首字母大写），未导出字段 CanSet() = false

---

<a id="s06"></a>

## 06 · 反射的性能开销

```go
// Benchmark 对比：直接访问 vs 反射访问
func BenchmarkDirect(b *testing.B) {
    u := User{Name: "Alice", Age: 30}
    for i := 0; i < b.N; i++ {
        _ = u.Name // 直接访问：~0.3ns
    }
}

func BenchmarkReflect(b *testing.B) {
    u := User{Name: "Alice", Age: 30}
    v := reflect.ValueOf(u)
    for i := 0; i < b.N; i++ {
        _ = v.Field(0).String() // 反射访问：~50ns
    }
}

func BenchmarkTypeAssert(b *testing.B) {
    var i interface{} = User{Name: "Alice", Age: 30}
    for i := 0; i < b.N; i++ {
        _ = i.(User).Name // type assertion：~2ns
    }
}
```

| 方式 | 耗时 | 倍数 |
|------|------|------|
| 直接字段访问 | ~0.3ns | 1x |
| Type Assertion | ~2ns | 7x |
| 反射 Field 访问 | ~50ns | 150x |
| 反射 MethodByName 调用 | ~200ns | 600x |

> **结论**：反射比直接访问慢 **100-600 倍**。热路径（如请求处理）避免使用反射。可以在启动时用反射做一次解析，缓存结果（如 `json` 包就是这么做的）。

---

<a id="s07"></a>

## 07 · 反射的正确使用场景

| 场景 | 为什么需要反射 | 替代方案 |
|------|-------------|---------|
| JSON 序列化 | 编译时不知道结构体字段 | 代码生成（easyjson） |
| ORM 映射 | 数据库行 → 结构体 | 代码生成（sqlc） |
| 配置解析 | tag → 字段绑定 | 代码生成 |
| 依赖注入 | 运行时构造对象 | 泛型（Go 1.18+） |
| 模板引擎 | `{{.FieldName}}` 动态访问 | 无（必须反射） |

---

<a id="s08"></a>

## 08 · Interface 组合与泛型

**Interface 组合**：

```go
// io 包中的经典组合
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// ReadWriter = Reader + Writer（嵌入组合）
type ReadWriter interface {
    Reader
    Writer
}
```

**空 Interface vs 泛型（Go 1.18+）**：

```go
// 旧方案：interface{}，无编译时类型检查
func OldMax(a, b interface{}) interface{} {
    // 需要 type assertion，运行时才发现类型错误
    return nil
}

// 新方案：泛型，编译时类型安全
func Max[T constraints.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}
```

| 对比 | `interface{}` / `any` | 泛型 `[T any]` |
|------|----------------------|----------------|
| 类型检查 | 运行时（type assertion） | 编译时 |
| 性能 | 需要装箱/拆箱（堆分配） | 编译器生成特定类型代码 |
| 安全性 | panic on wrong type | 编译错误 |
| 灵活性 | 最高 | 受约束限制 |

---

[← 上一篇 · map 与 slice 的性能陷阱](Day20-map与slice深度.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go 微服务通信与服务发现 →](Day22-微服务通信与服务发现.md)
