# Python 迭代器、生成器与协程

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 03 课

> **学习目标**　生成器暂停后，下一次迭代如何从原位置继续？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · 可迭代协议](#s02)
- [03 · 生成器函数](#s03)
- [04 · `yield from` 委托生成器](#s04)
- [05 · async / await 协程](#s05)
- [06 · 异步迭代与异步生成器](#s06)
- [07 · 上下文管理器](#s07)
- [08 · 实战对比表](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Python 对象模型与内存管理](Day01-Python语言内核.md)、[Python 线程、进程与 asyncio](Day04-并发编程.md)、[IO模型](../../DevOps/操作系统/IO模型.md)、[进程线程协程](../../DevOps/操作系统/进程线程协程.md)、[Python 装饰器、描述符与元类](Day02-高级OOP与元编程.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    PROTO["可迭代协议<br/>Iterable Protocol"]
    ITER["迭代器 Iterator<br/>__iter__ + __next__"]
    GEN["生成器 Generator<br/>yield 关键字"]
    YIELDFROM["yield from<br/>委托生成器"]
    CORO["原生协程 Coroutine<br/>async def + await"]
    ASYNCGEN["异步生成器<br/>async def + yield"]
    CTX["上下文管理器<br/>__enter__ + __exit__"]
    ACTX["异步上下文管理器<br/>__aenter__ + __aexit__"]
    EVLOOP["事件循环<br/>asyncio event loop"]

    PROTO --> ITER
    PROTO --> GEN
    GEN --> YIELDFROM
    GEN -->|"演进"| CORO
    CORO --> ASYNCGEN
    CORO --> ACTX
    CORO --> EVLOOP
    GEN --> CTX
    CTX --> ACTX

    style PROTO fill:#f9e79f,stroke:#f39c12,stroke-width:2px
    style ITER fill:#aed6f1,stroke:#2980b9,stroke-width:2px
    style GEN fill:#a9dfbf,stroke:#27ae60,stroke-width:2px
    style YIELDFROM fill:#a9dfbf,stroke:#27ae60,stroke-width:2px
    style CORO fill:#d2b4de,stroke:#8e44ad,stroke-width:2px
    style ASYNCGEN fill:#d2b4de,stroke:#8e44ad,stroke-width:2px
    style CTX fill:#f5cba7,stroke:#e67e22,stroke-width:2px
    style ACTX fill:#f5cba7,stroke:#e67e22,stroke-width:2px
    style EVLOOP fill:#fadbd8,stroke:#e74c3c,stroke-width:2px
```

---

<a id="s02"></a>

## 02 · 可迭代协议

### Iterable vs Iterator

| 概念 | 魔术方法 | 说明 |
|------|---------|------|
| **Iterable**（可迭代对象） | `__iter__()` 返回一个 Iterator | list、dict、str、文件对象都是 Iterable |
| **Iterator**（迭代器） | `__iter__()` + `__next__()` | 有状态，记住"走到哪了"，耗尽抛 `StopIteration` |

关键关系：**Iterator 一定是 Iterable，但 Iterable 不一定是 Iterator**。

```python
lst = [1, 2, 3]                    # Iterable，不是 Iterator
it = iter(lst)                     # Iterator，也是 Iterable
print(next(it))                    # 1
print(it.__iter__() is it)         # True —— Iterator 的 __iter__ 返回自身
```

### `for` 循环的底层机制

`for x in obj` 等价于：

```python
_iter = iter(obj)          # 调用 obj.__iter__()
while True:
    try:
        x = next(_iter)    # 调用 _iter.__next__()
    except StopIteration:
        break
```

### 手写自定义迭代器

```python
class MyRange:
    def __init__(self, start, stop, step=1):
        self.start, self.stop, self.step = start, stop, step

    def __iter__(self):
        return _MyRangeIter(self.start, self.stop, self.step)

class _MyRangeIter:
    def __init__(self, current, stop, step):
        self.current, self.stop, self.step = current, stop, step

    def __iter__(self):
        return self          # Iterator 的 __iter__ 必须返回自身

    def __next__(self):
        if self.current >= self.stop:
            raise StopIteration
        val = self.current
        self.current += self.step
        return val

for i in MyRange(0, 5):
    print(i, end=' ')       # 0 1 2 3 4
```

> **设计要点**：`MyRange.__iter__()` 每次返回**新的迭代器对象**，因此 `MyRange` 实例可以被多次遍历。而迭代器对象耗尽后不可重置。

### 类型判断

```python
from collections.abc import Iterable, Iterator

isinstance([1, 2], Iterable)           # True
isinstance([1, 2], Iterator)           # False
isinstance(iter([1, 2]), Iterator)     # True
isinstance((x for x in []), Iterator)  # True —— 生成器也是 Iterator
```

---

<a id="s03"></a>

## 03 · 生成器函数

### `yield` 关键字：函数变生成器工厂

函数体中包含 `yield`，调用就**不执行函数体**，而是返回 generator 对象。

```python
def countdown(n):
    print("开始倒数")           # 调用 countdown(3) 时不执行！
    while n > 0:
        yield n                # 暂停，产出 n
        n -= 1

gen = countdown(3)             # 不打印，只创建 generator
print(next(gen))               # 打印"开始倒数"，产出 3
print(next(gen))               # 2
print(next(gen))               # 1
# next(gen)                    # StopIteration
```

### 生成器的状态机

```mermaid
stateDiagram-v2
    [*] --> GEN_CREATED : 调用生成器函数
    GEN_CREATED --> GEN_RUNNING : 第一次 next()/send(None)
    GEN_RUNNING --> GEN_SUSPENDED : 遇到 yield
    GEN_SUSPENDED --> GEN_RUNNING : 再次 next()/send(value)
    GEN_RUNNING --> GEN_CLOSED : return / 异常
    GEN_SUSPENDED --> GEN_CLOSED : close()
```

```python
import inspect
def simple(): yield 1; yield 2

g = simple()
inspect.getgeneratorstate(g)   # GEN_CREATED
next(g)
inspect.getgeneratorstate(g)   # GEN_SUSPENDED
next(g);
try: next(g)
except StopIteration: pass
inspect.getgeneratorstate(g)   # GEN_CLOSED
```

### 惰性求值

| 方式 | 内存 | 适用场景 |
|------|------|---------|
| `[x**2 for x in range(10**8)]` | O(n) ~800MB | 需要随机访问 |
| `(x**2 for x in range(10**8))` | O(1) | 流式处理、管道 |

```python
# 大文件逐行处理 —— 内存 O(1)
def read_large_file(path):
    with open(path) as f:
        for line in f:
            yield line.strip()

# 管道式组合
lines = read_large_file('access.log')
errors = (l for l in lines if 'ERROR' in l)
total = sum(x**2 for x in range(1000))  # 生成器表达式可省外层括号
```

### `send()` 方法：双向通信

```python
def accumulator():
    total = 0
    while True:
        value = yield total   # 产出 total，接收 send 的值
        if value is None: break
        total += value

acc = accumulator()
next(acc)              # 必须先 next() 启动（推进到第一个 yield）
acc.send(10)           # 10
acc.send(20)           # 30
acc.send(30)           # 60
```

### `throw()` 和 `close()`

```python
def guarded():
    try:
        while True:
            value = yield
            print(f"收到: {value}")
    except GeneratorExit:
        print("被 close()")
    except ValueError as e:
        print(f"被 throw(): {e}")

g = guarded(); next(g)
g.send("hello")                    # 收到: hello
g.throw(ValueError, "坏数据")      # 被 throw(): 坏数据

g2 = guarded(); next(g2)
g2.close()                         # 被 close()
```

### 实战：滑动窗口 & 斐波那契

```python
from collections import deque
from itertools import islice

def sliding_window(iterable, size):
    window = deque(maxlen=size)
    for item in iterable:
        window.append(item)
        if len(window) == size:
            yield tuple(window)

def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

list(islice(fibonacci(), 10))  # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

---

<a id="s04"></a>

## 04 · `yield from` 委托生成器

### 基本语法

```python
def flatten(nested):
    for sub in nested:
        yield from sub       # 等价于 for x in sub: yield x —— 但更强大

list(flatten([[1, 2], [3, 4]]))  # [1, 2, 3, 4]
```

### 真正威力：自动转发

| 转发内容 | 说明 |
|---------|------|
| `next()` | 自动传给子生成器 |
| `send(value)` | 自动传给子生成器 |
| `throw(exc)` / `close()` | 自动传给子生成器 |
| 子生成器 `return` 值 | 通过 `StopIteration.value` → 成为 `yield from` 表达式的值 |

```python
def sub_gen():
    total, count = 0, 0
    while True:
        value = yield
        if value is None: break
        total += value; count += 1
    return {"avg": total / count, "count": count}

def delegator():
    result = yield from sub_gen()   # send/throw/close 全部自动转发
    print(f"子生成器返回: {result}")

d = delegator(); next(d)
d.send(10); d.send(20); d.send(30)
try: d.send(None)                   # 触发 break → return → StopIteration
except StopIteration: pass
# 输出: 子生成器返回: {'avg': 20.0, 'count': 3}
```

### 递归扁平化 & 数据管道

```python
def deep_flatten(nested):
    for item in nested:
        if isinstance(item, (list, tuple)):
            yield from deep_flatten(item)
        else:
            yield item

list(deep_flatten([1, [2, [3, 4]], [5, [6, [7]]]]))
# [1, 2, 3, 4, 5, 6, 7]

# 数据管道：reader → filter → transform，全程 O(1) 内存
def pipeline(path):
    def reader():
        with open(path) as f:
            for line in f: yield line.strip()
    def errors(lines):
        for l in lines:
            if 'ERROR' in l: yield l
    yield from errors(reader())
```

---

<a id="s05"></a>

## 05 · async / await 协程

### 演进：`yield`(2.5) → `yield from`(3.3) → `@asyncio.coroutine`(3.4) → `async def + await`(3.5+)

### `async def` 与 coroutine 对象

```python
import asyncio

async def greet(name):
    return f"Hello, {name}"

coro = greet("World")        # 不执行！返回 coroutine 对象
result = asyncio.run(coro)   # 事件循环驱动 → "Hello, World"
```

### Awaitable 类型

| Awaitable | 说明 |
|-----------|------|
| `coroutine` | `async def` 调用返回的对象 |
| `asyncio.Task` | `create_task()` 包装后的协程 |
| `asyncio.Future` | 底层异步操作的结果占位符 |
| `__await__` 对象 | 自定义 awaitable |

### `create_task()` vs `await`：并发 vs 串行

```python
async def fetch(url, delay):
    await asyncio.sleep(delay)
    return f"{url} done"

async def serial():       # 总耗时 = 1+2+3 = 6s
    r1 = await fetch("a", 1)
    r2 = await fetch("b", 2)
    r3 = await fetch("c", 3)

async def concurrent():   # 总耗时 = max(1,2,3) = 3s
    t1 = asyncio.create_task(fetch("a", 1))
    t2 = asyncio.create_task(fetch("b", 2))
    t3 = asyncio.create_task(fetch("c", 3))
    return [await t1, await t2, await t3]
```

### `gather()` vs `wait()` vs `as_completed()`

| API | 返回值 | 异常处理 | 适用场景 |
|-----|--------|---------|---------|
| `gather(*coros)` | 有序结果列表 | `return_exceptions=True` | 全部结果、顺序固定 |
| `wait(tasks)` | `(done, pending)` 集合 | `return_when` 策略 | 细粒度控制（超时取消） |
| `as_completed(coros)` | Future 迭代器 | 逐个获取 | 谁先完成先处理 |

```python
async def demo():
    # gather: 有序收集
    results = await asyncio.gather(
        fetch("a", 1), fetch("b", 2), return_exceptions=True)

    # as_completed: 先到先处理
    for fut in asyncio.as_completed([fetch("a", 3), fetch("b", 1)]):
        print(await fut)   # b 先打印

    # wait: 超时取消
    tasks = [asyncio.create_task(fetch(f"{i}", i)) for i in range(5)]
    done, pending = await asyncio.wait(tasks, timeout=2)
    for t in pending: t.cancel()
```

### 事件循环调度时序

```mermaid
sequenceDiagram
    participant EL as 事件循环
    participant A as 协程A
    participant B as 协程B
    participant C as 协程C
    EL->>A: 启动
    A-->>EL: await sleep(1)
    EL->>B: 启动
    B-->>EL: await sleep(2)
    EL->>C: 启动
    C-->>EL: await sleep(3)
    Note over EL: 1s→恢复A, 2s→恢复B, 3s→恢复C
```

### 实战：并发 HTTP 请求 & 阻塞陷阱

```python
# 并发请求（aiohttp + gather）
async def main():
    async with aiohttp.ClientSession() as s:
        tasks = [s.get(url) for url in urls]
        results = await asyncio.gather(*tasks)   # 总耗时 = max(单次)

# ❌ 阻塞陷阱
async def bad():
    time.sleep(3)       # ❌ 阻塞整个事件循环！

async def good():
    await asyncio.to_thread(time.sleep, 3)      # ✅ Python 3.9+
    # 或
    await asyncio.get_event_loop().run_in_executor(None, time.sleep, 3)
```

> **口诀**：`async` 里**零阻塞**——`time.sleep`、同步 IO、CPU 密集全部扔线程池。

---

<a id="s06"></a>

## 06 · 异步迭代与异步生成器

### 协议对照

| 同步 | 异步 |
|------|------|
| `__iter__` / `__next__` | `__aiter__` / `__anext__` |
| `StopIteration` | `StopAsyncIteration` |
| `for x in obj` | `async for x in obj` |

### 异步生成器（最常用写法）

```python
async def async_range(start, stop):
    cur = start
    while cur < stop:
        await asyncio.sleep(0.01)   # 模拟异步 IO
        yield cur
        cur += 1

async def main():
    async for i in async_range(0, 5):
        print(i)
```

### `async with`：异步上下文管理器

```python
class AsyncDB:
    async def __aenter__(self):
        await asyncio.sleep(0.1)        # 模拟连接
        self.conn = "db_conn"
        return self.conn

    async def __aexit__(self, *exc):
        await asyncio.sleep(0.05)       # 模拟关闭
        return False
```

### 实战：异步流式查询

```python
async def stream_query(pool, sql, batch=100):
    """异步生成器：流式读取大量数据"""
    async with pool.acquire() as conn:
        async with conn.transaction():
            cur = await conn.cursor(sql)
            while True:
                rows = await cur.fetch(batch)
                if not rows: break
                for row in rows:
                    yield row

async def process(pool):
    async for user in stream_query(pool, "SELECT * FROM users"):
        await send_notification(user)
```

---

<a id="s07"></a>

## 07 · 上下文管理器

### `with` 语句协议

```python
class ManagedResource:
    def __enter__(self):
        print("获取资源")
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        print("释放资源")
        # 返回 True → 吞掉异常；False/None → 异常继续传播
        return False
```

等价展开：`mgr.__enter__()` → 执行 with 块 → 无论是否异常都调用 `mgr.__exit__(exc_type, exc_val, exc_tb)`。

### `__exit__` 异常处理

```python
class Suppress:
    def __init__(self, *excs):  self.excs = excs
    def __enter__(self):        return self
    def __exit__(self, et, ev, tb):
        return et and issubclass(et, self.excs)  # True → 吞异常

with Suppress(ValueError):
    int("bad")              # ValueError 被吞掉
print("继续执行")
```

### `contextlib.contextmanager`

```python
from contextlib import contextmanager

@contextmanager
def timer(label):
    import time
    start = time.perf_counter()
    try:
        yield start                              # yield 前 = __enter__
    finally:
        print(f"[{label}] {time.perf_counter()-start:.4f}s")  # yield 后 = __exit__

with timer("排序"):
    sorted(range(10**6), reverse=True)
```

### `contextlib` 工具箱

| 工具 | 用途 |
|------|------|
| `contextmanager` | 生成器 → 上下文管理器 |
| `asynccontextmanager` | 异步版本 |
| `suppress(*exc)` | 吞掉指定异常 |
| `redirect_stdout(f)` | 重定向 stdout |
| `ExitStack` | 动态管理多个上下文 |
| `closing(obj)` | 确保 `obj.close()` |
| `nullcontext(v)` | 无操作上下文管理器 |

### `ExitStack` & 事务管理器

```python
from contextlib import ExitStack, contextmanager

# 动态管理不定数量文件
def process_files(paths):
    with ExitStack() as stack:
        files = [stack.enter_context(open(p)) for p in paths]
        for f in files: print(f.readline())

# 数据库事务
@contextmanager
def db_transaction(conn):
    cur = conn.cursor()
    try:
        yield cur
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        cur.close()
```

---

<a id="s08"></a>

## 08 · 实战对比表

| 维度 | 迭代器 | 生成器 | 协程 (async) | 线程 |
|------|--------|--------|-------------|------|
| **创建方式** | `class` + `__iter__/__next__` | `yield` | `async def` | `Thread()` |
| **调度方式** | 调用方驱动 | 调用方驱动 | 事件循环 | OS 抢占 |
| **并发能力** | 无 | 无 | 协作式 | 抢占式 |
| **适用场景** | 自定义遍历 | 惰性序列/管道 | IO 密集并发 | 兼容同步库 |
| **内存开销** | 取决于实现 | O(1)/frame | ~O(1)/coro | ~8MB/thread |
| **取消机制** | 停止 `next()` | `close()`/`throw()` | `Task.cancel()` | Event 标志 |
| **双向通信** | 自行实现 | `send()`/`yield` | `await` 返回值 | 共享变量+Lock |
| **GIL 影响** | N/A | N/A | IO 时释放 | IO 时释放 |
| **单机并发量** | N/A | N/A | 万~十万 | 千级 |

**选型决策树**：

```mermaid
graph TD
    S["需求分析"]
    S -->|序列/流| LAZY["惰性求值？"]
    LAZY -->|是| GEN["生成器"]
    LAZY -->|否| ITER["迭代器类"]
    S -->|并发| IO["IO 密集？"]
    IO -->|是| ASYNC["async/await"]
    IO -->|否| MP["multiprocessing"]

    style GEN fill:#a9dfbf,stroke:#27ae60
    style ITER fill:#aed6f1,stroke:#2980b9
    style ASYNC fill:#d2b4de,stroke:#8e44ad
    style MP fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s09"></a>

## 09 · 知识地图

```
迭代器生成器与协程
├── 可迭代协议 ─────────────── Python语言内核
│   ├── Iterable (__iter__)
│   ├── Iterator (__iter__ + __next__)
│   ├── StopIteration
│   └── collections.abc 类型判断
├── 生成器 ─────────────────── 高级OOP与元编程
│   ├── yield 暂停/恢复
│   ├── 状态机: CREATED → RUNNING → SUSPENDED → CLOSED
│   ├── send() / throw() / close()
│   ├── 生成器表达式 vs 列表推导式
│   └── 惰性求值: 大文件 / 管道 / 无限序列
├── yield from ─────────────── 委托生成器
│   ├── 自动转发 send/throw/close
│   ├── StopIteration.value 返回值
│   └── 递归扁平化 / 数据管道
├── async/await ────────────── 并发编程
│   ├── 演进: yield → yield from → async/await
│   ├── coroutine / Task / Future
│   ├── create_task (并发) vs await (串行)
│   ├── gather / wait / as_completed
│   ├── 事件循环: asyncio.run()
│   └── 阻塞陷阱: to_thread / run_in_executor
├── 异步迭代 ───────────────── 流式处理
│   ├── __aiter__ + __anext__ → async for
│   ├── 异步生成器 (async def + yield)
│   └── async with → __aenter__ / __aexit__
├── 上下文管理器 ───────────── 高级OOP与元编程
│   ├── __enter__ / __exit__
│   ├── __exit__ 异常处理 (True 吞异常)
│   ├── contextlib: contextmanager / ExitStack
│   └── suppress / redirect_stdout / nullcontext
└── 实战选型 ───────────────── IO模型 进程线程协程
    ├── 迭代器: 自定义遍历逻辑
    ├── 生成器: 惰性序列 / 数据管道
    ├── async: IO 密集并发 (万级协程)
    └── 线程: 兼容同步库 / 老代码
```

---

[← 上一篇 · Python 装饰器、描述符与元类](Day02-高级OOP与元编程.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · Python 线程、进程与 asyncio →](Day04-并发编程.md)
