# Go GC 调优与 pprof 分析

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 05 课

> **学习目标**　怎样用性能剖析区分分配频繁和对象长期存活？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · Go GC 算法全景](#s01)
- [02 · 三色标记工作原理](#s02)
- [03 · STW 在哪个阶段？](#s03)
- [04 · 逃逸分析（Escape Analysis）](#s04)
- [05 · 减少 GC 压力的实战手段](#s05)
- [06 · pprof 性能分析](#s06)
- [07 · GOGC 与 GOMEMLIMIT 调优](#s07)
- [08 · 实战场景：pprof 火焰图定位 mallocgc](#s08)

</details>

> **延伸阅读**　GC 管理的是堆内存——回顾 [内存管理](../../DevOps/操作系统/内存管理.md) 中栈与堆的区别。容器化部署时 GC 需要感知 [Cgroup](../../DevOps/操作系统/Cgroup.md) 的内存限制，`GOMEMLIMIT` 是 Go 1.19 给出的答案。减少 GC 压力的核心是减少堆分配，这涉及逃逸分析和 `sync.Pool`。

---

<a id="s01"></a>

## 01 · Go GC 算法全景

Go 使用 **并发三色标记清除（Concurrent Tri-color Mark-Sweep）+ 混合写屏障（Hybrid Write Barrier）**。

| 维度 | Go GC | Java G1 GC |
|------|-------|-----------|
| **算法** | 标记-清除（不压缩） | 标记-整理（压缩） |
| **STW 时长** | 通常 < 1ms | 通常 10-200ms |
| **分代** | 无分代（全堆扫描） | 分代（Young / Old / Humongous） |
| **并发** | 标记阶段并发 | 标记和部分清理并发 |
| **碎片处理** | 不压缩（tcmalloc 的 size class 减少碎片） | 压缩整理 |

---

<a id="s02"></a>

## 02 · 三色标记工作原理

```mermaid
graph LR
    subgraph INIT ["初始状态"]
        W1["白色<br/>所有对象"]
    end
    subgraph SCAN ["扫描过程"]
        direction TB
        B1["黑色<br/>已扫描完毕<br/>不可能引用白色"]
        G1["灰色<br/>已发现但子对象<br/>尚未扫描"]
        W2["白色<br/>未被发现<br/>扫描结束即回收"]
    end

    W1 -->|"root set 扫描"| G1
    G1 -->|"扫描子对象<br/>子→灰色"| B1
    W2 -->|"无人引用<br/>= 垃圾"| DEAD["回收"]

    style B1 fill:#2c3e50,color:#fff
    style G1 fill:#95a5a6,color:#fff
    style W2 fill:#ecf0f1,stroke:#bdc3c7
    style DEAD fill:#fadbd8,stroke:#e74c3c
```

**三色标记流程**：
1. **初始**：所有对象为白色
2. **Root Set 扫描**：从栈、全局变量出发，将直接可达对象标灰
3. **并发标记**：取出灰色对象，扫描其引用的子对象（子对象标灰），自己变黑
4. **重复**直到没有灰色对象
5. **清除**：剩余白色对象 = 不可达 = 垃圾，回收其内存

**为什么需要写屏障？**

并发标记时用户代码也在运行，可能发生：黑色对象新引用了一个白色对象 → 白色对象不会再被扫描到 → 被错误回收 → **悬挂指针**！

**混合写屏障（Hybrid Write Barrier, Go 1.8+）**：同时标记**被覆盖的旧引用**和**新写入的引用**为灰色，保证不漏标。

---

<a id="s03"></a>

## 03 · STW 在哪个阶段？

| 阶段 | 是否 STW | 耗时 | 做什么 |
|------|---------|------|--------|
| **Mark Setup** | 是 | ~10-30μs | 开启写屏障、准备 root set |
| **Concurrent Mark** | 否 | 取决于堆大小 | 并发标记（和用户代码同时运行） |
| **Mark Termination** | 是 | ~10-30μs | 关闭写屏障、清理状态 |
| **Concurrent Sweep** | 否 | 后台异步 | 回收白色对象内存 |

---

<a id="s04"></a>

## 04 · 逃逸分析（Escape Analysis）

编译器决定变量分配在**栈**还是**堆**。栈分配零成本回收（函数返回自动释放），堆分配需要 GC 介入。

```bash
# 查看逃逸分析结果
go build -gcflags="-m -m" main.go
```

**常见逃逸模式**：

```go
// 逃逸 1：返回局部变量的指针
func newUser() *User {
    u := User{Name: "test"} // u 逃逸到堆——因为返回了指针
    return &u
}

// 逃逸 2：interface{} 参数
func log(v interface{}) { // v 是 interface → 值必须在堆上
    fmt.Println(v)
}

// 逃逸 3：闭包引用
func counter() func() int {
    n := 0
    return func() int { // n 被闭包捕获 → 逃逸到堆
        n++
        return n
    }
}

// 不逃逸：局部变量，不取地址，不传 interface
func sum(a, b int) int {
    result := a + b // result 分配在栈上，零 GC 成本
    return result
}
```

| 逃逸原因 | 举例 | 是否可避免 |
|---------|------|-----------|
| 返回指针 | `return &obj` | 有时可以返回值而非指针 |
| Interface 参数 | `fmt.Println(x)` | 热路径避免 interface 装箱 |
| 闭包捕获 | `func() { use(x) }` | 参数传值代替闭包捕获 |
| 大对象 | 栈放不下 | 不可避免 |
| 动态大小 | `make([]byte, n)` n 非常量 | 不可避免 |

---

<a id="s05"></a>

## 05 · 减少 GC 压力的实战手段

### `sync.Pool`：临时对象复用池

```go
var bufPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 0, 4096) // 预分配 4KB buffer
    },
}

func handleRequest(data []byte) {
    buf := bufPool.Get().([]byte)  // 从池中取（避免每次 new）
    buf = buf[:0]                  // 重置长度但保留容量
    defer bufPool.Put(buf)         // 用完放回池中

    buf = append(buf, data...)
    process(buf)
}
```

> **注意**：`sync.Pool` 中的对象在**每次 GC 时会被全部清除**。它适合临时对象复用，不适合缓存。

### 预分配 Slice 和 Map

```go
// 差：频繁扩容 → 多次 mallocgc
func bad() []int {
    var s []int
    for i := 0; i < 10000; i++ {
        s = append(s, i) // 多次扩容，每次分配新数组
    }
    return s
}

// 好：一次分配到位
func good() []int {
    s := make([]int, 0, 10000) // 预分配
    for i := 0; i < 10000; i++ {
        s = append(s, i) // 不触发扩容
    }
    return s
}
```

### 减少小对象分配

```go
// 差：每次循环创建临时结构体
for _, item := range items {
    result := &Result{ID: item.ID, Value: process(item)} // 每次堆分配
    results = append(results, result)
}

// 好：预分配 slice，使用值类型
results := make([]Result, len(items)) // 一次分配
for i, item := range items {
    results[i] = Result{ID: item.ID, Value: process(item)} // 栈上赋值
}
```

---

<a id="s06"></a>

## 06 · pprof 性能分析

```go
import (
    "net/http"
    _ "net/http/pprof" // 注册 pprof HTTP 端点
)

func main() {
    go http.ListenAndServe(":6060", nil) // pprof 服务
    // ... 业务代码 ...
}
```

**常用命令**：

```bash
# 堆内存分析（谁分配了最多内存？）
go tool pprof http://localhost:6060/debug/pprof/heap
# 进入交互式界面后：
#   top 10        → 显示分配最多的 10 个函数
#   list funcName → 逐行显示该函数的分配详情
#   web           → 生成 SVG 可视化图

# CPU 分析（谁消耗了最多 CPU？）
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# goroutine 分析
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

---

<a id="s07"></a>

## 07 · GOGC 与 GOMEMLIMIT 调优

### GOGC（默认 100）

**含义**：当堆增长到上次 GC 后存活量的 `(1 + GOGC/100)` 倍时触发 GC。

| GOGC 值 | 效果 | 适用场景 |
|---------|------|---------|
| 100（默认） | 堆增长 2 倍触发 GC | 平衡吞吐和内存 |
| 200 | 堆增长 3 倍才触发 | 内存充裕、追求低 CPU 开销 |
| 50 | 堆增长 1.5 倍触发 | 内存紧张、愿意用 CPU 换内存 |
| off | 关闭 GC | 极端优化（必须配合 GOMEMLIMIT） |

### GOMEMLIMIT（Go 1.19+，容器环境神器）

```bash
# 设定软内存上限 —— 配合容器 Cgroup 内存限制
GOMEMLIMIT=512MiB ./my-service
```

**为什么 K8s 容器需要 GOMEMLIMIT？**

没有 GOMEMLIMIT 时：Go 只看 GOGC 触发 GC → 如果存活对象很少，堆可能增长到远超容器内存限制 → 被 [Cgroup OOM](../../基础概念/Cgroup%20OOM.md) Killer 杀死。

有了 GOMEMLIMIT：Go 在接近限制时会**提前触发 GC**，把堆控制在安全水位内。

```yaml
# K8s 容器推荐配置
containers:
  - name: my-service
    resources:
      limits:
        memory: "1Gi"
    env:
      - name: GOMEMLIMIT
        value: "800MiB"  # 留 200Mi 给栈和非 Go 内存
      - name: GOGC
        value: "100"
```

### GC Trace 调试

```bash
GODEBUG=gctrace=1 ./my-service
# 输出格式：
# gc 1 @0.012s 2%: 0.011+0.58+0.015 ms clock, ...
#    ^GC次数   ^程序运行时间  ^CPU占用  ^STW1+并发标记+STW2
```

---

<a id="s08"></a>

## 08 · 实战场景：pprof 火焰图定位 mallocgc

**场景**：Go 服务在 K8s 中运行，监控发现 CPU 使用率异常高。

```bash
# Step 1：抓 CPU profile（30秒）
go tool pprof -http=:8080 http://svc:6060/debug/pprof/profile?seconds=30

# Step 2：看火焰图 → 发现大量 runtime.mallocgc
# 说明 CPU 时间花在了垃圾回收和内存分配上

# Step 3：抓 heap profile
go tool pprof http://svc:6060/debug/pprof/heap
(pprof) top 10 -cum
# 找到分配最多内存的函数

# Step 4：查看具体代码行
(pprof) list handleRequest
# 发现每次请求都 json.Marshal → 创建大量临时 []byte
```

**优化**案：
1. 用 `sync.Pool` 复用 JSON 编码的 buffer
2. 预分配 slice（`make([]byte, 0, estimatedSize)`）
3. 考虑用 `json.NewEncoder` 直接写入 `http.ResponseWriter`，避免中间 buffer
4. 设置 `GOMEMLIMIT` 匹配容器内存限制

---

[← 上一篇 · GMP 调度器、Netpoll 与系统监控线程](Day18-GMP调度深度.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · map 与 slice 的性能陷阱 →](Day20-map与slice深度.md)
