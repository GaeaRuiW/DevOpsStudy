# Python 对象模型与内存管理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 01 课

> **学习目标**　对象引用变化怎样影响生命周期和垃圾回收？

> **延伸阅读**　[Python并发编程](Day04-并发编程.md) · Python性能优化 · CPython源码解读 · Python数据模型 · [操作系统内存管理](../../DevOps/操作系统/内存管理.md)

---

## 01 · 全景图

```mermaid
graph TB
    subgraph CPython Runtime
        CEVAL["字节码执行循环<br/>Python/ceval.c"]
        GIL["GIL 全局解释器锁<br/>Python/ceval_gil.c"]
        MEM["内存管理<br/>Objects/obmalloc.c"]
        GC["垃圾回收<br/>Modules/gcmodule.c"]
        OBJ["对象模型<br/>Include/object.h"]
    end

    CEVAL -->|"每条字节码前<br/>检查 gil_drop_request"| GIL
    CEVAL -->|"PyObject_New / Malloc"| MEM
    CEVAL -->|"Py_DECREF → refcnt==0"| GC
    CEVAL -->|"所有值皆 PyObject*"| OBJ

    subgraph MEM_DETAIL["内存三级架构"]
        ARENA["Arena 256KB"]
        POOL["Pool 4KB<br/>64 种 size class"]
        BLOCK["Block 8~512B"]
        ARENA --> POOL --> BLOCK
    end

    subgraph GC_DETAIL["双轨 GC"]
        RC["引用计数<br/>ob_refcnt"]
        GEN["分代回收<br/>gen0/1/2"]
        RC -->|"无法处理循环引用"| GEN
    end

    MEM --> MEM_DETAIL
    GC --> GC_DETAIL

    style GIL fill:#e74c3c,stroke:#c0392b,color:#fff
    style MEM fill:#2ecc71,stroke:#27ae60,color:#fff
    style GC fill:#3498db,stroke:#2980b9,color:#fff
    style OBJ fill:#f39c12,stroke:#e67e22,color:#fff
    style CEVAL fill:#9b59b6,stroke:#8e44ad,color:#fff
```

> 核心理解：CPython 是**单线程字节码解释器 + 引用计数 GC + pymalloc 小对象分配器**的组合体。GIL、内存管理、GC 三者紧密耦合——正是因为引用计数非线程安全，才需要 GIL；正是因为引用计数无法解决循环引用，才需要分代回收补充。

---

### GIL 深度剖析

#### GIL 本质

GIL（Global Interpreter Lock）是 CPython 解释器中的一把**全局互斥锁**，保护的核心对象是 `PyObject.ob_refcnt`——即所有 Python 对象的引用计数字段。

```c
// Include/object.h (简化)
typedef struct _object {
    Py_ssize_t ob_refcnt;   // ← GIL 保护的核心字段
    PyTypeObject *ob_type;
} PyObject;
```

GIL 确保**任意时刻只有一个线程**在执行 Python 字节码。字节码执行循环 `_PyEval_EvalFrameDefault()`（位于 `Python/ceval.c`）在每条字节码执行前都会检查是否需要释放 GIL。

#### GIL 获取/释放机制

Python 3.2 之前采用 **tick-based** 方案（每执行 100 条字节码检查一次），存在严重的线程饥饿问题。3.2+ 由 Antoine Pitrou 重写为 **time-based** 方案：

```mermaid
graph LR
    T1["线程 A 持有 GIL<br/>执行字节码"]
    REQ["gil_drop_request = 1"]
    DROP["线程 A 释放 GIL<br/>发送 cond signal"]
    T2["线程 B 获取 GIL<br/>开始执行"]

    T1 -->|"线程 B 等待 > 5ms<br/>设置"| REQ
    REQ -->|"线程 A 在下一条字节码前<br/>检查 drop_request"| DROP
    DROP -->|"cond_wait 唤醒"| T2

    style T1 fill:#e74c3c,stroke:#c0392b,color:#fff
    style T2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style REQ fill:#f39c12,stroke:#e67e22,color:#fff
```

关键源码位于 `Python/ceval_gil.c`：

```c
// 简化的 GIL 释放/获取流程
static void take_gil(PyThreadState *tstate) {
    // 1. 等待 GIL
    while (_Py_atomic_load(&_PyRuntime.ceval.gil.locked)) {
        // 等待 INTERVAL（默认 5ms）后设置 drop_request
        int timed_out = wait_for_gil(INTERVAL);
        if (timed_out) {
            SET_GIL_DROP_REQUEST();
        }
    }
    // 2. 获取 GIL
    lock_gil();
}

static void drop_gil(PyThreadState *tstate) {
    // 释放 GIL 并通知等待线程
    unlock_gil();
    signal_waiting_threads();
}
```

可通过 `sys.getswitchinterval()` 查看/设置切换间隔：

```python
import sys
print(sys.getswitchinterval())  # 默认 0.005 (5ms)
sys.setswitchinterval(0.001)    # 设置为 1ms（不建议生产使用）
```

#### 为什么需要 GIL

| 设计考量 | 说明 |
|---------|------|
| **引用计数线程安全** | `Py_INCREF` / `Py_DECREF` 是宏展开的简单 `++/--`，非原子操作 |
| **C 扩展兼容性** | 大量 C 扩展假设单线程执行，去掉 GIL 会破坏整个生态 |
| **单线程性能** | 细粒度锁方案（如 Jython）单线程性能下降 15-30% |
| **实现简单** | 一把大锁比数百把细粒度锁更易维护和推理 |

> **PEP 703 (Python 3.13+)**：`--disable-gil` 编译选项已实验性引入 free-threaded CPython，使用 biased reference counting + deferred reference counting + per-object locking 替代 GIL。

#### GIL 对多线程的影响

```python
import threading
import time

def cpu_bound(n):
    """CPU 密集型：纯计算"""
    count = 0
    for i in range(n):
        count += i * i
    return count

def io_bound(url_count):
    """IO 密集型：模拟网络请求"""
    import urllib.request
    for _ in range(url_count):
        time.sleep(0.01)  # 模拟 IO

# ─── CPU 密集型测试 ───
N = 10_000_000

# 单线程
start = time.perf_counter()
cpu_bound(N)
cpu_bound(N)
single_time = time.perf_counter() - start

# 多线程
start = time.perf_counter()
t1 = threading.Thread(target=cpu_bound, args=(N,))
t2 = threading.Thread(target=cpu_bound, args=(N,))
t1.start(); t2.start()
t1.join(); t2.join()
thread_time = time.perf_counter() - start

print(f"CPU-bound 单线程: {single_time:.3f}s")
print(f"CPU-bound 多线程: {thread_time:.3f}s")
# 典型输出：多线程 ≈ 单线程甚至更慢（GIL 竞争开销）

# ─── IO 密集型测试 ───
IO_COUNT = 50

start = time.perf_counter()
io_bound(IO_COUNT)
io_bound(IO_COUNT)
single_io = time.perf_counter() - start

start = time.perf_counter()
t1 = threading.Thread(target=io_bound, args=(IO_COUNT,))
t2 = threading.Thread(target=io_bound, args=(IO_COUNT,))
t1.start(); t2.start()
t1.join(); t2.join()
thread_io = time.perf_counter() - start

print(f"IO-bound 单线程: {single_io:.3f}s")
print(f"IO-bound 多线程: {thread_io:.3f}s")
# 典型输出：多线程 ≈ 单线程的 50%（IO 期间释放 GIL）
```

#### GIL 释放时机

| 场景 | 是否释放 GIL | 说明 |
|------|-------------|------|
| 纯 Python 计算 | ❌ 不释放 | 每 5ms 才切换，实质串行 |
| `time.sleep()` | ✅ 释放 | 进入系统调用前释放 |
| 文件 I/O (`read/write`) | ✅ 释放 | 系统调用期间释放 |
| 网络 I/O (`socket`) | ✅ 释放 | `recv/send` 前释放 |
| NumPy 矩阵运算 | ✅ 释放 | C 层用 `Py_BEGIN_ALLOW_THREADS` 宏 |
| `hashlib` 计算 | ✅ 释放 | 大数据量时主动释放 |
| 正则表达式匹配 | ✅ 释放 | `re` 模块 C 实现中释放 |
| `list.sort()` | ❌ 不释放 | 操作 Python 对象，需要 GIL |

#### 规避 GIL 的策略

```python
# 方案 1：multiprocessing — 多进程，每个进程有独立 GIL
from multiprocessing import Pool
with Pool(4) as p:
    results = p.map(cpu_bound, [N]*4)

# 方案 2：concurrent.futures — 高层 API
from concurrent.futures import ProcessPoolExecutor
with ProcessPoolExecutor(max_workers=4) as executor:
    futures = [executor.submit(cpu_bound, N) for _ in range(4)]

# 方案 3：C 扩展中手动释放 GIL
# Py_BEGIN_ALLOW_THREADS
# ... 纯 C 计算 ...
# Py_END_ALLOW_THREADS

# 方案 4：ctypes / cffi 调用外部 C 库（自动释放 GIL）
import ctypes
libc = ctypes.CDLL("libc.so.6")
```

---

### 内存管理架构

#### 三级内存架构

CPython 的内存管理分为三层，源码位于 `Objects/obmalloc.c`：

```mermaid
graph TB
    subgraph "Layer 3: Object-specific Allocators"
        INT["int 自由链表"]
        FLOAT["float 自由链表"]
        LIST["list/tuple 分配器"]
        DICT["dict 分配器"]
    end

    subgraph "Layer 2: Python Object Allocator (pymalloc)"
        PYMALLOC["pymalloc<br/>管理 ≤512 bytes 的小对象"]
        ARENA["Arena 256KB<br/>通过 mmap/VirtualAlloc 申请"]
        POOL["Pool 4KB<br/>按 size class 划分"]
        BLOCK["Block 8~512B<br/>64 种 size class<br/>步长 8 bytes"]
        PYMALLOC --> ARENA --> POOL --> BLOCK
    end

    subgraph "Layer 1: Raw Memory Allocator"
        MALLOC["C malloc/realloc/free<br/>管理 > 512 bytes 的大对象"]
        OS["操作系统 mmap/brk"]
        MALLOC --> OS
    end

    INT --> PYMALLOC
    FLOAT --> PYMALLOC
    LIST --> PYMALLOC
    DICT --> PYMALLOC
    PYMALLOC -->|"> 512 bytes 回退"| MALLOC

    style PYMALLOC fill:#2ecc71,stroke:#27ae60,color:#fff
    style ARENA fill:#27ae60,stroke:#1e8449,color:#fff
    style POOL fill:#1abc9c,stroke:#16a085,color:#fff
    style BLOCK fill:#16a085,stroke:#138d75,color:#fff
    style MALLOC fill:#e74c3c,stroke:#c0392b,color:#fff
```

#### pymalloc 细节：Arena → Pool → Block

```
Arena (256 KB)            — 通过 mmap 向 OS 申请
├── Pool 0 (4 KB)        — size class index = 0, block size = 8B
│   ├── Block (8 bytes)
│   ├── Block (8 bytes)
│   └── ... (共 512 个 block)
├── Pool 1 (4 KB)        — size class index = 3, block size = 32B
│   ├── Block (32 bytes)
│   └── ... (共 128 个 block)
├── Pool 2 (4 KB)        — size class index = 63, block size = 512B
│   ├── Block (512 bytes)
│   └── ... (共 8 个 block)
└── ... (共 64 个 Pool)
```

**Size class 计算规则**：
- `size_class_index = (requested_size - 1) / 8`
- `block_size = (size_class_index + 1) * 8`
- 请求 1-8 字节 → block 8B；请求 9-16 字节 → block 16B；... 请求 505-512 字节 → block 512B

**Pool 状态机**：

| 状态 | 含义 | 所在链表 |
|------|------|---------|
| `full` | 所有 block 已分配 | 不在任何链表中 |
| `used` | 部分 block 已分配 | `usedpools[size_class_index]` |
| `empty` | 所有 block 空闲 | Arena 的 `freepools` 链表 |

#### 内存检测工具

```python
import sys
import tracemalloc

# ─── sys.getsizeof：对象浅层大小 ───
print(sys.getsizeof(42))          # 28 bytes (int)
print(sys.getsizeof("hello"))     # 54 bytes (str, latin-1)
print(sys.getsizeof([1,2,3]))     # 88 bytes (list 本身, 不含元素)
print(sys.getsizeof({}))          # 64 bytes (空 dict)
print(sys.getsizeof({"a": 1}))    # 232 bytes (dict 含一个键值对)

# ─── id() 揭示内存地址 ───
a = [1, 2, 3]
b = a
print(id(a) == id(b))  # True — 同一对象
c = a[:]
print(id(a) == id(c))  # False — 浅拷贝, 不同对象

# ─── tracemalloc：追踪内存分配热点 ───
tracemalloc.start()

# 模拟业务代码
data = [dict(id=i, name=f"user_{i}") for i in range(10000)]

snapshot = tracemalloc.take_snapshot()
top_stats = snapshot.statistics("lineno")

print("\n[ 内存分配 Top 5 ]")
for stat in top_stats[:5]:
    print(stat)

current, peak = tracemalloc.get_traced_memory()
print(f"\n当前内存: {current / 1024:.1f} KB")
print(f"峰值内存: {peak / 1024:.1f} KB")
tracemalloc.stop()
```

#### 内存碎片与归还问题

**关键结论**：CPython 的 pymalloc **几乎不会将内存归还给操作系统**。

- Arena 只有在其中**所有 Pool 都为 empty** 时才会被释放（`munmap`）
- 只要 Arena 中有一个 block 在使用，整个 256KB 都无法释放
- 这就是为什么长时间运行的 Python 进程内存只增不减

```python
# 演示：内存不归还
import os, psutil

process = psutil.Process(os.getpid())

# 分配大量小对象
data = [bytearray(100) for _ in range(100_000)]
print(f"分配后 RSS: {process.memory_info().rss / 1024**2:.1f} MB")

# 删除所有引用
del data
import gc; gc.collect()
print(f"释放后 RSS: {process.memory_info().rss / 1024**2:.1f} MB")
# RSS 几乎不下降 — Arena 未能全部清空
```

---

### 垃圾回收机制

#### 主要机制：引用计数

每个 `PyObject` 头部都有 `ob_refcnt` 字段，CPython 通过 `Py_INCREF` / `Py_DECREF` 宏实时维护：

```c
// Include/object.h (简化)
#define Py_INCREF(op)  (++(op)->ob_refcnt)
#define Py_DECREF(op)                       \
    do {                                     \
        if (--(op)->ob_refcnt == 0)          \
            _Py_Dealloc(op);  /* 立即释放 */ \
    } while (0)
```

**引用计数变化时机**：

| 操作 | ob_refcnt 变化 | 示例 |
|------|---------------|------|
| 赋值 / 绑定名称 | +1 | `a = obj` |
| 函数参数传递 | +1 | `func(obj)` |
| 放入容器 | +1 | `lst.append(obj)` |
| `del` 删除名称 | -1 | `del a` |
| 名称重新赋值 | -1（旧对象） | `a = other` |
| 离开作用域 | -1 | 函数返回 |
| 从容器移除 | -1 | `lst.remove(obj)` |

```python
import sys

a = []           # list 对象创建, refcnt = 1
print(sys.getrefcount(a))  # 2 (传参时临时 +1)

b = a            # refcnt +1
print(sys.getrefcount(a))  # 3

c = [a, a]       # refcnt +2
print(sys.getrefcount(a))  # 5

del b            # refcnt -1
print(sys.getrefcount(a))  # 4

c.pop()          # refcnt -1
print(sys.getrefcount(a))  # 3
```

**引用计数的优缺点**：

| 优点 | 缺点 |
|------|------|
| 即时回收，无停顿 | 无法处理循环引用 |
| 实现简单直观 | 每次赋值都有 +1/-1 开销 |
| 内存占用可预测 | 多线程需要 GIL 保护 |
| 无需额外 GC 暂停 | `ob_refcnt` 占用 8 字节 / 对象 |

#### 循环引用问题

```python
import gc

# 创建循环引用
class Node:
    def __init__(self, name):
        self.name = name
        self.ref = None

a = Node("A")
b = Node("B")
a.ref = b   # A → B
b.ref = a   # B → A  — 循环引用！

# 删除外部引用
del a, b
# 此时 A 和 B 的 ob_refcnt 都是 1（互相引用）
# 引用计数永远不会降到 0 → 内存泄漏！

# 必须靠分代 GC 处理
collected = gc.collect()
print(f"回收了 {collected} 个对象")
```

#### 辅助机制：分代回收

CPython 的分代 GC 位于 `Modules/gcmodule.c`，采用**三代回收 + 标记-清除**算法：

```mermaid
graph LR
    subgraph "Generation 0 (年轻代)"
        G0["新创建的容器对象<br/>threshold = 700"]
    end
    subgraph "Generation 1 (中间代)"
        G1["存活过 1 次 gen0 回收<br/>threshold = 10"]
    end
    subgraph "Generation 2 (老年代)"
        G2["存活过 1 次 gen1 回收<br/>threshold = 10"]
    end

    G0 -->|"存活对象晋升"| G1
    G1 -->|"存活对象晋升"| G2
    G0 -->|"回收循环引用"| FREED["释放"]
    G1 -->|"回收循环引用"| FREED
    G2 -->|"回收循环引用"| FREED

    style G0 fill:#e74c3c,stroke:#c0392b,color:#fff
    style G1 fill:#f39c12,stroke:#e67e22,color:#fff
    style G2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style FREED fill:#95a5a6,stroke:#7f8c8d,color:#fff
```

**触发条件**：

- 每次分配容器对象时 `gc_count[0] += 1`
- 当 `gc_count[0] > threshold[0]`（700）时触发 gen0 回收
- 每 `threshold[1]`（10）次 gen0 回收触发一次 gen1 回收
- 每 `threshold[1]`（10）次 gen1 回收触发一次 gen2 回收

**标记-清除算法**（简化）：

1. 将当前代所有容器对象放入候选列表
2. 遍历每个对象，将其引用的对象的 `gc_ref`（临时计数）减 1
3. `gc_ref > 0` 的对象标记为**可达**（reachable），它们引用的对象递归标记为可达
4. 剩余对象（`gc_ref == 0` 且不可达）即为循环垃圾，执行清除

```python
import gc

# 查看/设置阈值
print(gc.get_threshold())   # (700, 10, 10)

# 查看各代待回收对象计数
print(gc.get_count())       # (123, 4, 1) — 示例值

# 手动触发全量回收
collected = gc.collect()    # 回收所有代
print(f"回收了 {collected} 个不可达对象")

# 查看被 GC 发现的不可达对象（调试用）
gc.set_debug(gc.DEBUG_LEAK)
gc.collect()
print(gc.garbage)           # 列出无法被回收的对象

# 关闭自动 GC（Instagram 曾这样做以减少 fork COW）
gc.disable()
# 仅在需要时手动 gc.collect()
```

#### `__del__` 析构器陷阱

```python
import gc

class Leaker:
    def __init__(self, name):
        self.name = name
        self.partner = None

    def __del__(self):
        # Python 3.4 之前：有 __del__ 的循环引用对象会进入 gc.garbage，无法回收
        # Python 3.4+ (PEP 442)：终结器安全化，大多数情况可正常回收
        print(f"{self.name} 被销毁")

a = Leaker("A")
b = Leaker("B")
a.partner = b
b.partner = a
del a, b

# Python 3.4+: 可以正常回收并调用 __del__
gc.collect()
```

#### `weakref`：打破循环引用

```python
import weakref

class Cache:
    def __init__(self, name):
        self.name = name

obj = Cache("重要数据")

# 强引用：阻止 GC
strong = obj

# 弱引用：不增加 ob_refcnt
weak = weakref.ref(obj)
print(weak())           # <Cache object ...>
print(weak() is obj)    # True

# 配合回调
def on_finalize(ref):
    print(f"对象已被回收: {ref}")

weak_cb = weakref.ref(obj, on_finalize)

del obj, strong
# 输出：对象已被回收: <weakref at 0x...; dead>
print(weak())           # None

# ─── WeakValueDictionary 实战：缓存模式 ───
class ExpensiveObject:
    def __init__(self, key):
        self.key = key
        self.data = bytearray(1024 * 1024)  # 1MB

cache = weakref.WeakValueDictionary()

def get_or_create(key):
    obj = cache.get(key)
    if obj is None:
        obj = ExpensiveObject(key)
        cache[key] = obj
    return obj
```

#### 引用计数 vs 分代 GC 对比

| 对比维度 | 引用计数 | 分代 GC |
|---------|---------|---------|
| **触发时机** | 实时（每次 `Py_DECREF`） | 阈值触发（分配计数 > 700） |
| **回收延迟** | 立即回收（refcnt → 0） | 批量回收，有短暂停顿 |
| **处理循环引用** | ❌ 无法处理 | ✅ 标记-清除算法 |
| **适用对象类型** | 所有 `PyObject` | 仅容器对象（list/dict/set/自定义类） |
| **性能开销** | 每次赋值 +1/-1 | 回收时遍历所有容器对象 |
| **源码位置** | `Include/object.h` | `Modules/gcmodule.c` |
| **可控性** | 自动，不可关闭 | `gc.disable()` 可关闭 |

---

### 对象模型

#### PyObject 与 PyVarObject

所有 Python 对象在 C 层面都是 `PyObject` 的扩展，定义在 `Include/object.h`：

```c
// 固定大小对象
typedef struct _object {
    Py_ssize_t ob_refcnt;      // 引用计数 (8 bytes)
    PyTypeObject *ob_type;     // 类型指针 (8 bytes)
} PyObject;                    // 共 16 bytes 头部

// 变长对象（list, str, tuple 等）
typedef struct {
    PyObject ob_base;
    Py_ssize_t ob_size;        // 元素个数 (8 bytes)
} PyVarObject;                 // 共 24 bytes 头部
```

```python
import sys

# 验证对象头部大小
print(sys.getsizeof(0))         # 28 = 16(PyObject) + 4(digit=0) + 填充
print(sys.getsizeof(1))         # 28 = 16 + 4(1个digit) + 填充
print(sys.getsizeof(2**30))     # 32 = 16 + 8(2个digit) + 填充
print(sys.getsizeof(""))        # 49 = PyUnicode 头部
print(sys.getsizeof(()))        # 40 = PyVarObject(24) + 0 个指针 + 填充
print(sys.getsizeof((1,)))      # 48 = 24 + 8(1个指针) + 填充
print(sys.getsizeof((1,2)))     # 56 = 24 + 16(2个指针) + 填充
```

#### 万物皆对象

```python
# Python 中一切皆对象
print(type(42))               # <class 'int'>
print(type(int))              # <class 'type'>
print(type(type))             # <class 'type'> — type 是自己的实例!
print(type(object))           # <class 'type'>

# type 与 object 的关系
print(isinstance(type, object))   # True — type 是 object 的子类
print(isinstance(object, type))   # True — object 是 type 的实例
print(issubclass(type, object))   # True
print(type.__bases__)             # (<class 'object'>,)
print(object.__bases__)           # ()  — object 没有基类
```

#### type 与 object 的元循环

```mermaid
graph TB
    OBJECT["object<br/>(所有类的基类)"]
    TYPE["type<br/>(所有类的元类)"]
    INT["int"]
    STR["str"]
    MYCLASS["MyClass"]

    TYPE -->|"type(object) is type<br/>object 是 type 的实例"| OBJECT
    OBJECT -->|"issubclass(type, object)<br/>type 继承自 object"| TYPE
    TYPE -->|"type(type) is type<br/>type 是自己的实例"| TYPE

    INT -->|"isinstance"| TYPE
    INT -->|"issubclass"| OBJECT
    STR -->|"isinstance"| TYPE
    STR -->|"issubclass"| OBJECT
    MYCLASS -->|"isinstance"| TYPE
    MYCLASS -->|"issubclass"| OBJECT

    style OBJECT fill:#3498db,stroke:#2980b9,color:#fff
    style TYPE fill:#e74c3c,stroke:#c0392b,color:#fff
    style INT fill:#f39c12,stroke:#e67e22,color:#fff
    style STR fill:#f39c12,stroke:#e67e22,color:#fff
    style MYCLASS fill:#f39c12,stroke:#e67e22,color:#fff
```

> 这是 CPython 中的一个**自举（bootstrap）设计**：`type` 和 `object` 在 C 层面同时初始化，打破了"先有鸡还是先有蛋"的问题。

#### 属性查找顺序（MRO）

```python
class A:
    x = "A"

class B(A):
    pass

class C(A):
    x = "C"

class D(B, C):
    pass

# C3 线性化算法
print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)

print(D.x)  # "C" — 按 MRO 顺序: D → B → C(找到!)
```

---

### 可变 vs 不可变 与 深浅拷贝

#### 可变性分类

| 类型 | 可变性 | 底层结构 | 哈希 |
|------|--------|---------|------|
| `int` | 不可变 | `PyLongObject`（任意精度） | ✅ |
| `float` | 不可变 | C `double`（8 bytes） | ✅ |
| `str` | 不可变 | `PyUnicodeObject`（多种编码） | ✅ |
| `tuple` | 不可变 | `PyTupleObject`（指针数组） | ✅（元素均可哈希时） |
| `frozenset` | 不可变 | 哈希表 | ✅ |
| `bytes` | 不可变 | 字节数组 | ✅ |
| `list` | 可变 | 动态指针数组（over-allocate） | ❌ |
| `dict` | 可变 | 紧凑哈希表（3.6+有序） | ❌ |
| `set` | 可变 | 哈希表 | ❌ |
| `bytearray` | 可变 | 可变字节数组 | ❌ |

#### `is` vs `==` 与缓存机制

```python
# ─── 小整数缓存：-5 ~ 256 ───
a = 256
b = 256
print(a is b)  # True — 同一对象（缓存）

a = 257
b = 257
print(a is b)  # False — 不同对象（在 REPL 中）
# 注意：在同一编译单元中（.py 文件），编译器可能合并常量

# ─── 字符串驻留 (interning) ───
s1 = "hello"
s2 = "hello"
print(s1 is s2)  # True — 标识符形式的短字符串自动驻留

s3 = "hello world!"
s4 = "hello world!"
print(s3 is s4)  # False（在 REPL 中）— 含非标识符字符

# 手动驻留
import sys
s5 = sys.intern("hello world!")
s6 = sys.intern("hello world!")
print(s5 is s6)  # True
```

#### 深拷贝 vs 浅拷贝

```python
import copy

# ─── 浅拷贝：新容器，共享元素 ───
original = [[1, 2], [3, 4], {"key": "value"}]

shallow = copy.copy(original)
print(original is shallow)           # False — 不同 list 对象
print(original[0] is shallow[0])     # True — 内层 list 共享!

shallow[0].append(999)
print(original[0])  # [1, 2, 999] — 原始对象也被修改!

# ─── 深拷贝：递归复制所有层级 ───
original2 = [[1, 2], [3, 4]]
deep = copy.deepcopy(original2)

deep[0].append(999)
print(original2[0])  # [1, 2] — 原始对象不受影响

# ─── 浅拷贝的多种方式 ───
lst = [1, [2, 3]]
a = lst[:]           # 切片
b = list(lst)        # 构造函数
c = lst.copy()       # .copy() 方法
d = copy.copy(lst)   # copy.copy()
# 以上四种全部是浅拷贝
```

#### 可变默认参数陷阱

```python
# ❌ 经典 Bug：可变默认参数
def append_to(element, target=[]):
    target.append(element)
    return target

print(append_to(1))   # [1]
print(append_to(2))   # [1, 2] ← 不是 [2]！
print(append_to(3))   # [1, 2, 3] ← 不是 [3]！
# 默认参数在函数定义时创建一次，后续调用共享同一对象

# ✅ 正确做法：使用 None 哨兵
def append_to_fixed(element, target=None):
    if target is None:
        target = []
    target.append(element)
    return target
```

---

### `__slots__` 与内存优化

#### 默认 `__dict__` 的开销

每个 Python 实例默认拥有 `__dict__`（一个哈希表），用于存储实例属性：

```python
import sys

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(1.0, 2.0)
print(p.__dict__)                    # {'x': 1.0, 'y': 2.0}
print(sys.getsizeof(p))             # 48 bytes (对象本身)
print(sys.getsizeof(p.__dict__))    # 104 bytes (dict 开销)
# 总计：~152 bytes / 实例
```

#### `__slots__` 优化

```python
import sys

class PointSlot:
    __slots__ = ('x', 'y')

    def __init__(self, x, y):
        self.x = x
        self.y = y

ps = PointSlot(1.0, 2.0)
print(hasattr(ps, '__dict__'))       # False — 没有 __dict__
print(sys.getsizeof(ps))            # 48 bytes (减去了 dict 的 104 bytes)

# ─── 大量对象的内存对比 ───
import tracemalloc

tracemalloc.start()

class Regular:
    def __init__(self, a, b, c):
        self.a = a; self.b = b; self.c = c

class Slotted:
    __slots__ = ('a', 'b', 'c')
    def __init__(self, a, b, c):
        self.a = a; self.b = b; self.c = c

# 创建 100,000 个对象
regulars = [Regular(i, i+1, i+2) for i in range(100_000)]
snapshot1 = tracemalloc.take_snapshot()

del regulars
import gc; gc.collect()

slotteds = [Slotted(i, i+1, i+2) for i in range(100_000)]
snapshot2 = tracemalloc.take_snapshot()

# Regular: ~20 MB vs Slotted: ~8 MB（约 60% 节省）
```

#### `__slots__` 注意事项

| 特性 | 有 `__slots__` | 无 `__slots__` |
|------|---------------|----------------|
| 动态添加属性 | ❌ `AttributeError` | ✅ 任意添加 |
| 内存占用 | 低（固定描述符数组） | 高（哈希表） |
| `__dict__` | 无（除非显式加入 slots） | 有 |
| `__weakref__` | 需显式加入 slots | 自动支持 |
| 继承 | 子类需定义自己的 slots | 正常继承 |
| `pickle` | 需要额外处理 | 默认支持 |

```python
class Base:
    __slots__ = ('x',)

class Child(Base):
    __slots__ = ('y',)  # 只定义子类新增的属性
    # 如果不定义 __slots__，子类会恢复 __dict__

c = Child()
c.x = 1    # ✅ 来自 Base.__slots__
c.y = 2    # ✅ 来自 Child.__slots__
# c.z = 3  # ❌ AttributeError

# 同时支持 slots 和 dict
class Flexible:
    __slots__ = ('x', 'y', '__dict__')

f = Flexible()
f.x = 1      # 存在 slot 描述符中
f.z = 3      # 存在 __dict__ 中
```

---

### CPython vs 其他实现

| 对比维度 | CPython | PyPy | Jython | GraalPython | Cython |
|---------|---------|------|--------|------------|--------|
| **语言实现** | C | RPython (Python 子集) | Java | Java (GraalVM) | Python → C 编译器 |
| **GIL** | ✅ 有 | ✅ 有（实验性去除中） | ❌ 无（JVM 线程安全） | ✅ 有 | N/A（C 扩展） |
| **GC 机制** | 引用计数 + 分代 | 标记-清除 + 增量式 | JVM GC（G1/ZGC 等） | GraalVM GC | 同 CPython |
| **JIT 编译** | ❌ 无（3.13 实验中） | ✅ 有（RPython JIT） | ✅ JVM JIT | ✅ Graal JIT | ✅ 编译到 C |
| **性能特点** | 基准线 | CPU 密集 3-10x 快 | 启动慢，长期快 | 多语言互操作 | 接近 C 速度 |
| **C 扩展兼容** | ✅ 原生 | 部分（cpyext 兼容层） | ❌ 不支持 | 部分支持 | ✅ 原生 |
| **Python 版本** | 3.13+ | 3.10 | 2.7（停滞） | 3.10 | 3.x |
| **适用场景** | 通用、生态最全 | CPU 密集型应用 | JVM 生态集成 | 多语言微服务 | 性能关键热路径 |

```python
# 检测当前解释器实现
import platform
print(platform.python_implementation())  # CPython / PyPy / Jython / ...
```

---

### 知识地图

```
Python 语言内核
├── GIL Python GIL 详解
│   ├── 本质：CPython 全局互斥锁 (ceval_gil.c)
│   ├── 保护目标：ob_refcnt 线程安全
│   ├── 切换机制：5ms time-based (3.2+)
│   ├── 释放时机：IO / C 扩展 / sleep
│   ├── 规避策略 → Python并发编程
│   │   ├── multiprocessing
│   │   ├── ProcessPoolExecutor
│   │   ├── C 扩展 + Py_BEGIN_ALLOW_THREADS
│   │   └── PEP 703 free-threaded (3.13+)
│   └── 常见误解：GIL ≠ threading.Lock
│
├── 内存管理 CPython 内存管理
│   ├── Layer 1: OS malloc / mmap
│   ├── Layer 2: pymalloc (obmalloc.c)
│   │   ├── Arena (256KB)
│   │   ├── Pool (4KB, 64 size classes)
│   │   └── Block (8~512B)
│   ├── Layer 3: 类型特定分配器
│   │   ├── int / float 自由链表
│   │   └── tuple 自由链表
│   ├── 内存碎片与归还问题
│   └── 诊断工具 → Python性能优化
│       ├── sys.getsizeof()
│       ├── tracemalloc
│       └── memory_profiler
│
├── 垃圾回收 Python GC 机制
│   ├── 引用计数 (ob_refcnt)
│   │   ├── Py_INCREF / Py_DECREF
│   │   └── 即时释放，零停顿
│   ├── 分代回收 (gcmodule.c)
│   │   ├── 三代：gen0(700) / gen1(10) / gen2(10)
│   │   ├── 标记-清除算法
│   │   └── gc.collect() / gc.disable()
│   ├── 循环引用 → weakref 打破
│   ├── __del__ 陷阱 (PEP 442)
│   └── 实战：Instagram gc.disable() 优化
│
├── 对象模型 Python数据模型
│   ├── PyObject: ob_refcnt + ob_type
│   ├── PyVarObject: + ob_size
│   ├── 万物皆对象
│   ├── type/object 元循环
│   ├── MRO (C3 线性化) → Python OOP
│   └── 描述符协议 → Python描述符
│
├── 可变 vs 不可变 Python类型系统
│   ├── 不可变：int/str/tuple/frozenset/bytes
│   ├── 可变：list/dict/set/bytearray
│   ├── is vs == (identity vs equality)
│   ├── 小整数缓存 (-5~256)
│   ├── 字符串驻留 (intern)
│   └── 深浅拷贝 → copy.copy / copy.deepcopy
│
├── __slots__ 优化 Python性能优化
│   ├── 替代 __dict__ → 内存节省 40-60%
│   ├── 限制：无动态属性
│   └── 继承注意事项
│
└── CPython vs 其他实现 Python解释器对比
    ├── PyPy: JIT, RPython
    ├── Jython: JVM, 无 GIL
    ├── GraalPython: 多语言互操作
    └── Cython: Python → C 编译
```

---

## 02 · Python 实用高频要点

### 列表推导式 / 生成器表达式 / 字典推导式

#### 基础语法与性能对比

```python
# ─── 列表推导式 vs for 循环 ───
# for 循环版本
result = []
for i in range(10):
    if i % 2 == 0:
        result.append(i * 2)

# 列表推导式版本（更快、更简洁）
result = [i * 2 for i in range(10) if i % 2 == 0]
# 输出：[0, 4, 8, 12, 16]

# ─── 嵌套推导式：展平二维列表 ───
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [x for row in matrix for x in row]
# 输出：[1, 2, 3, 4, 5, 6, 7, 8, 9]

# ─── 条件推导式：过滤与转换 ───
numbers = range(20)
evens = [n for n in numbers if n % 2 == 0]
# 输出：[0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

# ─── 字典推导式 ───
words = ['apple', 'banana', 'cherry']
word_lengths = {word: len(word) for word in words}
# 输出：{'apple': 5, 'banana': 6, 'cherry': 6}

# ─── 集合推导式 ───
numbers = [1, 2, 2, 3, 3, 3, 4]
unique_squares = {n**2 for n in numbers}
# 输出：{1, 4, 9, 16}
```

#### 生成器表达式 vs 列表推导式

```python
import sys

# ─── 内存对比 ───
# 列表推导式：一次性分配所有元素
list_comp = [i**2 for i in range(1_000_000)]
print(f"列表推导式内存: {sys.getsizeof(list_comp) / 1024 / 1024:.1f} MB")

# 生成器表达式：延迟计算，只存储迭代器
gen_expr = (i**2 for i in range(1_000_000))
print(f"生成器表达式内存: {sys.getsizeof(gen_expr) / 1024:.1f} KB")
# 典型输出：列表 ≈ 8.4 MB vs 生成器 ≈ 0.1 KB

# ─── 使用场景 ───
# 生成器：处理大数据集、流式处理、避免内存溢出
def process_large_file(filename):
    with open(filename) as f:
        return (line.strip() for line in f)

# 列表推导式：需要多次迭代、需要 len()、需要索引访问
data = [x for x in range(100)]
print(len(data))    # ✅ 可行
print(data[50])     # ✅ 可行

gen = (x for x in range(100))
# print(len(gen))   # ❌ TypeError: object of type 'generator' has no len()
# print(gen[50])    # ❌ TypeError: 'generator' object is not subscriptable
```

### 常用内置函数（手写 + 原理）

#### map / filter / reduce

```python
from functools import reduce

# ─── map：转换每个元素 ───
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
# 输出：[1, 4, 9, 16, 25]

# 手写 map
def my_map(func, iterable):
    for item in iterable:
        yield func(item)

# ─── filter：过滤元素 ───
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = list(filter(lambda x: x % 2 == 0, numbers))
# 输出：[2, 4, 6, 8, 10]

# 手写 filter
def my_filter(func, iterable):
    for item in iterable:
        if func(item):
            yield item

# ─── reduce：累积计算 ───
numbers = [1, 2, 3, 4, 5]
product = reduce(lambda x, y: x * y, numbers)
# 输出：120 (1*2*3*4*5)

# 手写 reduce
def my_reduce(func, iterable, initializer=None):
    iterator = iter(iterable)
    if initializer is None:
        value = next(iterator)
    else:
        value = initializer
    for item in iterator:
        value = func(value, item)
    return value
```

#### zip / enumerate / sorted

```python
# ─── zip：并行迭代（在最短序列处停止） ───
names = ['Alice', 'Bob', 'Charlie']
ages = [25, 30, 35]
for name, age in zip(names, ages):
    print(f"{name}: {age}")

# ─── enumerate：带索引迭代 ───
fruits = ['apple', 'banana', 'cherry']
for idx, fruit in enumerate(fruits, start=1):
    print(f"{idx}. {fruit}")

# ─── sorted：排序（key 参数是关键） ───
students = [
    {'name': 'Alice', 'score': 85},
    {'name': 'Bob', 'score': 92},
    {'name': 'Charlie', 'score': 78}
]
# 按分数降序
by_score = sorted(students, key=lambda s: s['score'], reverse=True)
# 多级排序
by_score_then_name = sorted(students, key=lambda s: (s['score'], s['name']))
```

#### any / all / isinstance vs type

```python
# ─── any / all ───
numbers = [0, 1, 2, 3]
print(any(numbers))      # True（至少有一个真值）
print(all(numbers))      # False（0 是假值）

# ─── isinstance vs type ───
class Animal: pass
class Dog(Animal): pass

d = Dog()
print(type(d) == Dog)         # True
print(type(d) == Animal)      # False ← 不考虑继承
print(isinstance(d, Animal))  # True  ← 考虑继承！
# 建议：优先用 isinstance，type 仅在需要精确类型时使用
```

### Python 3.10+ 新特性速览

#### Python 3.10：结构化模式匹配（match/case）

```python
def describe_point(point):
    match point:
        case (0, 0):
            return "原点"
        case (0, y):
            return f"Y 轴上，y={y}"
        case (x, 0):
            return f"X 轴上，x={x}"
        case (x, y):
            return f"点 ({x}, {y})"
        case _:
            return "不是点"
```

#### Python 3.11：异常组与 TaskGroup

```python
# ─── TaskGroup（asyncio 改进）───
import asyncio

async def main():
    async with asyncio.TaskGroup() as tg:
        task1 = tg.create_task(async_func1())
        task2 = tg.create_task(async_func2())
    # 自动等待所有任务完成，异常自动聚合为 ExceptionGroup
```

#### Python 3.12：类型参数语法（PEP 695）

```python
# 旧方式
from typing import Generic, TypeVar
T = TypeVar('T')
class Stack(Generic[T]):
    pass

# 新方式（3.12+）
class Stack[T]:
    def push(self, item: T) -> None: ...
    def pop(self) -> T: ...
```

#### Python 3.13：Free-threaded Python（实验性去 GIL）

```python
# 编译时使用 --disable-gil 选项，使 Python 真正多线程并行
# 使用 biased reference counting 替代 GIL
# 还引入了实验性 JIT 编译器
# 注意：目前还不稳定，生产环境慎用
```

**版本小结：** Python 3.10 引入 match/case 模式匹配，3.11 改进异常处理（ExceptionGroup）和 asyncio（TaskGroup），3.12 简化泛型语法，3.13 实验性支持去 GIL（`--disable-gil`）+ JIT 编译器。

---

### Python 常见陷阱

#### 可变默认参数陷阱

```python
# ❌ 经典 Bug
def append_to(element, target=[]):
    target.append(element)
    return target

print(append_to(1))   # [1]
print(append_to(2))   # [1, 2] ← 不是 [2]！

# 原因：默认参数在函数定义时创建一次，所有调用共享同一对象

# ✅ 正确做法
def append_to_fixed(element, target=None):
    if target is None:
        target = []
    target.append(element)
    return target
```

#### 闭包中的晚绑定陷阱

```python
# ❌ 常见错误
funcs = [lambda: i for i in range(5)]
print([f() for f in funcs])  # [4, 4, 4, 4, 4] ← 都是 4！

# 原因：lambda 中的 i 是对外层变量的引用，循环结束时 i = 4

# ✅ 方案 1：使用默认参数（值捕获）
funcs = [lambda i=i: i for i in range(5)]
print([f() for f in funcs])  # [0, 1, 2, 3, 4] ✅

# ✅ 方案 2：使用工厂函数
def make_func(i):
    return lambda: i
funcs = [make_func(i) for i in range(5)]
```

#### `is` vs `==` 与缓存机制

```python
# 小整数缓存：-5 ~ 256
a = 256; b = 256
print(a is b)  # True — CPython 缓存了 -5 到 256 的整数对象

a = 257; b = 257
print(a is b)  # False（REPL 中）— 超出缓存范围
# 注意：在 .py 文件中，编译器可能合并常量，结果不同

# 正确用法：== 比较值，is 仅用于 None/True/False
x = None
if x is None:   # ✅
    pass
```

#### 容器元素的 += 陷阱

```python
# tuple 内的 list 修改
t = ([1, 2], [3, 4])
try:
    t[0] += [5]  # TypeError! 但列表已被修改
except TypeError:
    pass
print(t)  # ([1, 2, 5], [3, 4]) ← 列表被修改了！

# 原因：t[0] += [5] = t[0].__iadd__([5]) 先执行（成功），t[0] = temp 再执行（失败）
# ✅ 避免：显式使用 t[0].extend([5])
```

---

[← 学习路线](../../README.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · Python 装饰器、描述符与元类 →](Day02-高级OOP与元编程.md)
