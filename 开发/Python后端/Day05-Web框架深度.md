# FastAPI、Django 与 Flask

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 05 课

> **学习目标**　比较三个框架接收请求、处理数据和返回响应的流程。

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景图](#s01)
- [02 · WSGI 与 ASGI 协议](#s02)
- [03 · Django 深度](#s03)
- [04 · Flask 深度](#s04)
- [05 · FastAPI 深度](#s05)
- [06 · 三大框架性能对比](#s06)
- [07 · 中间件设计模式](#s07)
- [08 · 项目结构最佳实践](#s08)
- [09 · 框架高级话题](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　[Python 线程、进程与 asyncio](Day04-并发编程.md)、[Python 迭代器、生成器与协程](Day03-迭代器生成器与协程.md)、[IO模型](../../DevOps/操作系统/IO模型.md)、[Python 对象模型与内存管理](Day01-Python语言内核.md)、[Python ORM 与数据库访问](Day06-ORM与数据库交互.md)、[Python 装饰器、描述符与元类](Day02-高级OOP与元编程.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph ECOSYSTEM ["Python Web 生态"]
        subgraph WSGI_STACK ["WSGI 栈"]
            DJANGO["Django<br/>全功能框架"]
            FLASK["Flask<br/>微框架"]
        end
        subgraph ASGI_STACK ["ASGI 栈"]
            FASTAPI["FastAPI<br/>现代异步框架"]
            STARLETTE["Starlette<br/>ASGI 工具集"]
            CHANNELS["Django Channels"]
        end
    end

    subgraph LAYERS ["核心组件层"]
        ORM["ORM 层<br/>Django ORM / SQLAlchemy"]
        TPL["模板层<br/>Jinja2 / Django Templates"]
        AUTH["认证层<br/>JWT / Session / OAuth"]
        SERIAL["序列化层<br/>Pydantic / DRF Serializer"]
    end

    NGINX["Nginx"] --> GUNICORN["Gunicorn"]
    NGINX --> UVICORN["Uvicorn"]
    GUNICORN --> DJANGO & FLASK
    UVICORN --> FASTAPI & CHANNELS
    FASTAPI --> STARLETTE
    DJANGO --> ORM & TPL & AUTH
    FLASK --> TPL & AUTH
    FASTAPI --> SERIAL & AUTH

    style DJANGO fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style FLASK fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style FASTAPI fill:#fdebd0,stroke:#e67e22,stroke-width:2px
    style STARLETTE fill:#fdebd0,stroke:#e67e22
    style CHANNELS fill:#d5f5e3,stroke:#27ae60
    style GUNICORN fill:#fadbd8,stroke:#e74c3c
    style UVICORN fill:#fadbd8,stroke:#e74c3c
    style NGINX fill:#e8daef,stroke:#8e44ad
    style ORM fill:#f9e79f,stroke:#f39c12
    style SERIAL fill:#f9e79f,stroke:#f39c12
```

> **一句话**：Django 全家桶适合全栈 Web；Flask 微框架灵活组装；FastAPI 基于 ASGI + Pydantic，是现代高性能 API 的首选。

---

<a id="s02"></a>

## 02 · WSGI 与 ASGI 协议

### WSGI（PEP 3333）—— 同步请求/响应模型

```python
def application(environ: dict, start_response):
    """environ: HTTP 请求信息 | start_response: 回调，发送状态码+响应头"""
    start_response("200 OK", [("Content-Type", "text/plain")])
    return [b"Hello, WSGI!"]
# 启动: gunicorn myapp:application -w 4
```

**关键限制**：一次调用 = 一个请求 → 一个响应，**无法处理 WebSocket 等长连接协议**。

### ASGI —— 异步事件驱动模型

```python
async def application(scope: dict, receive, send):
    """scope: 连接元信息 | receive/send: 双向异步消息通道"""
    if scope["type"] == "http":
        await send({"type": "http.response.start", "status": 200,
                     "headers": [(b"content-type", b"text/plain")]})
        await send({"type": "http.response.body", "body": b"Hello, ASGI!"})
    elif scope["type"] == "websocket":
        await send({"type": "websocket.accept"})
        msg = await receive()
        await send({"type": "websocket.send", "text": msg.get("text", "")})
```

### 两者关系：ASGI 是 WSGI 的异步超集

| 维度 | WSGI (PEP 3333) | ASGI |
|------|-----------------|------|
| **接口签名** | `def app(environ, start_response)` | `async def app(scope, receive, send)` |
| **并发模型** | 同步阻塞，一 worker 一请求 | 异步非阻塞，单进程数千并发 |
| **支持协议** | 仅 HTTP/1.1 请求-响应 | HTTP、WebSocket、Lifespan |
| **通信方式** | 返回 iterable | 双向消息传递 |
| **典型服务器** | Gunicorn、uWSGI | Uvicorn、Daphne、Hypercorn |
| **长连接** | ❌ 不支持 | ✅ 原生支持 |

### 请求完整链路

```mermaid
graph LR
    CLIENT["客户端"] --> NGINX["Nginx<br/>反向代理 / SSL"]
    NGINX --> GUNICORN["Gunicorn<br/>pre-fork worker"]
    NGINX --> UVICORN["Uvicorn<br/>uvloop"]
    GUNICORN --> WSGI_APP["Django / Flask"]
    UVICORN --> ASGI_APP["FastAPI / Starlette"]
    WSGI_APP & ASGI_APP --> DB["DB / Cache"]

    style NGINX fill:#e8daef,stroke:#8e44ad,stroke-width:2px
    style GUNICORN fill:#fadbd8,stroke:#e74c3c
    style UVICORN fill:#fadbd8,stroke:#e74c3c
    style WSGI_APP fill:#d5f5e3,stroke:#27ae60
    style ASGI_APP fill:#fdebd0,stroke:#e67e22
```

> **生产部署**：常用 `gunicorn -k uvicorn.workers.UvicornWorker` —— Gunicorn 管进程，Uvicorn 管异步。

---

<a id="s03"></a>

## 03 · Django 深度

### 请求生命周期

```
Request → Nginx → Gunicorn → WSGI Handler
  → Middleware chain (process_request)
  → URL Routing → Middleware (process_view) → View
  → Template / Serializer → Response
  → Middleware chain (process_response) → Client
```

### 中间件流水线（洋葱模型）

```mermaid
graph TB
    REQ["Request"] --> MW1["SecurityMiddleware →"]
    MW1 --> MW2["SessionMiddleware →"]
    MW2 --> MW3["AuthMiddleware →"]
    MW3 --> PV["process_view()"]
    PV --> VIEW["View"]
    VIEW --> PE{{"异常?"}}
    PE -->|"是"| EXC["process_exception()<br/>从下往上"]
    PE -->|"否"| R["Response"]
    EXC --> R
    R --> MW3R["← AuthMiddleware"]
    MW3R --> MW2R["← SessionMiddleware"]
    MW2R --> MW1R["← SecurityMiddleware"]
    MW1R --> CLIENT["Response"]

    style VIEW fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style EXC fill:#fadbd8,stroke:#e74c3c
```

**执行顺序**：`__call__` 请求阶段从上到下 → `process_view` 从上到下 → View → `process_exception` **从下到上** → `__call__` 响应阶段从下到上。

```python
class RequestTimingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        import time; start = time.perf_counter()
        response = self.get_response(request)          # 进入下一层
        response["X-Duration"] = f"{time.perf_counter() - start:.4f}s"
        return response

    def process_view(self, request, view_func, view_args, view_kwargs):
        """URL 匹配后、视图执行前。返回 None 继续，返回 HttpResponse 短路"""
        pass

    def process_exception(self, request, exception):
        """视图抛异常时调用，返回 None 让下一个中间件处理"""
        pass
```

### Django ORM 概览（详见 [Python ORM 与数据库访问](Day06-ORM与数据库交互.md)）

```
Model → Manager (objects) → QuerySet (惰性链式调用) → SQL
```

```python
qs = User.objects.filter(is_active=True).order_by("-date_joined")[:10]
# 此时无 SQL；list(qs) 时才触发
```

### Django REST Framework (DRF)

```python
# ─── serializers.py ───
class ArticleSerializer(serializers.ModelSerializer):
    author_name = serializers.CharField(source="author.username", read_only=True)
    class Meta:
        model = Article
        fields = ["id", "title", "content", "author", "author_name", "created_at"]
    def validate_title(self, value):
        if len(value) < 5: raise serializers.ValidationError("标题至少 5 字符")
        return value

# ─── views.py ───
class ArticleViewSet(viewsets.ModelViewSet):
    queryset = Article.objects.select_related("author")
    serializer_class = ArticleSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
    filter_backends = [DjangoFilterBackend, filters.SearchFilter]
    search_fields = ["title", "content"]

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)

    @action(detail=True, methods=["post"])
    def publish(self, request, pk=None):
        article = self.get_object()
        article.is_published = True; article.save()
        return Response({"status": "published"})

# ─── urls.py ───
router = DefaultRouter()
router.register("articles", ArticleViewSet)
# 自动生成 GET/POST /articles/, GET/PUT/PATCH/DELETE /articles/{pk}/
```

| DRF 组件 | 职责 |
|----------|------|
| **Serializer** | 序列化/反序列化 + 验证 |
| **ViewSet + Router** | 聚合 CRUD + 自动 URL |
| **Authentication** | 认证（Token/JWT/Session） |
| **Permission** | 权限（IsAuthenticated/IsAdminUser/自定义） |
| **Throttling** | 限流（AnonRate/UserRate） |
| **Pagination** | 分页（PageNumber/Cursor） |

### Django 信号 (Signals)

```python
@receiver(post_save, sender=Article)
def notify_on_publish(sender, instance, created, **kwargs):
    if not created and instance.is_published:
        send_notification.delay(instance.id)
# ⚠️ 陷阱：bulk_create/update 不触发信号；QuerySet.update() 不触发 pre/post_save
```

### Django Channels（ASGI 支持）

```python
class ChatConsumer(AsyncJsonWebsocketConsumer):
    async def connect(self):
        self.room = self.scope["url_route"]["kwargs"]["room"]
        await self.channel_layer.group_add(self.room, self.channel_name)
        await self.accept()
    async def receive_json(self, content):
        await self.channel_layer.group_send(
            self.room, {"type": "chat.message", "message": content["message"]})
```

---

<a id="s04"></a>

## 04 · Flask 深度

### 微框架哲学

核心只提供 **路由（Werkzeug）+ 请求/响应 + 模板（Jinja2）**，其余通过扩展实现。

### 上下文栈——线程隔离的核心

```mermaid
graph TB
    subgraph STACK ["Flask 上下文栈"]
        APP_CTX["Application Context<br/>current_app / g"]
        REQ_CTX["Request Context<br/>request / session"]
    end
    T1["Thread-1"] --> S1["LocalStack 副本 A"]
    T2["Thread-2"] --> S2["LocalStack 副本 B"]
    LP["LocalProxy"] -->|"__getattr__→栈顶"| STACK

    style APP_CTX fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style REQ_CTX fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style LP fill:#fdebd0,stroke:#e67e22,stroke-width:2px
```

```python
# 底层原理：LocalStack 基于 threading.local() / contextvars
_request_ctx_stack = LocalStack()
request = LocalProxy(lambda: _request_ctx_stack.top.request)
# 不同线程访问 request → 不同的 Request 实例 → 天然线程安全
```

| 上下文 | 绑定对象 | 生命周期 |
|--------|---------|---------|
| **Application Context** | `current_app`, `g` | 请求期间 |
| **Request Context** | `request`, `session` | 请求期间 |

### Blueprint 模块化

```python
auth_bp = Blueprint("auth", __name__, url_prefix="/auth")

@auth_bp.route("/login", methods=["POST"])
def login(): ...
```

### Application Factory 模式

```python
def create_app(config_name="development"):
    app = Flask(__name__)
    app.config.from_object(config[config_name])
    # 初始化扩展
    db.init_app(app); migrate.init_app(app, db); jwt.init_app(app)
    # 注册蓝图
    from app.blueprints.auth import auth_bp
    app.register_blueprint(auth_bp)
    return app

# extensions.py —— 扩展实例化（不绑定 app，避免循环导入）
db = SQLAlchemy(); migrate = Migrate(); jwt = JWTManager()
```

### Flask 扩展生态

| 扩展 | 功能 | 对标 Django |
|------|------|------------|
| Flask-SQLAlchemy | ORM | Django ORM |
| Flask-Migrate | 迁移 (Alembic) | Django Migrations |
| Flask-JWT-Extended | JWT 认证 | DRF TokenAuth |
| Flask-CORS | 跨域 | django-cors-headers |
| Flask-Limiter | 限流 | DRF Throttling |

---

<a id="s05"></a>

## 05 · FastAPI 深度

### 架构基础：Starlette（ASGI）+ Pydantic（验证）+ 类型注解（文档）

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="My API")

class Item(BaseModel):
    name: str
    price: float
    is_offer: bool = False

@app.post("/items/", response_model=Item)
async def create_item(item: Item):   # 自动验证请求体 + 生成文档
    return item
```

### 类型注解驱动

```python
from fastapi import Path, Query
from pydantic import Field
from enum import Enum

class SortOrder(str, Enum):
    asc = "asc"; desc = "desc"

class ItemCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    price: float = Field(..., gt=0, description="价格 > 0")
    model_config = {"from_attributes": True}   # Pydantic v2

@app.get("/items/{item_id}")
async def get_item(
    item_id: int = Path(..., ge=1),                       # 路径参数
    q: str | None = Query(None, max_length=50),           # 查询参数
    sort: SortOrder = Query(SortOrder.asc),               # 枚举参数
):  # → 全部自动生成 OpenAPI 文档
    return {"item_id": item_id, "q": q, "sort": sort}
```

### 依赖注入系统（核心亮点）

```python
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer

# ─── yield 依赖：自动管理资源生命周期 ───
async def get_db():
    db = AsyncSession(engine)
    try:
        yield db
    finally:
        await db.close()

# ─── 嵌套依赖：认证 → 取用户 ───
security = HTTPBearer()
async def get_current_user(
    cred = Depends(security), db = Depends(get_db),   # 嵌套！
):
    payload = decode_jwt(cred.credentials)
    if not payload: raise HTTPException(401, "Invalid token")
    return await db.get(User, payload["sub"])

# ─── 依赖工厂：角色检查 ───
def require_role(role: str):
    async def checker(user=Depends(get_current_user)):
        if user.role != role: raise HTTPException(403)
        return user
    return checker

@app.get("/admin/users")
async def list_users(admin=Depends(require_role("admin")), db=Depends(get_db)):
    return (await db.execute(select(User))).scalars().all()

# ─── 测试时覆盖依赖——无需改业务代码 ───
app.dependency_overrides[get_db] = override_get_db
```

**依赖解析链**：`list_users` → `require_role("admin")` → `get_current_user` → `HTTPBearer()` + `get_db()`。同一请求中相同依赖只执行一次。

### 中间件与生命周期

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.pool = await create_pool()   # startup
    yield
    await app.state.pool.close()           # shutdown

app = FastAPI(lifespan=lifespan)

@app.middleware("http")
async def timing(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    response.headers["X-Time"] = f"{time.perf_counter()-start:.4f}"
    return response
```

### 路由组织（APIRouter）

```python
# routers/items.py
router = APIRouter(prefix="/items", tags=["items"],
                   dependencies=[Depends(get_current_user)])
@router.get("/")
async def list_items(db=Depends(get_db)): ...

# main.py
app.include_router(items.router)
app.include_router(users.router, prefix="/api/v1")
```

### 后台任务 & OpenAPI

```python
@app.post("/register")
async def register(user: UserCreate, bg: BackgroundTasks):
    new = await create_user(user)
    bg.add_task(send_email, new.email, "Welcome!")   # 后台发送
    return {"id": new.id}
# 访问 /docs (Swagger UI) 或 /redoc 查看自动生成的完整 API 文档
```

---

<a id="s06"></a>

## 06 · 三大框架性能对比

### 基准测试参考（TechEmpower / 社区 benchmark）

| 框架 | JSON 序列化 (req/s) | 单表查询 (req/s) |
|------|:---:|:---:|
| **FastAPI (Uvicorn)** | ~50,000 | ~25,000 |
| **Flask (Gunicorn)** | ~15,000 | ~8,000 |
| **Django (Gunicorn)** | ~8,000 | ~5,000 |
| Starlette (Uvicorn) | ~70,000 | ~35,000 |

### 全方位对比

| 维度 | Django | Flask | FastAPI |
|------|--------|-------|---------|
| **哲学** | Batteries-included | 微框架，按需扩展 | 现代、类型安全 |
| **内置** | ORM/Admin/Auth/Template | 路由 + Jinja2 | 路由 + DI + 文档 |
| **ORM** | 内置 Django ORM | Flask-SQLAlchemy | SQLAlchemy/Tortoise |
| **异步** | 3.1+ 受限 async views | 2.0+ 有限 | 原生 async/await |
| **性能** | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **生态** | ⭐⭐⭐⭐⭐ 最成熟 | ⭐⭐⭐⭐ | ⭐⭐⭐ 快速增长 |
| **Admin** | ✅ 内置 | ❌ Flask-Admin | ❌ 第三方 |
| **API 文档** | DRF + drf-spectacular | Flask-RESTX | ✅ 内置 Swagger/ReDoc |
| **数据验证** | DRF Serializer | Marshmallow | Pydantic（最强） |
| **适用** | 全栈/Admin/CMS | 轻量 API/原型 | 高性能 API/微服务 |

### 选型决策矩阵

```
需要 Admin 后台？ ──────────→ Django + DRF
纯 API + 高并发？ ─────────→ FastAPI
WebSocket 实时通信？
  ├─ 全栈项目 ──────────────→ Django Channels
  └─ 纯 API ────────────────→ FastAPI
微服务 / Serverless？ ─────→ FastAPI（冷启动快）
团队熟悉度优先？ ──────────→ Flask / Django
```

---

<a id="s07"></a>

## 07 · 中间件设计模式

### 三框架中间件对比

| 特性 | Django | Flask | FastAPI |
|------|--------|-------|---------|
| **实现** | 类 `__call__` | `@before/after_request` | `@middleware("http")` / 类 |
| **模型** | 洋葱模型 | 钩子链 | 洋葱模型 |
| **异步** | 3.1+ 有限 | ❌ | ✅ 原生 |

### 请求日志中间件——三框架对比

```python
# ═══ Django ═══
class LogMiddleware:
    def __init__(self, get_response): self.get_response = get_response
    def __call__(self, request):
        start = time.perf_counter()
        response = self.get_response(request)
        logger.info(f"{request.method} {request.path} → {response.status_code} "
                     f"({time.perf_counter()-start:.3f}s)")
        return response

# ═══ Flask ═══
@app.before_request
def start_timer(): g.start = time.perf_counter()
@app.after_request
def log_req(response):
    logger.info(f"{request.method} {request.path} → {response.status_code} "
                f"({time.perf_counter()-g.start:.3f}s)")
    return response   # 必须返回 response

# ═══ FastAPI ═══
@app.middleware("http")
async def log_req(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    logger.info(f"{request.method} {request.url.path} → {response.status_code} "
                f"({time.perf_counter()-start:.3f}s)")
    return response
```

常见中间件场景：**CORS**（预检请求 + `Access-Control-*` 头）、**认证**（解析 Token → `request.user`）、**限流**（令牌桶/滑动窗口）、**异常处理**（统一 JSON 错误格式）。

---

<a id="s08"></a>

## 08 · 项目结构最佳实践

| 框架 | 组织方式 | 核心结构 |
|------|---------|---------|
| **Django** | app-based | `config/settings/` + `apps/{users,articles}/` + `common/` |
| **Flask** | Blueprint-based | `app/__init__.py (create_app)` + `blueprints/auth/` + `extensions.py` |
| **FastAPI** | Router-based | `app/main.py` + `routers/` + `schemas/` + `dependencies.py` |

**共同原则**：关注点分离（Model/Schema/Service/Router）、配置与代码分离（环境变量）、依赖注入（方便测试）、分层架构（Router → Service → Repository → Model）。

---

<a id="s09"></a>

## 09 · 框架高级话题

### Django async views（3.1+）

```python
async def weather_view(request):
    async with httpx.AsyncClient() as client:
        resp = await client.get("https://api.weather.com/current")
    return JsonResponse(resp.json())
# ⚠️ Django ORM 在 async view 中仍是同步的，需 sync_to_async 包装
```

### Flask 2.0+ async 支持

```python
@app.route("/data")
async def data():
    return jsonify(await fetch_external())
# ⚠️ 底层仍是 WSGI，async 通过 asyncio.run() 桥接，性能提升有限
```

### GraphQL 集成

| 框架 | 库 | 特点 |
|------|---|------|
| Django | Graphene-Django | 与 Django ORM 深度集成 |
| Flask | Graphene + Flask-GraphQL | 轻量 |
| FastAPI | Strawberry | 类型注解驱动，配合 Pydantic |

### 任务队列集成

```python
# Celery（三框架通用）
@celery_app.task
def process_image(image_id: int):
    thumbnail = resize(load_image(image_id), (200, 200))
    save_thumbnail(image_id, thumbnail)
process_image.delay(42)   # 异步发送到队列

# ARQ（asyncio 原生，适合 FastAPI）
async def send_notification(ctx, user_id: int, msg: str):
    await push_service.send(user_id, msg)
```

---

<a id="s10"></a>

## 10 · 知识地图

```
Web 框架深度
├── WSGI 与 ASGI 协议
│   ├── WSGI (PEP 3333)             → def app(environ, start_response)
│   ├── ASGI                         → async def app(scope, receive, send)
│   ├── 协议对比                     → 同步 vs 异步、HTTP vs WebSocket
│   └── 服务器链路                   → Nginx → Gunicorn/Uvicorn → App
├── Django 深度
│   ├── 请求生命周期                 → URL → Middleware → View → Response
│   ├── 中间件洋葱模型              → process_request/view/exception/response
│   ├── ORM 概览                     → ORM与数据库
│   ├── DRF                          → Serializer / ViewSet / Router / Auth
│   ├── 信号系统                     → pre_save / post_save（陷阱：bulk 不触发）
│   └── Channels                     → WebSocket Consumer
├── Flask 深度
│   ├── 微框架哲学                   → 路由 + 请求响应 + 模板
│   ├── 上下文栈                     → LocalStack + LocalProxy → 线程隔离
│   ├── Blueprint                    → 模块化组织
│   ├── Application Factory          → create_app() 工厂模式
│   └── 扩展生态                     → SQLAlchemy / Migrate / JWT / CORS
├── FastAPI 深度
│   ├── 架构基础                     → Starlette + Pydantic
│   ├── 类型注解驱动                 → 自动验证 + 文档生成
│   ├── 依赖注入                     → Depends / yield / 覆盖测试
│   ├── 中间件 & 生命周期            → lifespan / @middleware
│   ├── APIRouter                    → 模块化路由
│   └── 后台任务 + OpenAPI           → BackgroundTasks / /docs
├── 性能对比 & 选型
│   ├── 基准测试                     → FastAPI > Flask > Django
│   ├── 全方位对比表                 → 哲学 / 生态 / 性能 / 适用场景
│   └── 选型决策矩阵                 → Admin→Django / API→FastAPI
├── 中间件设计模式
│   ├── 三框架对比                   → 类 vs 钩子 vs 函数
│   └── 请求日志中间件               → Django / Flask / FastAPI 实现
├── 项目结构
│   ├── Django app-based             → config + apps + common
│   ├── Flask Blueprint-based        → create_app + blueprints
│   └── FastAPI Router-based         → routers + schemas + services
├── 高级话题
│   ├── Django async views           → 3.1+（ORM 仍同步）
│   ├── GraphQL                      → Graphene / Strawberry
│   └── 任务队列                     → Celery / ARQ
└── 关联
    ├── 并发编程            → asyncio / 事件循环
    ├── 迭代器生成器与协程  → async/await 基础
    ├── ORM与数据库         → ORM 详解 / SQL 优化
    ├── Python语言内核      → GIL / 描述器 / 元类
    └── IO模型                    → epoll / 非阻塞 IO
```

---

[← 上一篇 · Python 线程、进程与 asyncio](Day04-并发编程.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · Python ORM 与数据库访问 →](Day06-ORM与数据库交互.md)
