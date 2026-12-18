# Python 设计模式与异步任务

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 10 课

> **学习目标**　哪些工作应当从请求处理流程迁移到后台任务队列？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景图](#s01)
- [02 · Python 设计模式](#s02)
- [03 · SOLID 原则在 Python 中的体现](#s03)
- [04 · Celery 分布式任务队列](#s04)
- [05 · 微服务架构](#s05)
- [06 · 限流与熔断](#s06)
- [07 · 性能调优](#s07)
- [08 · 缓存设计](#s08)
- [09 · 系统设计实战](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　[Python 装饰器、描述符与元类](Day02-高级OOP与元编程.md) · [Python 线程、进程与 asyncio](Day04-并发编程.md) · [FastAPI、Django 与 Flask](Day05-Web框架深度.md) · [REST API、认证与授权](Day07-API设计与认证鉴权.md) · [Python Web 服务部署与运维](Day09-部署与运维.md) · 系统设计 · [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph ARCH ["架构能力"]
        DP["设计模式"] --> CREATE["创建型<br/>单例/工厂"] & STRUCT["结构型<br/>代理/装饰器"] & BEHAVE["行为型<br/>策略/观察者"]
        DIST["分布式任务"] --> CELERY["Celery"] & BROKER["Broker<br/>Redis/RabbitMQ"] & WF["工作流<br/>chain/chord"]
        MS["微服务"] --> COMM["REST/gRPC/MQ"] & GW["API 网关"] & SAGA["Saga/最终一致"]
        PERF["性能调优"] --> PROF["cProfile/py-spy"] & CACHE["lru_cache/Redis"] & LIMIT["令牌桶/断路器"]
    end

    style ARCH fill:#2c3e50,stroke:#1a252f,color:#fff
    style DP fill:#3498db,stroke:#2980b9,color:#fff
    style DIST fill:#e74c3c,stroke:#c0392b,color:#fff
    style MS fill:#27ae60,stroke:#1e8449,color:#fff
    style PERF fill:#f39c12,stroke:#e67e22,color:#fff
    style CREATE fill:#5dade2,stroke:#3498db,color:#fff
    style STRUCT fill:#5dade2,stroke:#3498db,color:#fff
    style BEHAVE fill:#5dade2,stroke:#3498db,color:#fff
    style CELERY fill:#ec7063,stroke:#e74c3c,color:#fff
    style BROKER fill:#ec7063,stroke:#e74c3c,color:#fff
    style WF fill:#ec7063,stroke:#e74c3c,color:#fff
    style COMM fill:#58d68d,stroke:#27ae60,color:#fff
    style GW fill:#58d68d,stroke:#27ae60,color:#fff
    style SAGA fill:#58d68d,stroke:#27ae60,color:#fff
    style PROF fill:#f9e79f,stroke:#f39c12,color:#333
    style CACHE fill:#f9e79f,stroke:#f39c12,color:#333
    style LIMIT fill:#f9e79f,stroke:#f39c12,color:#333
```

> 核心理解：**设计模式**解决代码可维护性，**Celery**解决异步任务编排，**微服务**解决团队协作与独立部署，**性能调优**解决生产瓶颈。四者组合回答"如何设计一个可扩展、高可用的后端系统"。

---

<a id="s02"></a>

## 02 · Python 设计模式

### 单例模式

```python
# ---- 方式一：模块级别（Python 模块天然单例，推荐） ----
# config.py
class _Config:
    def __init__(self):
        self.debug = False
        self.db_url = "postgresql://localhost/mydb"
config = _Config()          # 模块级实例，import 多次只执行一次

# ---- 方式二：__new__ 覆盖 ----
class Singleton:
    _instance = None
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
    def __init__(self, value=None):
        self.value = value  # 坑：每次调用都执行 __init__，会覆盖属性

a, b = Singleton(1), Singleton(2)
assert a is b and a.value == 2  # __init__ 被重复调用！

# ---- 方式三：装饰器实现 ----
from functools import wraps
def singleton(cls):
    instances = {}
    @wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance

@singleton
class Database:
    def __init__(self, url: str): self.url = url

# ---- 方式四：元类实现（最"正统"） ----
class SingletonMeta(type):
    _instances = {}
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Logger(metaclass=SingletonMeta):
    def __init__(self): self.log_file = "/var/log/app.log"

# ---- 线程安全版本：DCL 双重检查锁定 ----
import threading
class ThreadSafeSingleton:
    _instance = None
    _lock = threading.Lock()
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:           # 第一次检查（避免每次加锁）
            with cls._lock:
                if cls._instance is None:   # 第二次检查（真正的线程安全）
                    cls._instance = super().__new__(cls)
        return cls._instance
```

### 工厂模式

```python
from abc import ABC, abstractmethod

class Database(ABC):
    @abstractmethod
    def connect(self) -> str: ...

class MySQL(Database):
    def connect(self): return "MySQL connected"
class PostgreSQL(Database):
    def connect(self): return "PostgreSQL connected"

# Pythonic 工厂：dict mapping 替代 if-else 链
DB_FACTORY: dict[str, type[Database]] = {
    "mysql": MySQL, "postgresql": PostgreSQL,
}
def create_database(db_type: str) -> Database:
    cls = DB_FACTORY.get(db_type)
    if not cls: raise ValueError(f"Unsupported: {db_type}")
    return cls()

# 支付工厂 —— 新增支付方式只加一行映射，符合开闭原则
PAYMENT_FACTORY = {"alipay": AlipayProcessor, "wechat": WechatPayProcessor, "stripe": StripeProcessor}
def get_processor(method: str) -> PaymentProcessor:
    return PAYMENT_FACTORY[method]()
```

### 策略模式

```python
from typing import Callable

# ---- Pythonic：函数作为一等公民，无需定义类 ----
def no_discount(price: float) -> float: return price

def percent_discount(pct: float) -> Callable[[float], float]:
    return lambda price: price * (1 - pct)

def fixed_discount(amount: float) -> Callable[[float], float]:
    return lambda price: max(0, price - amount)

class Order:
    def __init__(self, price: float, discount: Callable[[float], float] = no_discount):
        self.price, self.discount = price, discount
    def total(self) -> float: return self.discount(self.price)

Order(100, percent_discount(0.2)).total()  # 80.0
```

### 观察者模式

```python
from collections import defaultdict
from typing import Callable, Any

class EventBus:
    """发布-订阅事件总线（Django signals 就是这种模式）"""
    def __init__(self):
        self._subs: dict[str, list[Callable]] = defaultdict(list)
    def subscribe(self, event: str, cb: Callable): self._subs[event].append(cb)
    def publish(self, event: str, **kwargs: Any):
        for cb in self._subs[event]: cb(**kwargs)

bus = EventBus()
bus.subscribe("user_created", lambda user_id, **kw: print(f"Welcome email → {user_id}"))
bus.subscribe("user_created", lambda user_id, **kw: print(f"Init profile → {user_id}"))
bus.publish("user_created", user_id=42)
```

> **关联 Django**：`post_save.connect(handler, sender=User)` 就是观察者模式。

### 装饰器模式 vs Python 装饰器

| 维度 | GoF 装饰器模式 | Python `@decorator` |
|------|---------------|---------------------|
| **本质** | 对象包装（组合） | 函数/类包装（高阶函数） |
| **实现** | 包装类持有被装饰对象引用 | 闭包或类 `__call__` |
| **典型** | Java I/O Stream | `@login_required`、`@cache` |

### 代理模式

```python
class LazyProxy:
    """延迟加载代理 —— 首次访问时才初始化重量级资源"""
    def __init__(self): self._real = None
    def _ensure_loaded(self):
        if self._real is None: self._real = HeavyResource()  # 耗时初始化
    @property
    def data(self):
        self._ensure_loaded()
        return self._real.data

proxy = LazyProxy()   # 瞬间完成
print(proxy.data)     # 首次访问才加载
```

### 设计模式速查表

| 模式 | 意图 | Python 实现 | 框架示例 |
|------|------|------------|---------|
| **单例** | 全局唯一实例 | 模块变量 / 元类 | Django `settings` |
| **工厂** | 解耦对象创建 | dict mapping | DRF `serializer_class` |
| **策略** | 算法可替换 | 传入函数/闭包 | Django `AUTH_BACKENDS` |
| **观察者** | 解耦事件通知 | 回调列表 | Django `signals` |
| **装饰器** | 动态增强功能 | `@functools.wraps` | Flask `@app.route` |
| **代理** | 延迟/控制访问 | `__getattr__` 转发 | Django `QuerySet` 惰性 |
| **模板方法** | 定义算法骨架 | ABC + 抽象方法 | Django `CBV.dispatch()` |

---

<a id="s03"></a>

## 03 · SOLID 原则在 Python 中的体现

| 原则 | 含义 | Python 体现 |
|------|------|------------|
| **S** 单一职责 | 一个类/函数只做一件事 | `UserService` / `EmailService` 分离 |
| **O** 开闭 | 对扩展开放，对修改关闭 | ABC + 子类扩展，不改已有代码 |
| **L** 里氏替换 | 子类可替换父类 | `Protocol` 结构化子类型 + 鸭子类型 |
| **I** 接口隔离 | 小接口优于胖接口 | 多个 `Protocol` 替代一个大 ABC |
| **D** 依赖倒转 | 依赖抽象不依赖具体 | FastAPI `Depends` = 依赖注入 |

```python
# DIP 示例：FastAPI Depends 就是依赖注入
class UserRepository(Protocol):
    def get_user(self, user_id: int) -> dict: ...

class PostgresUserRepo:
    def get_user(self, user_id: int) -> dict:
        return {"id": user_id, "name": "Alice"}

def get_repo() -> UserRepository: return PostgresUserRepo()

@app.get("/users/{uid}")
def read_user(uid: int, repo: UserRepository = Depends(get_repo)):
    return repo.get_user(uid)  # 控制器依赖抽象，可替换为 MockRepo 测试
```

---

<a id="s04"></a>

## 04 · Celery 分布式任务队列

### 架构

```mermaid
graph LR
    WEB["Web App"] -->|"delay()/apply_async()"| BK["Broker<br/>Redis/RabbitMQ"]
    BK --> W1["Worker 1"] & W2["Worker 2"] & W3["Worker 3"]
    W1 & W2 & W3 --> RB["Result Backend"]
    W1 -.-> FL["Flower/Prometheus"]

    style WEB fill:#3498db,stroke:#2980b9,color:#fff
    style BK fill:#e74c3c,stroke:#c0392b,color:#fff
    style W1 fill:#27ae60,stroke:#1e8449,color:#fff
    style W2 fill:#27ae60,stroke:#1e8449,color:#fff
    style W3 fill:#27ae60,stroke:#1e8449,color:#fff
    style RB fill:#f39c12,stroke:#e67e22,color:#fff
    style FL fill:#9b59b6,stroke:#8e44ad,color:#fff
```

### 配置与 Task 定义

```python
# ---- celery_app.py ----
from celery import Celery
from celery.schedules import crontab

app = Celery("myproject")
app.conf.update(
    broker_url="redis://localhost:6379/0",
    result_backend="redis://localhost:6379/1",
    task_serializer="json",
    accept_content=["json"],
    # 可靠性三件套
    task_acks_late=True,                # 执行完再 ACK（防 worker 挂了丢消息）
    worker_prefetch_multiplier=1,       # 每次只预取 1 条（防堆积）
    task_reject_on_worker_lost=True,    # worker 异常退出 → 消息重新入队
    result_expires=3600,
    beat_schedule={
        "daily-report": {
            "task": "tasks.generate_report",
            "schedule": crontab(hour=2, minute=0),
        },
    },
)

# ---- tasks.py ----
@app.task(bind=True, max_retries=3)
def send_notification(self, user_id: int, message: str):
    try:
        resp = call_api(user_id, message)
        return {"user_id": user_id, "status": "sent"}
    except Exception as exc:
        raise self.retry(exc=exc, countdown=2 ** self.request.retries * 60)  # 指数退避

# 更简洁的自动重试
@app.task(autoretry_for=(ConnectionError, TimeoutError),
          retry_backoff=True, retry_backoff_max=600,
          retry_jitter=True, max_retries=5)
def sync_to_warehouse(order_id: int):
    call_warehouse_api(order_id)
```

### 调用方式

```python
send_notification.delay(user_id=42, message="Hello")           # 简便
send_notification.apply_async(args=[42, "Hello"],
    countdown=30, queue="high_priority", expires=300)           # 精确控制

result = send_notification.delay(42, "Hello")
result.id       # Task UUID
result.status   # PENDING → STARTED → SUCCESS / FAILURE
result.get(timeout=10)  # 阻塞等待（生产慎用）
```

### 幂等性保证

```python
@app.task(bind=True)
def process_payment(self, order_id: int, amount: float):
    # Redis SETNX 去重 —— 同一 order_id 只处理一次
    lock_key = f"payment_lock:{order_id}"
    if not redis_client.set(lock_key, 1, nx=True, ex=3600):
        return {"status": "duplicate"}
    try:
        execute_payment(order_id, amount)
        return {"status": "success"}
    except Exception:
        redis_client.delete(lock_key)  # 失败释放锁，允许重试
        raise
```

### 工作流编排

```python
from celery import chain, group, chord

# chain：串行管道 A → B → C（前者返回值传给后者）
chain(fetch_data.s(url), parse_data.s(), save_to_db.s()).apply_async()

# group：并行扇出
group(send_email.s(uid) for uid in user_ids).apply_async()

# chord：group + 回调（所有并行任务完成后汇总）
chord([analyze_region.s(r) for r in regions], aggregate_results.s()).apply_async()
```

> **chain vs chord**：chain 串行管道；chord = 并行 + 收尾回调（需要 Result Backend）。

### 监控

| 工具 | 特点 | 命令 |
|------|------|------|
| **Flower** | Web UI 实时看 worker/task | `celery -A app flower --port=5555` |
| **Prometheus** | 指标采集 + Grafana 可视化 | `celery-exporter` |

---

<a id="s05"></a>

## 05 · 微服务架构

### 单体 vs 微服务

| 维度 | 单体 | 微服务 |
|------|------|--------|
| **团队** | < 10 人 | > 10 人，多团队并行 |
| **部署** | 低频统一发布 | 高频独立部署 |
| **扩缩** | 整体扩缩 | 按服务独立扩缩 |
| **复杂度** | 代码复杂 | 运维复杂（网络 / 分布式事务） |
| **适用** | 创业初期 / MVP | 业务成熟、团队壮大 |

### 服务间通信

| 方式 | 适用场景 | 优势 | 劣势 |
|------|---------|------|------|
| **REST** | 对外 API、简单调用 | 通用、易调试 | 性能一般 |
| **gRPC** | 内部服务间调用 | 强类型、高性能、流式 | 浏览器差、调试难 |
| **消息队列** | 解耦、削峰 | 高吞吐、松耦合 | 排查复杂 |

### 分布式事务

| 方案 | 原理 | 一致性 | 复杂度 |
|------|------|--------|--------|
| **Saga** | 每步有补偿操作，失败反向回滚 | 最终一致 | 中 |
| **TCC** | Try-Confirm-Cancel 三阶段 | 强一致 | 高 |
| **最终一致** | 消息队列 + 本地事务表 | 最终一致 | 低 |

> **Python 实践**：大多数场景用 Saga + 消息队列做最终一致。强一致需求极少。

---

<a id="s06"></a>

## 06 · 限流与熔断

### 限流算法

```python
# ---- 令牌桶（Token Bucket）—— 允许突发流量 ----
import time, threading

class TokenBucket:
    def __init__(self, rate: float, capacity: int):
        self.rate, self.capacity = rate, capacity
        self.tokens, self.last = float(capacity), time.monotonic()
        self.lock = threading.Lock()

    def acquire(self) -> bool:
        with self.lock:
            now = time.monotonic()
            self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.rate)
            self.last = now
            if self.tokens >= 1:
                self.tokens -= 1
                return True
            return False

# ---- 滑动窗口：Redis + Lua 原子操作 ----
SLIDING_WINDOW_LUA = """
local key, window, limit, now = KEYS[1], tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)
if count < limit then
    redis.call('ZADD', key, now, now .. math.random())
    redis.call('EXPIRE', key, window)
    return 1
end
return 0
"""

def is_allowed(user_id: str, window: int = 60, limit: int = 100) -> bool:
    return bool(r.eval(SLIDING_WINDOW_LUA, 1, f"rl:{user_id}", window, limit, time.time()))
```

| 算法 | 原理 | 突发支持 | 适用 |
|------|------|:--------:|------|
| **令牌桶** | 恒速生成令牌 | 允许 | API 网关 |
| **滑动窗口** | 窗口内计数 | 精确限制 | 单用户限流 |
| **漏桶** | 恒速处理 | 不允许 | 匀速场景 |
| **固定窗口** | 时间段计数 | 临界突发 | 简单限流 |

### 熔断器（Circuit Breaker）

三状态：**Closed**（正常放行）→ 连续失败达阈值 → **Open**（快速失败）→ 超时后 → **Half-Open**（试探放行）→ 成功恢复 → Closed。

```python
class CircuitBreaker:
    """简化实现：failure_threshold=5 次失败后熔断，recovery_timeout=30s 后试探"""
    def __init__(self, threshold=5, timeout=30.0):
        self.threshold, self.timeout = threshold, timeout
        self.state, self.failures, self.last_fail = "CLOSED", 0, 0.0

    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.monotonic() - self.last_fail > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise Exception("Circuit OPEN — fast fail")
        try:
            result = func(*args, **kwargs)
            if self.state == "HALF_OPEN": self.state = "CLOSED"
            self.failures = 0
            return result
        except Exception:
            self.failures += 1
            self.last_fail = time.monotonic()
            if self.failures >= self.threshold: self.state = "OPEN"
            raise
# 生产环境推荐 pybreaker 库，自带线程安全 + 监听回调
```

### 重试：指数退避 + jitter

```python
def retry_with_backoff(max_retries=3, base=1.0, cap=60.0):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for i in range(max_retries + 1):
                try: return func(*args, **kwargs)
                except Exception:
                    if i == max_retries: raise
                    time.sleep(min(base * 2**i, cap) + random.uniform(0, 1))
        return wrapper
    return decorator
```

---

<a id="s07"></a>

## 07 · 性能调优

### 定位瓶颈工具

```python
# ---- cProfile：函数级 CPU profiling ----
import cProfile, pstats
profiler = cProfile.Profile()
profiler.enable()
slow_function()
profiler.disable()
pstats.Stats(profiler).sort_stats("cumulative").print_stats(20)

# ---- tracemalloc：标准库内存追踪 ----
import tracemalloc
tracemalloc.start()
# ... 业务代码 ...
for stat in tracemalloc.take_snapshot().statistics("lineno")[:10]:
    print(stat)
```

```bash
# py-spy：生产环境采样（零侵入、不需重启）
py-spy top --pid 12345                              # 实时 top
py-spy record -o flame.svg --pid 12345 --duration 30  # 火焰图
```

| 工具 | 维度 | 侵入性 | 场景 |
|------|------|:------:|------|
| **cProfile** | CPU（函数级） | 中 | 开发环境 |
| **py-spy** | CPU（采样） | 无 | 生产环境 |
| **line_profiler** | CPU（行级） | 中 | 精确热点 |
| **memory_profiler** | 内存（行级） | 高 | 内存泄漏 |
| **tracemalloc** | 内存（分配） | 低 | 快速排查 |

### 常见优化手段（优先级从高到低）

| 优先级 | 手段 | 示例 |
|:------:|------|------|
| 1 | 算法改进 | O(n²) → O(n log n) |
| 2 | 缓存 | `@lru_cache(maxsize=1024)` / Redis |
| 3 | 批量化 | `db.execute(insert(t), items)` 替代逐条 |
| 4 | 异步化 | `asyncio.gather(*tasks)` 并发 IO |
| 5 | 连接池 | `pool_size=10, max_overflow=20, pool_pre_ping=True` |
| 6 | C 扩展 | Cython / cffi（最后手段） |

---

<a id="s08"></a>

## 08 · 缓存设计

### 缓存策略对比

| 策略 | 读 | 写 | 一致性 | 适用 |
|------|----|----|:------:|------|
| **Cache-Aside** | 先缓存 → miss 查 DB → 写缓存 | 先写 DB → 删缓存 | 较好 | 通用（最常用） |
| **Read-Through** | 缓存层自动加载 | - | 好 | 读多写少 |
| **Write-Through** | - | 同时写缓存和 DB | 强 | 一致性要求高 |
| **Write-Behind** | - | 先写缓存，异步批量写 DB | 弱 | 写密集型 |

### 缓存三大问题

| 问题 | 描述 | 解决 |
|------|------|------|
| **穿透** | 查不存在的数据，每次打 DB | 缓存空值 + 布隆过滤器 |
| **击穿** | 热点 key 过期，瞬间打 DB | 互斥锁 SETNX + 不过期热点 |
| **雪崩** | 大量 key 同时过期 | 随机 TTL + 多级缓存 + 降级 |

```python
# Cache-Aside + 防穿透 + 防击穿 + 防雪崩
def get_product(pid: int) -> dict | None:
    key = f"product:{pid}"
    cached = r.get(key)
    if cached: return json.loads(cached) if cached != "null" else None

    lock_key = f"lock:{key}"
    if r.set(lock_key, 1, nx=True, ex=10):       # 互斥锁防击穿
        try:
            product = db.query(Product).get(pid)
            if product is None:
                r.setex(key, 60, "null")          # 缓存空值防穿透
            else:
                r.setex(key, 300 + random.randint(0, 60),  # 随机 TTL 防雪崩
                         json.dumps(product.to_dict()))
            return product.to_dict() if product else None
        finally: r.delete(lock_key)
    time.sleep(0.1); return get_product(pid)      # 等待重试
```

---

<a id="s09"></a>

## 09 · 系统设计实战

### 设计短链系统

```python
import hashlib, string

BASE62 = string.digits + string.ascii_letters
def base62_encode(num: int) -> str:
    result = []
    while num > 0: result.append(BASE62[num % 62]); num //= 62
    return "".join(reversed(result)) or BASE62[0]

def short_code(url: str) -> str:
    """MD5 前 16 hex → int → Base62 → 取前 7 位"""
    return base62_encode(int(hashlib.md5(url.encode()).hexdigest()[:16], 16))[:7]

# 存储：Redis（读缓存）+ MySQL（持久化），302 重定向，异步统计
```

### 设计限流器 API

```python
class RateLimitMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        key = f"rl:{request.client.host}"
        if not await redis.eval(TOKEN_BUCKET_LUA, 1, key, 10, 20, time.time()):
            raise HTTPException(429, headers={"Retry-After": "10"})
        return await call_next(request)
```

---

<a id="s10"></a>

## 10 · 知识地图

```
设计模式与系统设计
├── 设计模式 ──────────────────────────────────────────────
│   ├── 创建型：单例（4 种 + DCL）/ 工厂（dict mapping）     → 高级OOP与元编程
│   ├── 行为型：策略（函数式）/ 观察者（EventBus）           → Web框架深度
│   ├── 结构型：装饰器模式 vs @decorator / 代理
│   └── SOLID：SRP / OCP / LSP / ISP / DIP
├── Celery ────────────────────────────────────────────────
│   ├── 可靠性：acks_late / reject_on_lost / prefetch=1
│   ├── 工作流：chain / group / chord                      → 并发编程
│   └── 监控：Flower / Prometheus                          → 部署与运维
├── 微服务 ────────────────────────────────────────────────
│   ├── 通信：REST / gRPC / 消息队列                       → API设计与认证鉴权
│   └── 分布式事务：Saga / TCC / 最终一致                   → ORM与数据库交互
├── 限流熔断 ──────────────────────────────────────────────
│   ├── 令牌桶 / 滑动窗口（Redis + Lua）
│   └── 熔断器：Closed → Open → Half-Open
├── 性能调优 ──────────────────────────────────────────────
│   ├── Profiling：cProfile / py-spy / tracemalloc         → 并发编程
│   └── 优化：缓存 > 批量化 > 异步化 > C 扩展              → Python语言内核
├── 缓存设计：Cache-Aside / 穿透 / 击穿 / 雪崩             → 百万并发秒杀系统
└── 系统设计：短链系统 / 限流器 API                         → 系统设计
```

---

> **复习路径**：设计模式（代码可维护性）→ SOLID（设计原则）→ Celery（异步任务）→ 微服务（架构演进）→ 限流熔断（稳定性）→ 性能调优（生产实战）→ 系统设计（综合能力）。

---

[← 上一篇 · Python Web 服务部署与运维](Day09-部署与运维.md) · [本单元目录](../../CATALOG.md#unit-19) · [选择下一条路线 →](../../README.md)
