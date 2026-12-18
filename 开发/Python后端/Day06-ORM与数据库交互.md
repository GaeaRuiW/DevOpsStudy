# Python ORM 与数据库访问

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 06 课

> **学习目标**　如何发现并消除列表查询中的 N+1 次数据库访问？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景图](#s01)
- [02 · SQLAlchemy 架构（重点）](#s02)
- [03 · N+1 查询问题](#s03)
- [04 · Django ORM 深度](#s04)
- [05 · 连接池](#s05)
- [06 · 数据库迁移](#s06)
- [07 · 异步数据库](#s07)
- [08 · ORM 性能优化清单](#s08)
- [09 · ORM vs Raw SQL 的选型](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　[Python 线程、进程与 asyncio](Day04-并发编程.md)、[FastAPI、Django 与 Flask](Day05-Web框架深度.md)、[数据库原理](../数据库与中间件/Day01-索引与B+树.md)、[SQL优化](../数据库与中间件/Day05-慢查询优化.md)、[Python 迭代器、生成器与协程](Day03-迭代器生成器与协程.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph ECO ["Python 数据库交互生态"]
        direction TB
        RAW["Raw SQL<br/>psycopg2 / PyMySQL / sqlite3"]
        SA_CORE["SQLAlchemy Core<br/>SQL Expression Language"]
        SA_ORM["SQLAlchemy ORM<br/>Session / Model / relationship"]
        DJANGO["Django ORM<br/>QuerySet / Manager / Migration"]
        ASYNC["异步驱动<br/>asyncpg / databases<br/>SQLAlchemy 2.0 async"]
    end

    APP["Python 应用"] --> RAW
    APP --> SA_CORE
    SA_CORE --> SA_ORM
    APP --> DJANGO
    APP --> ASYNC

    RAW -->|"最快、最灵活"| DB["数据库"]
    SA_CORE -->|"SQL 表达式"| DB
    SA_ORM -->|"对象映射"| DB
    DJANGO -->|"全家桶"| DB
    ASYNC -->|"非阻塞 IO"| DB

    style RAW fill:#f8d7da,stroke:#c0392b,stroke-width:2px
    style SA_CORE fill:#d6eaf8,stroke:#2980b9
    style SA_ORM fill:#d5f5e3,stroke:#27ae60
    style DJANGO fill:#fdebd0,stroke:#e67e22
    style ASYNC fill:#e8daef,stroke:#8e44ad
    style DB fill:#fef9e7,stroke:#f39c12,stroke-width:2px
```

> **一句话**：80% CRUD 用 ORM 提效，20% 复杂查询/批量操作用 Raw SQL 兜底，异步场景用 SQLAlchemy 2.0 async 或 asyncpg。

---

<a id="s02"></a>

## 02 · SQLAlchemy 架构（重点）

### 双层架构：Core vs ORM

| 维度 | Core（SQL Expression Language） | ORM（Object Relational Mapper） |
|------|------|------|
| **抽象级别** | SQL 表达式对象 | Python 类 ↔ 表 |
| **核心概念** | Table, Column, select, insert | Model, Session, relationship |
| **使用场景** | 复杂查询、批量操作、ETL | 业务 CRUD、领域模型 |
| **性能** | 接近 Raw SQL | 有 identity map 开销 |
| **灵活度** | 高，直接操控 SQL 结构 | 中，抽象换便利 |

### 引擎与连接的分层

```mermaid
graph LR
    ENGINE["Engine<br/>create_engine()"] --> POOL["Connection Pool<br/>QueuePool"]
    POOL --> CONN["Connection<br/>DBAPI 连接"]
    CONN --> TXN["Transaction<br/>begin/commit/rollback"]
    ENGINE --> SESSION["Session<br/>ORM 工作单元"]
    SESSION --> CONN
    SESSION --> QUERY["Query<br/>查询构建器"]

    style ENGINE fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style POOL fill:#fdebd0,stroke:#e67e22
    style SESSION fill:#d5f5e3,stroke:#27ae60
    style TXN fill:#f8d7da,stroke:#c0392b
```

### Engine 参数详解

```python
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg2://user:pass@localhost:5432/mydb",
    echo=True,            # 打印 SQL（调试用，生产关闭）
    pool_size=5,          # 常驻连接数（默认 5）
    max_overflow=10,      # 溢出连接数（默认 10）
    pool_timeout=30,      # 等待连接超时（默认 30s）
    pool_recycle=3600,    # 连接回收时间（防 MySQL 8h 断开）
    pool_pre_ping=True,   # 借出前检测连接是否存活
)
# 总并发连接上限 = pool_size + max_overflow = 15
```

### Core：SQL Expression Language

```python
from sqlalchemy import MetaData, Table, Column, Integer, String, select, insert

metadata = MetaData()
users = Table("users", metadata,
    Column("id", Integer, primary_key=True),
    Column("name", String(50), nullable=False),
    Column("email", String(120), unique=True),
)
metadata.create_all(engine)

# INSERT
with engine.connect() as conn:
    conn.execute(insert(users).values(name="Alice", email="alice@example.com"))
    conn.commit()

# SELECT / UPDATE / DELETE
stmt = select(users).where(users.c.name == "Alice")
from sqlalchemy import update, delete
update(users).where(users.c.id == 1).values(name="Alice_v2")
delete(users).where(users.c.id == 1)
```

### ORM：Model 定义 + 关系映射

```python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, sessionmaker

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))
    email: Mapped[str] = mapped_column(String(120), unique=True)
    posts: Mapped[list["Post"]] = relationship(back_populates="author")  # 一对多

class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    author: Mapped["User"] = relationship(back_populates="posts")       # 多对一
```

### Session 生命周期

```
Session()  →  add(obj)  →  flush()  →  commit()  →  close()
   │           加入          生成 SQL     写入 DB     释放连接
   │         identity map   但不提交
   └── 出错 → rollback() → close()
```

```python
SessionLocal = sessionmaker(bind=engine)

# 方式 1：上下文管理器（推荐）
with SessionLocal() as session, session.begin():   # 自动 commit/rollback
    session.add(User(name="Bob", email="bob@example.com"))

# 方式 2：scoped_session（线程安全，Web 场景）
from sqlalchemy.orm import scoped_session
ScopedSession = scoped_session(SessionLocal)
# 每线程同一个 Session；请求结束调 ScopedSession.remove()
```

### CRUD 操作

```python
with SessionLocal() as session, session.begin():
    # Create
    user = User(name="Dave", email="dave@example.com")
    session.add(user); session.flush()  # 立即拿 ID

    # Read（2.0 风格）
    from sqlalchemy import select
    u = session.scalars(select(User).where(User.name == "Dave")).first()

    # Update —— dirty tracking 自动检测
    u.name = "Dave_v2"
    session.query(User).filter(User.id > 10).update({"name": "anon"})  # 批量

    # Delete
    session.delete(u)
    session.query(User).filter(User.id > 100).delete()  # 批量
```

---

<a id="s03"></a>

## 03 · N+1 查询问题

### 什么是 N+1

查父表 1 次拿 N 条 → 每条访问子表 1 次 → 共 **1+N** 次 SQL。N=1000 就是 1001 次！

```python
# 默认 lazy="select"：访问 relationship 时才发 SQL
with SessionLocal() as session:
    users = session.query(User).all()  # 1 次: SELECT * FROM users
    for user in users:
        print(user.posts)  # N 次: SELECT * FROM posts WHERE user_id = ?
# 100 个 user → 101 次 SQL！
```

### SQLAlchemy 解决方案

```python
from sqlalchemy.orm import joinedload, subqueryload, selectinload

# ① joinedload —— LEFT JOIN（适合一对一/多对一）
session.query(User).options(joinedload(User.posts)).all()
# SELECT ... FROM users LEFT JOIN posts ON ...

# ② subqueryload —— 子查询（适合一对多，避免笛卡尔积）
session.query(User).options(subqueryload(User.posts)).all()
# SELECT ... FROM users; SELECT ... FROM posts WHERE user_id IN (SELECT ...)

# ③ selectinload —— IN 查询（推荐！性能最优）
session.query(User).options(selectinload(User.posts)).all()
# SELECT ... FROM users; SELECT ... FROM posts WHERE user_id IN (1,2,3,...)

# ④ Model 默认策略
posts: Mapped[list["Post"]] = relationship(back_populates="author", lazy="selectin")
```

### Django ORM 解决方案

```python
# ① select_related —— JOIN（ForeignKey / OneToOne，正向关系）
books = Book.objects.select_related("author").all()

# ② prefetch_related —— 单独查询 + Python 合并（ManyToMany / 反向 FK）
authors = Author.objects.prefetch_related("book_set").all()

# ③ Prefetch 对象 —— 自定义预取 QuerySet
from django.db.models import Prefetch
authors = Author.objects.prefetch_related(
    Prefetch("book_set",
             queryset=Book.objects.filter(published=True).order_by("-pub_date"),
             to_attr="recent_books")
).all()
```

### 加载策略对比

| 策略 | SQL 次数 | 适用关系 | 优点 | 缺点 |
|------|---------|---------|------|------|
| **joinedload** / `select_related` | 1 | 一对一/多对一 | 一次 JOIN | 笛卡尔积膨胀 |
| **subqueryload** | 2 | 一对多 | 无笛卡尔积 | 子查询复杂 |
| **selectinload** / `prefetch_related` | 2 | 一对多/多对多 | IN 查询、性能最好 | IN 列表过长需分批 |
| **lazy="select"**（默认） | 1+N | 全部 | 延迟加载 | N+1 灾难 |

### 检测 N+1

```python
# SQLAlchemy: echo=True
engine = create_engine("sqlite:///test.db", echo=True)

# Django: Debug Toolbar + nplusone 库
INSTALLED_APPS += ["nplusone.ext.django"]
MIDDLEWARE.insert(0, "nplusone.ext.django.NPlusOneMiddleware")
NPLUSONE_RAISE = True  # 检测到 N+1 直接抛异常
```

---

<a id="s04"></a>

## 04 · Django ORM 深度

### QuerySet 惰性求值

```python
# 以下 3 行不产生 SQL！
qs = Book.objects.filter(published=True).exclude(price__lt=10).order_by("-pub_date")

# 触发 SQL 的操作：
list(qs)           # 迭代
qs[0]              # 索引 (LIMIT 1)
len(qs)            # COUNT
bool(qs)           # EXISTS
for book in qs:    # 迭代
    print(book)
```

### QuerySet 缓存

```python
qs = Book.objects.all()
for b in qs: pass   # 触发 SQL，结果缓存
for b in qs: pass   # 直接用缓存，不再查询

# 注意：切片不填充缓存
qs[0]   # 触发 SQL
qs[0]   # 又触发！—— 先 list() 再索引
```

### 按需加载字段

```python
Book.objects.values("id", "title")              # → 字典列表
Book.objects.values_list("title", flat=True)     # → ["Django实战", ...]
Book.objects.only("id", "title")                 # 延迟加载其他字段
Book.objects.defer("content")                    # 排除大文本字段
```

### 聚合与注解

```python
from django.db.models import Count, Avg, F, Q, Subquery, OuterRef

# aggregate —— 整个 QuerySet 的聚合，返回字典
Book.objects.aggregate(avg_price=Avg("price"), total=Count("id"))

# annotate —— 逐行注解
authors = Author.objects.annotate(
    book_count=Count("book"), avg_price=Avg("book__price"),
).filter(book_count__gte=3)

# F 表达式 —— SQL 层面字段运算
Book.objects.filter(sales__gt=F("stock"))
Book.objects.update(price=F("price") * 1.1)  # 涨价 10%

# Q 对象 —— 复杂逻辑
Book.objects.filter(Q(price__lt=20) | Q(published=True), ~Q(author__name="匿名"))

# 子查询
newest = Book.objects.filter(author=OuterRef("pk")).order_by("-pub_date").values("title")[:1]
Author.objects.annotate(latest_book=Subquery(newest))
```

### Raw SQL 与事务

```python
# Raw SQL
users = User.objects.raw("SELECT * FROM auth_user WHERE id > %s", [10])
from django.db import connection
with connection.cursor() as cursor:
    cursor.execute("SELECT COUNT(*) FROM auth_user")

# 事务：@transaction.atomic 装饰器 或 上下文管理器
from django.db import transaction

@transaction.atomic
def transfer(from_id, to_id, amount):
    sender = Account.objects.select_for_update().get(id=from_id)
    receiver = Account.objects.select_for_update().get(id=to_id)
    sender.balance -= amount; receiver.balance += amount
    sender.save(); receiver.save()
    # 支持 savepoint: transaction.savepoint() / savepoint_rollback(sid)
```

---

<a id="s05"></a>

## 05 · 连接池

### 为什么需要连接池

每次新建连接：TCP 握手 ~1ms + TLS ~5ms + 认证 ~5ms + 内存分配 ~10ms ≈ **20-50ms**。连接池预建连接，借出-归还复用。

### SQLAlchemy 连接池类型

| 池类型 | 说明 | 适用场景 |
|--------|------|---------|
| **QueuePool**（默认） | 固定大小 + 溢出 FIFO | 生产环境 |
| **NullPool** | 不池化，每次新建 | Serverless / Lambda |
| **StaticPool** | 全局单连接 | SQLite / 单线程测试 |

### 关键参数

```python
engine = create_engine(
    "mysql+pymysql://user:pass@host/db",
    pool_size=10,          # 常驻连接数
    max_overflow=20,       # 突发溢出连接
    pool_timeout=30,       # 等待超时
    pool_recycle=1800,     # 回收时间（< MySQL wait_timeout=28800）
    pool_pre_ping=True,    # 借出前 SELECT 1 检测
)
```

### 连接池生命周期

```mermaid
graph LR
    INIT["初始化<br/>创建 pool_size 个连接"] --> IDLE["空闲池"]
    IDLE -->|"checkout"| ACTIVE["借出使用"]
    ACTIVE -->|"checkin"| IDLE
    ACTIVE -->|"超过 pool_recycle"| DISCARD["销毁"]
    DISCARD --> NEW["新建连接"] --> IDLE
    IDLE -->|"pre_ping 失败"| DISCARD

    style INIT fill:#d6eaf8,stroke:#2980b9
    style IDLE fill:#d5f5e3,stroke:#27ae60
    style ACTIVE fill:#fdebd0,stroke:#e67e22
    style DISCARD fill:#f8d7da,stroke:#c0392b
```

### Django & asyncpg 连接池

```python
# Django — settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "CONN_MAX_AGE": 600,   # 默认 0=每次请求新建！设 600=10min 复用
    }
}
# 完整池化用 django-db-connection-pool
# ENGINE: "dj_db_conn_pool.backends.postgresql"

# asyncpg
pool = await asyncpg.create_pool(
    dsn="postgresql://user:pass@host/db",
    min_size=5, max_size=20,
    max_inactive_connection_lifetime=300,
)
async with pool.acquire() as conn:
    rows = await conn.fetch("SELECT * FROM users WHERE id = $1", 42)
```

### 生产调优

```
pool_size = 2 × CPU_cores + 1（IO 密集）
总连接上限: max_connections(DB) / 实例数 ≥ pool_size + max_overflow
举例: PG max_connections=200, 4 实例 → 每实例 pool_size=10, max_overflow=10 → 80 < 200 ✅

常见坑:
  - MySQL wait_timeout=28800 → pool_recycle 必须 < 28800
  - 不设 pool_pre_ping → 拿到死连接 → OperationalError
```

---

<a id="s06"></a>

## 06 · 数据库迁移

### Alembic（SQLAlchemy 配套）

```bash
alembic init migrations
# 配置 alembic.ini → sqlalchemy.url; env.py → target_metadata = Base.metadata
alembic revision --autogenerate -m "add user table"
alembic upgrade head       # 升级到最新
alembic downgrade -1       # 回退一步
```

```python
# 迁移脚本
def upgrade():
    op.create_table("users",
        sa.Column("id", sa.Integer, primary_key=True),
        sa.Column("name", sa.String(50), nullable=False),
    )
    op.create_index("ix_users_email", "users", ["email"])

def downgrade():
    op.drop_index("ix_users_email", "users")
    op.drop_table("users")
```

### Django Migrations

```bash
python manage.py makemigrations app_name   # 生成
python manage.py migrate                    # 执行
python manage.py sqlmigrate app_name 0001  # 查看 SQL
python manage.py showmigrations            # 查看状态
```

### 零停机迁移原则

```
✅ 加列: ADD COLUMN NULL → 部署新代码 → 回填数据 → 加约束
✅ 删列: 新代码不再读写 → 部署 → 下个版本 DROP COLUMN
✅ 大表加索引: CREATE INDEX CONCURRENTLY (PostgreSQL)
❌ 危险: MODIFY COLUMN（锁全表）/ DROP（老代码还在读）/ RENAME TABLE
```

### Alembic vs Django Migrations

| 维度 | Alembic | Django Migrations |
|------|---------|-------------------|
| **配套框架** | SQLAlchemy | Django |
| **自动生成** | `--autogenerate` | `makemigrations` |
| **版本管理** | 线性链表 | DAG（依赖图） |
| **并行分支** | 需手动 merge | 自动检测冲突 |
| **回退** | `downgrade -1` | `migrate app 0003` |

---

<a id="s07"></a>

## 07 · 异步数据库

### SQLAlchemy 2.0 async

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

# 注意驱动：asyncpg / aiosqlite
async_engine = create_async_engine("postgresql+asyncpg://user:pass@host/db",
                                    pool_size=10, max_overflow=20)
AsyncSessionLocal = async_sessionmaker(async_engine, expire_on_commit=False)

async def get_user(user_id: int) -> User | None:
    async with AsyncSessionLocal() as session:
        result = await session.execute(select(User).where(User.id == user_id))
        return result.scalar_one_or_none()
```

### asyncpg & Tortoise ORM

```python
# asyncpg —— PostgreSQL 原生异步，二进制协议，性能极高（比 psycopg2 快 2-3x）
conn = await asyncpg.connect("postgresql://user:pass@host/db")
rows = await conn.fetch("SELECT * FROM users WHERE id > $1", 10)

# Tortoise ORM —— 异步原生 ORM（类 Django 风格）
class User(models.Model):
    id = fields.IntField(pk=True)
    name = fields.CharField(max_length=50)
    class Meta:
        table = "users"

await Tortoise.init(db_url="asyncpg://...", modules={"models": ["__main__"]})
user = await User.create(name="Alice", email="alice@example.com")
```

### FastAPI + SQLAlchemy 2.0 async 完整示例

```python
from fastapi import FastAPI, Depends, HTTPException
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy import select

async_engine = create_async_engine("postgresql+asyncpg://...", pool_size=10, pool_pre_ping=True)
AsyncSessionLocal = async_sessionmaker(async_engine, expire_on_commit=False)

# 依赖注入：请求级 Session
async def get_session() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        yield session                         # 请求结束自动 close

app = FastAPI()

@app.get("/users/{user_id}")
async def read_user(user_id: int, session: AsyncSession = Depends(get_session)):
    result = await session.execute(select(User).where(User.id == user_id))
    user = result.scalar_one_or_none()
    if not user:
        raise HTTPException(404, "User not found")
    return {"id": user.id, "name": user.name}
```

---

<a id="s08"></a>

## 08 · ORM 性能优化清单

| 优化项 | 做法 | 效果 |
|--------|------|------|
| **避免 N+1** | `selectinload()` / `prefetch_related()` | SQL 从 N+1 降到 2 |
| **只查需要的字段** | `values()` / `only()` / `load_only()` | 减少传输和反序列化 |
| **批量写入** | `bulk_create()` / `session.add_all()` | 1 条 SQL 替代 N 条 |
| **批量更新** | `bulk_update()` / `query.update()` | 避免逐条 save() |
| **避免 count()** | 判断存在用 `exists()` | EXISTS 比 COUNT(*) 快 |
| **Keyset 分页** | `WHERE id > last_id LIMIT 20` | 避免 OFFSET 扫全表 |
| **索引优化** | `db_index=True` / 覆盖索引 | 全表扫描 → 索引查找 |
| **读写分离** | Django `DATABASE_ROUTERS` | 分担主库压力 |
| **连接池调优** | `pool_size` / `pool_pre_ping` | 避免连接风暴 |
| **Raw SQL 兜底** | 复杂报表、批量操作 | 绕过 ORM 开销 |

```python
# 批量操作
Book.objects.bulk_create([Book(title=f"Book {i}") for i in range(1000)], batch_size=500)

# Keyset 分页 vs OFFSET
session.query(Post).order_by(Post.id).offset(10000).limit(20)              # ❌ 越翻越慢
session.query(Post).filter(Post.id > last_seen_id).order_by(Post.id).limit(20)  # ✅ 恒定性能
```

---

<a id="s09"></a>

## 09 · ORM vs Raw SQL 的选型

### 各自优势

| ORM 优势 | Raw SQL 优势 |
|----------|-------------|
| 开发效率高，CRUD 一行代码 | 窗口函数、CTE、递归查询 |
| 可移植（换 DB 改连接串） | 极致性能，无对象创建开销 |
| 防 SQL 注入（参数化） | DB 特有功能（JSONB、tsvector） |
| 迁移管理（Alembic/Django） | 批量 COPY / LOAD DATA，快 10x+ |

### 混合使用（工程最优解）

```python
# 80% CRUD → ORM
user = session.get(User, 42)
user.name = "New Name"; session.commit()

# 20% 复杂查询 → Raw SQL（窗口函数 / CTE / 批量）
from sqlalchemy import text
result = session.execute(text("""
    WITH monthly AS (
        SELECT DATE_TRUNC('month', created_at) AS m, SUM(amount) AS total
        FROM orders WHERE created_at >= :start GROUP BY 1
    )
    SELECT m, total, total - LAG(total) OVER (ORDER BY m) AS growth
    FROM monthly ORDER BY m
"""), {"start": "2024-01-01"})
```

---

<a id="s10"></a>

## 10 · 知识地图

```
ORM 与数据库交互
├── SQLAlchemy 架构
│   ├── Core（SQL Expression Language）    → Table / Column / select / insert
│   ├── ORM（Object Relational Mapper）    → Model / Session / relationship
│   ├── Engine & 连接池                     → create_engine() 参数
│   └── Session 生命周期                    → add → flush → commit → close
├── N+1 查询问题
│   ├── 检测                                → echo=True / nplusone / Debug Toolbar
│   ├── SQLAlchemy 解决                     → selectinload / joinedload / subqueryload
│   └── Django 解决                         → select_related / prefetch_related
├── Django ORM 深度
│   ├── QuerySet 惰性求值                   → 链式不触发，迭代才执行
│   ├── 缓存机制                            → 首次求值后缓存
│   ├── 聚合与注解                          → aggregate / annotate / F / Q
│   ├── 事务管理                            → Web框架深度
│   └── Raw SQL                             → Manager.raw() / connection.cursor()
├── 连接池
│   ├── SQLAlchemy                          → QueuePool / pool_size / pool_recycle
│   ├── Django                              → CONN_MAX_AGE / django-db-connection-pool
│   ├── asyncpg                             → create_pool(min_size, max_size)
│   └── 调优公式                            → pool_size = 2 × CPU cores
├── 数据库迁移
│   ├── Alembic                             → revision --autogenerate / upgrade
│   ├── Django Migrations                   → makemigrations / migrate
│   └── 零停机原则                          → 先加列 → 部署 → 回填 → 加约束
├── 异步数据库
│   ├── SQLAlchemy 2.0 async                → create_async_engine / AsyncSession
│   ├── asyncpg                             → 原生异步、二进制协议
│   ├── Tortoise ORM                        → 异步原生 ORM
│   └── FastAPI 集成                        → Depends(get_session) 依赖注入
├── 性能优化
│   ├── 避免 N+1                            → N+1 查询
│   ├── 批量操作                            → bulk_create / executemany
│   ├── Keyset 分页                         → WHERE id > last_id
│   └── 读写分离                            → DATABASE_ROUTERS
├── ORM vs Raw SQL
│   ├── ORM 优势                            → 效率、安全、迁移
│   ├── Raw SQL 优势                        → 性能、灵活、DB 特性
│   └── 混合使用                            → 80% ORM + 20% Raw SQL
└── 关联
    ├── 并发编程                   → asyncio / 异步数据库驱动
    ├── Web框架深度                → WSGI/ASGI 中的 DB 交互
    ├── 数据库原理                       → 索引 / 事务隔离 / MVCC
    └── SQL优化                          → 执行计划 / 索引设计
```

---

[← 上一篇 · FastAPI、Django 与 Flask](Day05-Web框架深度.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · REST API、认证与授权 →](Day07-API设计与认证鉴权.md)
