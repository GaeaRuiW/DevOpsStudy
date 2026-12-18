# Python 线程、进程与 asyncio

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 04 课

> **学习目标**　针对 I/O 密集和计算密集任务选择并发方案。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · Python 并发模型概览](#s02)
- [03 · threading 多线程](#s03)
- [04 · multiprocessing 多进程](#s04)
- [05 · concurrent.futures 统一接口](#s05)
- [06 · asyncio 深度实战](#s06)
- [07 · 并发模式实战](#s07)
- [08 · 选型决策树](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Python 对象模型与内存管理](Day01-Python语言内核.md)、[Python 迭代器、生成器与协程](Day03-迭代器生成器与协程.md)、[IO模型](../../DevOps/操作系统/IO模型.md)、[进程线程协程](../../DevOps/操作系统/进程线程协程.md)、[FastAPI、Django 与 Flask](Day05-Web框架深度.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph PY ["Python 并发体系"]
        direction TB
        THREAD["threading<br/>Thread / Lock / Queue"]
        PROC["multiprocessing<br/>Process / Pool / IPC"]
        ASYNC["asyncio<br/>EventLoop / Task / gather"]
        FUTURES["concurrent.futures<br/>ThreadPool / ProcessPool"]
    end

    GIL["GIL 全局解释器锁"] -->|"限制"| THREAD
    GIL -->|"每进程独立"| PROC
    THREAD -->|"IO 密集有效"| IO["IO 密集型"]
    PROC -->|"真并行"| CPU["CPU 密集型"]
    ASYNC -->|"协作式"| IO
    FUTURES -->|"统一接口"| THREAD
    FUTURES -->|"统一接口"| PROC

    style GIL fill:#f8d7da,stroke:#c0392b,stroke-width:2px
    style THREAD fill:#d6eaf8,stroke:#2980b9
    style PROC fill:#d5f5e3,stroke:#27ae60
    style ASYNC fill:#fdebd0,stroke:#e67e22
    style FUTURES fill:#e8daef,stroke:#8e44ad
```

> **一句话**：IO 密集选 asyncio（首选）或 threading，CPU 密集选 multiprocessing，统一接口用 concurrent.futures。

---

<a id="s02"></a>

## 02 · Python 并发模型概览

### 并发 vs 并行

| | 并发 Concurrency | 并行 Parallelism |
|---|---|---|
| **本质** | 交替执行，宏观"同时" | 真正同时执行 |
| **硬件** | 单核即可 | 需要多核 |
| **Python** | threading / asyncio | multiprocessing |

### CPU 密集 vs IO 密集：选型核心维度

| 类型 | 特征 | 典型场景 | 瓶颈 |
|------|------|---------|------|
| **CPU 密集** | 大量计算，CPU 使用率高 | 图像处理、加密、科学计算 | CPU 算力 |
| **IO 密集** | 大量等待，CPU 空闲 | 网络请求、文件读写、DB 查询 | IO 响应 |

### 三方案适用矩阵

| | CPU 密集 | IO 密集 | 混合型 |
|---|:---:|:---:|:---:|
| **threading** | ❌ GIL 限制 | ✅ 等待时释放 GIL | ⚠️ CPU 部分无加速 |
| **multiprocessing** | ✅ 真并行 | ✅ 但开销大 | ✅ 最通用 |
| **asyncio** | ❌ 单线程 | ✅✅ 最高效 | ⚠️ 需 `to_thread` 包装 |

### 全方位对比表

| 维度 | threading | multiprocessing | asyncio |
|------|-----------|----------------|---------|
| **GIL** | 受限 | 不受限（独立 GIL） | 不受限（单线程） |
| **内存** | ~8MB/线程 | 重（进程拷贝） | ~KB/协程 |
| **调度** | OS 抢占式 | OS 抢占式 | 用户态协作式 |
| **数据共享** | 共享内存（需锁） | IPC / 共享内存 | 共享（单线程无竞争） |
| **创建开销** | ~ms | ~100ms | ~μs |
| **并发量级** | 数百 | 数十 | 数万 |
| **适用** | 老项目简单 IO 并发 | CPU 密集 | 新项目高并发网络 |

---

<a id="s03"></a>

## 03 · threading 多线程

### GIL 下的真相

```python
import threading, time

def cpu_bound(n):
    total = 0
    for i in range(n):
        total += i * i

N = 20_000_000

# 单线程 ~3.2s
start = time.perf_counter()
cpu_bound(N); cpu_bound(N)
print(f"单线程: {time.perf_counter() - start:.2f}s")

# 多线程 ~3.5s（更慢！GIL 竞争开销）
start = time.perf_counter()
t1 = threading.Thread(target=cpu_bound, args=(N,))
t2 = threading.Thread(target=cpu_bound, args=(N,))
t1.start(); t2.start(); t1.join(); t2.join()
print(f"多线程: {time.perf_counter() - start:.2f}s")
```

> **结论**：CPU 密集下多线程甚至**更慢**；IO 密集时线程等待 IO 会释放 GIL，多线程有效。

### 创建线程与守护线程

```python
import threading

# target 参数（推荐）
t = threading.Thread(target=worker, args=("A",), daemon=True)
t.start()
t.join()

# 继承 Thread 类
class MyThread(threading.Thread):
    def run(self):
        print(f"Thread {self.name} running")

# daemon=True：主线程退出时自动终止，不执行 finally / atexit
```

### 同步原语

```python
import threading

# Lock —— 互斥锁
lock = threading.Lock()
with lock:
    counter += 1  # 不加锁 → 多线程下结果错误

# RLock —— 可重入锁（同一线程可多次 acquire）
rlock = threading.RLock()
def recursive(n):
    with rlock:
        if n > 0: recursive(n - 1)  # Lock 会死锁，RLock 不会

# Semaphore —— 限制并发数
sem = threading.Semaphore(3)  # 最多 3 个线程同时执行
with sem: do_work()

# Event —— 线程间信号
event = threading.Event()
event.wait()   # 阻塞直到 set()
event.set()    # 唤醒所有 wait 的线程

# Condition —— 条件变量（生产者-消费者）
cond = threading.Condition()
with cond:
    cond.wait()    # 释放锁并等待
    cond.notify()  # 唤醒一个

# Barrier —— 栅栏（等所有线程到齐）
barrier = threading.Barrier(3)
barrier.wait()  # 3 个线程都到达后一起继续
```

### 线程安全数据结构

```python
import queue
q = queue.Queue(maxsize=10)
q.put("item")       # 满了阻塞
q.get()              # 空了阻塞
q.task_done()        # 配合 q.join() 使用

# collections.deque：append/pop 原子（CPython 实现），但组合操作需加锁
```

### 死锁与避免

```
四个必要条件：互斥 / 持有并等待 / 不可抢占 / 循环等待
避免：锁排序（统一顺序获取）/ 超时（lock.acquire(timeout=5)）/ with 语句
```

```python
# ❌ 死锁：thread_1 先 A 后 B，thread_2 先 B 后 A
# ✅ 修复：统一先 A 后 B
```

### `threading.local()`

```python
local_data = threading.local()
def worker(val):
    local_data.value = val  # 每个线程独立副本
# Flask 的 request / g 底层用 Werkzeug 的 LocalStack（基于 threading.local）
```

---

<a id="s04"></a>

## 04 · multiprocessing 多进程

### 绕过 GIL

每个进程有独立的 Python 解释器 + 独立 GIL + 独立内存空间，OS 层真并行。

### 创建进程与 IPC

```python
import multiprocessing as mp

# 创建进程
if __name__ == "__main__":  # 必须！spawn 模式下防止无限创建
    p = mp.Process(target=worker, args=("W1",))
    p.start(); p.join()

# Queue —— 最常用 IPC
q = mp.Queue()
q.put("item"); q.get()

# Pipe —— 双向管道（两个进程间）
parent_conn, child_conn = mp.Pipe()
child_conn.send("hello"); parent_conn.recv()

# Value/Array —— 共享内存（需锁保护）
counter = mp.Value('i', 0)  # 'i'=int
with lock: counter.value += 1

# Manager —— 代理对象（list/dict，走网络代理，最慢但最灵活）
with mp.Manager() as m:
    shared = m.list([])
```

> **性能**：`Value/Array` > `Queue` > `Manager`

### 进程池 Pool

```python
if __name__ == "__main__":
    with mp.Pool(4) as pool:
        results = pool.map(cpu_task, [10**6] * 8)           # 阻塞，保序
        ar = pool.apply_async(cpu_task, (10**6,))            # 非阻塞
        for r in pool.imap_unordered(cpu_task, [10**6]*8):   # 按完成顺序
            print(r)
```

### `shared_memory` (Python 3.8+)

```python
from multiprocessing import shared_memory
import numpy as np

shm = shared_memory.SharedMemory(create=True, size=1024, name="my_shm")
arr = np.ndarray((10,), dtype=np.float64, buffer=shm.buf)  # 零拷贝！
# 另一个进程：shm2 = shared_memory.SharedMemory(name="my_shm")
shm.close(); shm.unlink()
```

### fork vs spawn

| | fork | spawn |
|---|---|---|
| **机制** | 复制父进程（COW） | 新建解释器 + pickle 传参 |
| **速度** | 快 | 慢 |
| **安全** | ⚠️ 可能复制锁状态→死锁 | ✅ 安全 |
| **默认** | Linux | macOS 3.8+ / Windows |

```python
mp.set_start_method('spawn')          # 全局设置（一次性）
ctx = mp.get_context('spawn')         # 推荐：context 不影响全局
```

### CPU 密集多进程加速

```python
if __name__ == "__main__":
    N, TASKS = 5_000_000, 4
    # 单进程串行
    start = time.perf_counter()
    for _ in range(TASKS): heavy_compute(N)
    serial = time.perf_counter() - start

    # 多进程并行
    start = time.perf_counter()
    with mp.Pool(TASKS) as pool:
        pool.map(heavy_compute, [N] * TASKS)
    parallel = time.perf_counter() - start
    print(f"加速比: {serial/parallel:.1f}x")  # 4 核 ≈ 4x
```

---

<a id="s05"></a>

## 05 · concurrent.futures 统一接口

### 核心 API

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed

with ThreadPoolExecutor(max_workers=5) as executor:  # 换成 ProcessPoolExecutor 即可切 CPU 密集
    # submit → Future
    future = executor.submit(fetch_url, "https://example.com")
    future.done()      # 是否完成
    future.result()    # 阻塞获取结果
    future.cancel()    # 取消（已执行的无法取消）

    # map —— 批量提交，结果保序
    results = executor.map(process, range(10))

    # as_completed —— 按完成顺序迭代
    futures = {executor.submit(fetch, url): url for url in urls}
    for f in as_completed(futures):
        url, data = f.result()
```

### 实战：并发请求 API

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import urllib.request, time

def fetch_url(url):
    with urllib.request.urlopen(url, timeout=5) as resp:
        return url, len(resp.read())

urls = ["https://httpbin.org/get", "https://httpbin.org/ip",
        "https://httpbin.org/headers", "https://httpbin.org/delay/1"]

start = time.perf_counter()
with ThreadPoolExecutor(5) as ex:
    for f in as_completed({ex.submit(fetch_url, u): u for u in urls}):
        print(f.result())
print(f"并发耗时: {time.perf_counter()-start:.2f}s")  # 远少于串行
```

---

<a id="s06"></a>

## 06 · asyncio 深度实战

### 事件循环核心

```mermaid
graph TB
    subgraph LOOP ["事件循环 Event Loop"]
        SEL["selectors<br/>(epoll/kqueue)"]
        READY["就绪队列"]
        SCHED["调度队列"]
    end
    T1["Task A (await IO)"] -->|"IO 就绪"| SEL
    SEL -->|"回调入队"| READY
    READY -->|"取出执行"| T2["Task B (运行中)"]
    T3["Task C (await sleep)"] -->|"定时到期"| SCHED -->|"移入"| READY

    style LOOP fill:#fff3e0,stroke:#e67e22,stroke-width:2px
    style SEL fill:#fdebd0,stroke:#f39c12
    style READY fill:#d5f5e3,stroke:#27ae60
    style SCHED fill:#d6eaf8,stroke:#2980b9
```

> 核心工作：检查 IO 就绪 + 定时器到期 → 就绪回调入队 → 逐个执行。单线程，靠切换协程实现并发。

### `asyncio.run()` vs 手动管理

```python
# ✅ 推荐（3.7+）
asyncio.run(main())

# 低版本 / 需要控制
loop = asyncio.new_event_loop()
loop.run_until_complete(main())
loop.close()
```

### Task vs Coroutine

```python
async def main():
    # 串行（2 秒）
    r1 = await fetch_data()
    r2 = await fetch_data()

    # 并发（1 秒）—— create_task 立即调度
    t1 = asyncio.create_task(fetch_data())
    t2 = asyncio.create_task(fetch_data())
    r1, r2 = await t1, await t2
```

### 并发控制：gather / wait / as_completed / TaskGroup

```python
# gather —— 等全部完成，结果保序
results = await asyncio.gather(coro1(), coro2(), return_exceptions=True)

# wait —— 更灵活
done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)

# as_completed —— 按完成顺序
for coro in asyncio.as_completed(coros):
    result = await coro

# TaskGroup (3.11+) —— 结构化并发，一个失败自动取消其余
async with asyncio.TaskGroup() as tg:
    t1 = tg.create_task(worker("A", 1))
    t2 = tg.create_task(worker("B", 2))
# 退出 async with 时所有任务已完成；异常抛 ExceptionGroup
```

### 超时与限流

```python
# 超时
result = await asyncio.wait_for(slow_op(), timeout=2.0)  # 超时抛 TimeoutError
async with asyncio.timeout(2.0): ...  # 3.11+ 上下文管理器

# Semaphore 限制并发
sem = asyncio.Semaphore(10)
async def limited_fetch(url):
    async with sem:
        return await real_fetch(url)
```

### 在 async 中跑同步代码

```python
# to_thread (3.9+) —— 扔到线程池
result = await asyncio.to_thread(blocking_io_func)

# run_in_executor —— 通用（可指定线程池/进程池）
loop = asyncio.get_running_loop()
result = await loop.run_in_executor(None, sync_func)          # 默认线程池
result = await loop.run_in_executor(ProcessPoolExecutor(), cpu_func)  # 进程池
```

### 常见陷阱

```python
# ❌ 忘记 await → 协程对象未执行
asyncio.sleep(1)  # RuntimeWarning: never awaited

# ❌ 协程中调用阻塞函数 → 冻结整个事件循环
time.sleep(5)  # 应该用 await asyncio.sleep(5)

# ❌ create_task 引用丢失 → 可能被 GC
asyncio.create_task(coro())  # 应该 task = asyncio.create_task(coro())
```

### 事件循环调度流程

```mermaid
sequenceDiagram
    participant EL as 事件循环
    participant TA as Task A
    participant TB as Task B
    participant IO as IO(epoll)

    EL->>TA: 执行 Task A
    TA-->>EL: await fetch() → 让出（注册 IO）
    EL->>IO: 注册 socket 事件
    EL->>TB: 执行 Task B
    TB-->>EL: await sleep(1) → 让出（注册定时器）
    IO-->>EL: socket 就绪
    EL->>TA: 恢复 Task A → 完成
    Note over EL: 定时器到期
    EL->>TB: 恢复 Task B → 完成
```

---

<a id="s07"></a>

## 07 · 并发模式实战

### 异步生产者-消费者

```python
import asyncio

async def producer(q: asyncio.Queue, name: str):
    for i in range(5):
        await q.put(f"{name}-{i}")
    await q.put(None)

async def consumer(q: asyncio.Queue, num_producers: int):
    done = 0
    while done < num_producers:
        item = await q.get()
        if item is None: done += 1; continue
        print(f"消费: {item}")

async def main():
    q = asyncio.Queue(maxsize=5)  # maxsize 实现背压
    await asyncio.gather(producer(q,"P0"), producer(q,"P1"), consumer(q, 2))
```

### Fan-out / Fan-in

```python
async def fan_out_fan_in(items):
    async def worker(item):
        await asyncio.sleep(0.5)
        return f"done_{item}"
    tasks = [asyncio.create_task(worker(i)) for i in items]  # Fan-out
    return await asyncio.gather(*tasks)                       # Fan-in
```

### 令牌桶限流器

```python
class TokenBucket:
    def __init__(self, rate: float, capacity: int):
        self.rate, self.capacity = rate, capacity
        self.tokens, self.last = capacity, time.monotonic()
        self._lock = asyncio.Lock()

    async def acquire(self):
        async with self._lock:
            now = time.monotonic()
            self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.rate)
            self.last = now
            if self.tokens >= 1:
                self.tokens -= 1; return True
            return False
```

### 优雅停机

```python
stop = asyncio.Event()
loop = asyncio.get_running_loop()
for sig in (signal.SIGINT, signal.SIGTERM):
    loop.add_signal_handler(sig, stop.set)

# worker 中循环检查 stop.is_set()
```

### 异步爬虫（限流 + 超时 + 指数退避重试）

```python
async def fetch_retry(session, url, sem, retries=3, timeout=10.0):
    async with sem:
        for attempt in range(1, retries + 1):
            try:
                async with asyncio.timeout(timeout):
                    async with session.get(url) as resp:
                        return url, resp.status, len(await resp.read())
            except (TimeoutError, aiohttp.ClientError):
                if attempt == retries: return url, -1, 0
                await asyncio.sleep(2 ** attempt * 0.5)  # 指数退避

async def crawl(urls, concurrency=20):
    sem = asyncio.Semaphore(concurrency)
    async with aiohttp.ClientSession() as session:
        return await asyncio.gather(*(fetch_retry(session, u, sem) for u in urls))
```

---

<a id="s08"></a>

## 08 · 选型决策树

```mermaid
flowchart TD
    START["需要并发？"] --> TYPE{"任务类型？"}
    TYPE -->|"CPU 密集"| MP["multiprocessing / ProcessPoolExecutor<br/>进程数 = cpu_count()"]
    TYPE -->|"IO 密集"| IO_Q{"项目情况？"}
    TYPE -->|"混合型"| MIX["mp + asyncio.to_thread()"]
    IO_Q -->|"新项目 / async 框架"| AIO["asyncio<br/>Semaphore 控制并发 50-200"]
    IO_Q -->|"老项目 / 简单场景"| THR["threading / ThreadPoolExecutor<br/>线程数 ≈ 5 × cpu_count()"]

    style START fill:#fff3e0,stroke:#e67e22,stroke-width:2px
    style MP fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style AIO fill:#fdebd0,stroke:#e67e22,stroke-width:2px
    style THR fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style MIX fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s09"></a>

## 09 · 知识地图

```
并发编程
├── 并发模型概览
│   ├── 并发 vs 并行                → 进程线程协程
│   ├── CPU 密集 vs IO 密集         → IO模型
│   └── 三方案对比矩阵
├── threading 多线程
│   ├── GIL 真相                    → Python语言内核
│   ├── 同步原语                    → Lock / RLock / Semaphore / Event / Condition
│   ├── 线程安全                    → queue.Queue / deque
│   ├── 死锁                        → 四条件 / 锁排序 / 超时
│   └── threading.local()           → Flask request 上下文
├── multiprocessing 多进程
│   ├── IPC                         → Queue / Pipe / Value / Manager
│   ├── Pool                        → map / apply_async / imap_unordered
│   ├── shared_memory (3.8+)        → 零拷贝 NumPy
│   └── fork vs spawn               → 安全性 / 平台差异
├── concurrent.futures
│   ├── ThreadPoolExecutor          → IO 密集
│   ├── ProcessPoolExecutor         → CPU 密集
│   └── Future / as_completed       → 统一异步结果接口
├── asyncio
│   ├── 事件循环                    → IO模型 (epoll/kqueue)
│   ├── Task vs Coroutine           → create_task 立即调度
│   ├── gather / wait / TaskGroup   → 并发控制
│   ├── Semaphore / timeout         → 限流 / 超时
│   ├── to_thread / run_in_executor → 同步桥接
│   └── 陷阱                        → 忘 await / 阻塞 / 引用丢失
├── 并发模式
│   ├── 生产者-消费者               → Queue + 毒丸 + 背压
│   ├── Fan-out / Fan-in            → gather + create_task
│   ├── 限流器                      → 令牌桶 / Semaphore
│   └── 优雅停机                    → signal + Event
└── 关联
    ├── Python语言内核     → GIL 详解
    ├── 迭代器生成器与协程 → async/await 基础
    ├── Web框架深度        → WSGI/ASGI 并发模型
    └── IO模型                   → select/poll/epoll
```

---

[← 上一篇 · Python 迭代器、生成器与协程](Day03-迭代器生成器与协程.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · FastAPI、Django 与 Flask →](Day05-Web框架深度.md)
