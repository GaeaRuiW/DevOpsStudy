# pytest、Mock 与代码质量

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 08 课

> **学习目标**　如何隔离外部依赖并覆盖失败路径？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景图](#s01)
- [02 · 测试金字塔](#s02)
- [03 · pytest 核心](#s03)
- [04 · Mock 与 Patch](#s04)
- [05 · 测试异步代码](#s05)
- [06 · 测试覆盖率](#s06)
- [07 · 类型检查](#s07)
- [08 · 代码规范工具链](#s08)
- [09 · 测试最佳实践](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　[FastAPI、Django 与 Flask](Day05-Web框架深度.md) · [Python ORM 与数据库访问](Day06-ORM与数据库交互.md) · [REST API、认证与授权](Day07-API设计与认证鉴权.md) · [Python 线程、进程与 asyncio](Day04-并发编程.md) · [Python 装饰器、描述符与元类](Day02-高级OOP与元编程.md) · [CI/CD 流水线](../../DevOps/CICD/DAG流水线与质量门禁.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph QUALITY ["代码质量体系"]
        direction TB
        TEST["测试"] --> MOCK["Mock 隔离"]
        MOCK --> TYPE["类型检查"]
        TYPE --> LINT["代码规范"]
        LINT --> CICD["CI/CD 集成"]
    end

    TEST --> PYTEST["pytest"] & UNITTEST["unittest"]
    MOCK --> MOCK_OBJ["Mock/MagicMock"] & PATCH["patch"]
    TYPE --> MYPY["mypy<br/>静态分析"] & PYDANTIC["Pydantic<br/>运行时验证"]
    LINT --> RUFF["ruff<br/>超快 Linter"] & BLACK["black<br/>格式化"] & PRECOMMIT["pre-commit"]

    style QUALITY fill:#2c3e50,stroke:#1a252f,color:#fff
    style PYTEST fill:#3498db,stroke:#2980b9,color:#fff
    style MOCK_OBJ fill:#e74c3c,stroke:#c0392b,color:#fff
    style PATCH fill:#ec7063,stroke:#cb4335,color:#fff
    style MYPY fill:#9b59b6,stroke:#8e44ad,color:#fff
    style PYDANTIC fill:#af7ac5,stroke:#9b59b6,color:#fff
    style RUFF fill:#f39c12,stroke:#e67e22,color:#fff
    style BLACK fill:#27ae60,stroke:#1e8449,color:#fff
    style PRECOMMIT fill:#1abc9c,stroke:#16a085,color:#fff
    style CICD fill:#d35400,stroke:#a04000,color:#fff
```

---

<a id="s02"></a>

## 02 · 测试金字塔

### 三层模型与对比

| 维度 | 单元测试（70%） | 集成测试（20%） | E2E 测试（10%） |
|------|----------------|----------------|-----------------|
| **范围** | 单个函数/类 | 多模块 + 外部依赖 | 整个系统（UI → DB） |
| **速度** | 毫秒级 | 秒级 | 分钟级 |
| **维护成本** | 低 | 中 | 高（脆弱） |
| **Mock 程度** | 大量 Mock | 部分 Mock | 几乎不 Mock |
| **执行频率** | 每次提交 | 每次 PR | 发版前 |
| **工具** | pytest | pytest + testcontainers | Selenium / Playwright |

### 反模式

**冰淇淋模型**：E2E 过多 → 运行慢、反馈迟、维护难。**沙漏模型**：缺集成测试 → 单元通过但模块组合爆炸。

---

<a id="s03"></a>

## 03 · pytest 核心

### 测试发现与断言

```python
# 发现规则：test_*.py / *_test.py 文件，test_ 前缀函数，Test 前缀类（无 __init__）

# 断言：原生 assert，pytest 自动重写 AST 提供差异信息
def test_user():
    assert {"name": "Alice", "age": 30} == {"name": "Alice", "age": 25}
    # 失败时自动高亮：age: 30 != 25

# 异常断言
def test_division_by_zero():
    with pytest.raises(ZeroDivisionError, match=r"division by zero"):
        1 / 0
```

### 参数化测试

```python
@pytest.mark.parametrize("input_val, expected", [
    (1, 1), (2, 4), (3, 9), (-1, 1),
])
def test_square(input_val, expected):
    assert input_val ** 2 == expected

# 多参数笛卡尔积
@pytest.mark.parametrize("x", [1, 2])
@pytest.mark.parametrize("y", [10, 20])
def test_multiply(x, y):  # 生成 4 个用例
    assert x * y > 0
```

### Fixture 系统（核心！）

```python
# ---- 基础 + yield teardown ----
@pytest.fixture
def db_connection():
    conn = create_connection()  # setup
    yield conn                  # 交给测试
    conn.close()                # teardown

# ---- scope 层级 ----
@pytest.fixture(scope="session")  # function(默认) → class → module → session
def db_engine():
    """session scope：整个测试会话只创建一次，适合昂贵资源"""
    engine = create_engine("postgresql://...")
    yield engine
    engine.dispose()

# ---- fixture 依赖注入（形成 DAG） ----
@pytest.fixture
def db_session(db_connection):  # fixture 间互相依赖
    session = db_connection.create_session()
    yield session
    session.rollback()

# ---- autouse：自动应用 ----
@pytest.fixture(autouse=True)
def reset_env():
    original = os.environ.copy()
    yield
    os.environ.clear()
    os.environ.update(original)
```

**`conftest.py`**：放在测试目录下，pytest 自动加载，无需 import，实现跨文件共享 fixture。

| Fixture 特性 | 说明 | 要点 |
|-------------|------|---------|
| `scope` | 控制生命周期 | session 用于昂贵资源 |
| `yield` | setup + teardown | 替代 setUp/tearDown |
| `autouse` | 自动注入 | 用于环境重置 |
| `conftest.py` | 跨文件共享 | 不需要 import |
| 依赖注入 | fixture 间互相依赖 | pytest 拓扑排序执行 |

### 标记与插件

```python
@pytest.mark.skip(reason="尚未实现")
@pytest.mark.skipif(sys.platform == "win32", reason="仅 Linux")
@pytest.mark.xfail(reason="已知 Bug #123")
@pytest.mark.slow  # 自定义标记，需 pyproject.toml 注册
# 运行：pytest -m "not slow"
```

| 插件 | 功能 | 用法 |
|------|------|------|
| `pytest-cov` | 覆盖率 | `pytest --cov=src` |
| `pytest-asyncio` | 异步测试 | `@pytest.mark.asyncio` |
| `pytest-mock` | mock 封装 | `mocker` fixture |
| `pytest-xdist` | 并行执行 | `pytest -n auto` |

### 完整示例

```python
# tests/test_user_service.py
class TestUserService:
    @pytest.fixture
    def service(self, db_session):
        return UserService(db_session)

    def test_create_user(self, service):
        user = service.create_user(name="Alice", email="alice@example.com")
        assert user.id is not None
        assert user.name == "Alice"

    @pytest.mark.parametrize("email", ["", "invalid", "@no-user"])
    def test_invalid_emails(self, service, email):
        with pytest.raises(ValueError, match="Invalid email"):
            service.create_user(name="Test", email=email)
```

---

<a id="s04"></a>

## 04 · Mock 与 Patch

### Mock / MagicMock 基础

```python
from unittest.mock import Mock, MagicMock

mock_db = Mock()
mock_db.query.return_value = [{"id": 1, "name": "Alice"}]
result = mock_db.query("SELECT * FROM users")
mock_db.query.assert_called_once_with("SELECT * FROM users")

# side_effect：异常 / 依次返回 / 动态计算
mock_api = Mock()
mock_api.request.side_effect = ConnectionError("timeout")  # 抛异常
mock_api.request.side_effect = [200, 200, 503]              # 依次返回
mock_api.request.side_effect = lambda url: 200 if "health" in url else 404

# MagicMock 自动实现魔术方法（__len__, __getitem__, 上下文管理器）
magic = MagicMock()
magic.__len__.return_value = 42
assert len(magic) == 42  # Mock 做不到
```

### `patch` 三种用法

```python
# 装饰器
@patch("myapp.services.PaymentGateway.charge")
def test_order(mock_charge):
    mock_charge.return_value = {"status": "success"}
    ...

# 上下文管理器
with patch("myapp.services.PaymentGateway.charge") as mock_charge:
    mock_charge.return_value = {"status": "success"}
    ...  # with 块外自动恢复

# 手动 start/stop（需 finally 确保 stop）
patcher = patch("myapp.services.PaymentGateway.charge")
mock_charge = patcher.start()
try: ...
finally: patcher.stop()
```

### `where to patch` 原则

```python
# order_service.py
from payment_gateway import PaymentGateway  # import 时绑定引用

@patch("order_service.PaymentGateway")         # ✅ patch 使用处
def test_order(MockGW):
    MockGW.return_value.charge.return_value = "ok"
    assert OrderService().create() == "ok"

# @patch("payment_gateway.PaymentGateway")     # ❌ patch 定义处 → 不生效
```

> **口诀**：patch 在 **import 后的名字空间**（使用处），而非定义处。

### pytest-mock 与 AsyncMock

```python
# mocker fixture（自动恢复，API 更简洁）
def test_with_mocker(mocker):
    mock_charge = mocker.patch("order_service.PaymentGateway.charge")
    mock_charge.return_value = {"status": "success"}
    spy_log = mocker.spy(logging, "info")  # spy：监控真实调用

# AsyncMock (Python 3.8+)
async def test_async_service():
    mock_fetch = AsyncMock(return_value={"data": "ok"})
    result = await mock_fetch("https://api.example.com")
    mock_fetch.assert_awaited_once()
```

### Mock 实战

```python
# Mock 数据库查询
def test_get_user(mocker):
    mock_session = MagicMock()
    mock_session.query.return_value.filter_by.return_value.first.return_value = \
        User(id=1, name="Alice")
    assert UserService(mock_session).get_by_id(1).name == "Alice"

# Mock HTTP 请求
@patch("myapp.services.requests.get")
def test_fetch_weather(mock_get):
    mock_get.return_value = MagicMock(status_code=200,
        json=MagicMock(return_value={"temp": 25}))
    assert fetch_weather("Beijing")["temp"] == 25
```

---

<a id="s05"></a>

## 05 · 测试异步代码

### pytest-asyncio + FastAPI 测试

```python
# pyproject.toml: asyncio_mode = "auto" 全局启用

@pytest.mark.asyncio
async def test_async_add():
    assert await async_add(1, 2) == 3

# 异步 fixture
@pytest_asyncio.fixture
async def async_db():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with AsyncSession(engine) as session:
        yield session
    await engine.dispose()

# FastAPI 端点测试
@pytest_asyncio.fixture
async def client():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac

@pytest.mark.asyncio
async def test_create_user(client):
    resp = await client.post("/users/", json={"name": "Alice", "email": "a@example.com"})
    assert resp.status_code == 201
    assert resp.json()["name"] == "Alice"

# 依赖注入覆盖
app.dependency_overrides[get_db] = lambda: FakeDBSession()
```

---

<a id="s06"></a>

## 06 · 测试覆盖率

```bash
pytest --cov=src --cov-report=term-missing --cov-report=html tests/
pytest --cov=src --cov-fail-under=80 tests/   # CI 门禁
```

| 覆盖率 | 评价 | 说明 |
|--------|------|------|
| < 50% | 危险 | 大量逻辑未测试 |
| **80%+** | **推荐** | 平衡投入与收益 |
| 100% | 过度 | 投入产出比低，**不等于没 bug** |

```toml
# pyproject.toml
[tool.coverage.run]
source = ["src"]
branch = true             # 分支覆盖比行覆盖更严格
omit = ["*/migrations/*", "*/tests/*"]

[tool.coverage.report]
fail_under = 80
exclude_lines = ["pragma: no cover", "if TYPE_CHECKING:"]
```

---

<a id="s07"></a>

## 07 · 类型检查

### 类型注解与高级类型

```python
from typing import Optional, TypeVar, Generic, Protocol, Literal, TypedDict

def greet(name: str) -> str: ...
def find(uid: int) -> User | None: ...   # Python 3.10+ 语法糖

# 泛型
T = TypeVar("T")
class Repository(Generic[T]):
    def get_by_id(self, id: int) -> T | None: ...

# Protocol：结构化子类型（鸭子类型的类型化）
class Renderable(Protocol):
    def render(self) -> str: ...
# 不需要继承，只要有 render 方法就满足 Renderable

# Literal / TypedDict
def set_status(s: Literal["active", "banned"]) -> None: ...
class UserDict(TypedDict):
    name: str
    age: int
```

### mypy 配置

```toml
[tool.mypy]
python_version = "3.11"
strict = true                    # --disallow-untyped-defs / --warn-return-any 等
[[tool.mypy.overrides]]
module = "redis.*"
ignore_missing_imports = true    # 第三方库缺 stub 时忽略
```

### Pydantic v2：运行时验证

```python
from pydantic import BaseModel, Field, field_validator, model_validator

class CreateUserRequest(BaseModel):
    name: str = Field(..., min_length=1, max_length=50)
    email: str = Field(..., pattern=r"^[\w.-]+@[\w.-]+\.\w+$")
    age: int = Field(..., ge=0, le=150)

    @field_validator("name")
    @classmethod
    def strip_name(cls, v: str) -> str:
        if not v.strip(): raise ValueError("blank")
        return v.strip()

    @model_validator(mode="after")
    def check_admin(self) -> "CreateUserRequest":
        if self.role == "admin" and self.age < 18:
            raise ValueError("admin must be 18+")
        return self
```

**Pydantic v1 → v2 破坏性变更**：`@validator` → `@field_validator`、`.dict()` → `.model_dump()`、`class Config:` → `model_config = ConfigDict(...)`、核心引擎从纯 Python 改为 **Rust**（5-50x 性能提升）。

### mypy vs Pydantic

| 维度 | mypy | Pydantic |
|------|------|----------|
| **检查时机** | 编译时（静态分析） | 运行时（数据进入时） |
| **作用** | 代码逻辑类型一致性 | 外部数据验证 + 序列化 |
| **性能开销** | 零 | 有（创建实例时） |
| **能否替代** | 不能替代 Pydantic | 不能替代 mypy |
| **互补关系** | 检查**代码写得对** | 检查**数据传得对** |

---

<a id="s08"></a>

## 08 · 代码规范工具链

### Formatter + Linter

```bash
black src/              # 格式化（零配置风格）
ruff format src/        # black 兼容，Rust 实现，快 10-100x
ruff check --fix src/   # lint + 自动修复（替代 flake8+isort+pyupgrade）
pylint src/             # 深度检查（更慢但更严格）
```

| 维度 | ruff | pylint | flake8 |
|------|------|--------|--------|
| **速度** | ⚡ 极快（Rust） | 🐢 慢 | 🐌 中等 |
| **规则** | 700+（整合多工具） | 200+（深度） | 基础 + 插件 |
| **自动修复** | ✅ | 部分 | ❌ |
| **推荐** | **日常首选** | 严格审查 | 被 ruff 替代 |

### Pre-commit + 统一配置

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.13.0
    hooks:
      - id: mypy
```

```toml
# pyproject.toml — 一个文件管所有工具
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
markers = ["slow: 慢速测试", "integration: 集成测试"]

[tool.ruff]
line-length = 88
[tool.ruff.lint]
select = ["E", "W", "F", "I", "B", "UP", "SIM"]
```

---

<a id="s09"></a>

## 09 · 测试最佳实践

### AAA 模式与命名规范

```python
def test_create_user_with_valid_data_returns_user():
    # Arrange
    service = UserService(db_session)
    # Act
    user = service.create_user(name="Alice", email="a@example.com")
    # Assert
    assert user.id is not None and user.name == "Alice"

# 命名模式：test_功能_场景_预期结果
def test_login_with_wrong_password_returns_401(): ...
def test_calculate_discount_for_vip_applies_20_percent(): ...
```

### Factory Boy + 测试隔离

```python
class UserFactory(factory.Factory):
    class Meta:
        model = User
    name = factory.LazyFunction(fake.name)
    email = factory.LazyFunction(fake.email)

user = UserFactory()                  # 随机数据
users = UserFactory.create_batch(10)  # 批量生成
```

**隔离原则**：每个测试独立，不依赖执行顺序，不共享可变状态，用 fixture 每次创建新实例。

### 数据库测试策略

```python
# 策略一：事务回滚（推荐，速度快）
@pytest.fixture
def db_session(db_engine):
    conn = db_engine.connect()
    txn = conn.begin()
    session = Session(bind=conn)
    yield session
    session.close()
    txn.rollback()  # 回滚所有变更

# 策略二：Testcontainers（真实数据库容器）
@pytest.fixture(scope="session")
def pg_engine():
    with PostgresContainer("postgres:16") as pg:
        engine = create_engine(pg.get_connection_url())
        yield engine
```

---

<a id="s10"></a>

## 10 · 知识地图

```
测试与代码质量
├── 测试金字塔                       → 测试策略
│   ├── 单元测试（70%）              → 函数/类级别，大量 Mock
│   ├── 集成测试（20%）              → 多模块 + 真实依赖
│   ├── E2E 测试（10%）              → Selenium / Playwright
│   └── 反模式                       → 冰淇淋模型 / 沙漏模型
│
├── pytest 核心                      → pytest 文档
│   ├── 断言                         → 原生 assert / pytest.raises
│   ├── 参数化                       → @pytest.mark.parametrize
│   ├── Fixture 系统                 → scope / yield / conftest.py / autouse
│   ├── 标记系统                     → skip / xfail / 自定义标记
│   └── 插件                         → cov / asyncio / mock / xdist
│
├── Mock 与 Patch                    → unittest.mock
│   ├── Mock / MagicMock             → return_value / side_effect
│   ├── patch 三种用法               → 装饰器 / 上下文管理器 / start-stop
│   ├── where to patch               → 使用处而非定义处
│   └── AsyncMock                    → 异步函数 mock
│
├── 异步测试                         → 并发编程
│   ├── pytest-asyncio               → @pytest.mark.asyncio
│   └── FastAPI 测试                 → httpx.AsyncClient + ASGITransport
│
├── 覆盖率                           → CI/CD 流水线
│   ├── pytest-cov                   → --cov-fail-under=80
│   └── 行覆盖 vs 分支覆盖           → branch=true 更严格
│
├── 类型检查                         → 高级OOP与元编程
│   ├── mypy                         → 静态分析、编译期
│   ├── Pydantic v2                  → 运行时验证、Rust 引擎
│   └── 互补关系                     → 代码 vs 数据
│
├── 代码规范                         → 工程化实践
│   ├── ruff                         → 替代 flake8+isort，Rust 极快
│   ├── black                        → 不可配置格式化
│   └── pre-commit                   → Git Hook 自动检查
│
├── 最佳实践                         → 软件工程
│   ├── AAA / Given-When-Then        → 测试结构模式
│   ├── Factory Boy                  → 测试数据生成
│   └── 数据库测试                   → 事务回滚 / testcontainers
│
└── 关联
    ├── Web框架深度         → FastAPI 测试集成
    ├── 数据库与ORM         → 数据库测试策略
    ├── API设计与认证鉴权   → API 端点测试
    └── 并发编程            → asyncio 异步测试
```

---

[← 上一篇 · REST API、认证与授权](Day07-API设计与认证鉴权.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · Python Web 服务部署与运维 →](Day09-部署与运维.md)
