# Python Web 服务部署与运维

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 09 课

> **学习目标**　根据请求特征选择 WSGI 或 ASGI 的部署方式。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · 应用服务器](#s02)
- [03 · Python 打包与依赖管理](#s03)
- [04 · Docker 容器化](#s04)
- [05 · Kubernetes 部署](#s05)
- [06 · 优雅停机深度](#s06)
- [07 · 结构化日志](#s07)
- [08 · Prometheus 指标埋点](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Python 线程、进程与 asyncio](Day04-并发编程.md) · [FastAPI、Django 与 Flask](Day05-Web框架深度.md) · [Python ORM 与数据库访问](Day06-ORM与数据库交互.md) · [REST API、认证与授权](Day07-API设计与认证鉴权.md) · [Linux基础](../../DevOps/操作系统/进程线程协程.md) · [微服务架构](../Go后端/Day22-微服务通信与服务发现.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph LR
    subgraph BUILD ["构建"]
        CODE["源代码"] --> PKG["打包<br/>pip / Poetry / uv"]
        PKG --> IMAGE["Docker 镜像"]
    end
    subgraph SERVE ["服务"]
        IMAGE --> APP["应用服务器<br/>Gunicorn / Uvicorn"]
        APP --> PROXY["反向代理<br/>Nginx"]
    end
    subgraph ORCH ["编排"]
        PROXY --> K8S["K8s"]
        K8S --> HPA["HPA 扩缩"]
    end
    subgraph OBS ["可观测性"]
        LOG["日志<br/>structlog → Loki"]
        METRIC["指标<br/>Prometheus"]
        TRACE["链路<br/>OpenTelemetry"]
    end
    K8S --> LOG & METRIC & TRACE

    style CODE fill:#3498db,stroke:#2980b9,color:#fff
    style PKG fill:#2ecc71,stroke:#27ae60,color:#fff
    style IMAGE fill:#e67e22,stroke:#d35400,color:#fff
    style APP fill:#e74c3c,stroke:#c0392b,color:#fff
    style PROXY fill:#9b59b6,stroke:#8e44ad,color:#fff
    style K8S fill:#1abc9c,stroke:#16a085,color:#fff
    style LOG fill:#f39c12,stroke:#e67e22,color:#fff
    style METRIC fill:#f39c12,stroke:#e67e22,color:#fff
    style TRACE fill:#f39c12,stroke:#e67e22,color:#fff
```

---

<a id="s02"></a>

## 02 · 应用服务器

### Gunicorn（WSGI）—— 预 Fork 多进程模型

| Worker 类型 | 实现 | 适用场景 | 并发模型 |
|------------|------|---------|---------|
| `sync` | 同步阻塞 | CPU 密集 | 1 worker = 1 请求 |
| `gthread` | 线程池 | IO 密集 | 1 worker × N threads |
| `gevent` | greenlet | 高并发 IO | 1 worker × 数千协程 |
| `uvicorn.workers.UvicornWorker` | asyncio | ASGI 应用 | 1 worker × 事件循环 |

**关键参数**：`workers`=`2*CPU+1`、`timeout`=30、`max_requests`=2000（防内存泄漏）、`max_requests_jitter`=200（防雪崩）、`preload_app`=True（COW 省内存）。

```python
# gunicorn.conf.py
import multiprocessing

bind = "0.0.0.0:8000"
workers = 2 * multiprocessing.cpu_count() + 1
worker_class = "gthread"          # 或 "uvicorn.workers.UvicornWorker"
threads = 4
timeout = 30
graceful_timeout = 30
max_requests = 2000               # Worker 处理 N 请求后重启
max_requests_jitter = 200         # 随机抖动防止同时重启
preload_app = True
worker_tmp_dir = "/dev/shm"       # 心跳文件放内存盘
accesslog = "-"                   # stdout（容器化最佳实践）
errorlog = "-"
loglevel = "info"
```

**信号**：`SIGHUP`(reload) / `SIGTERM`(优雅停机, K8s 默认) / `SIGUSR2`(在线升级) / `SIGKILL`(强杀)。

### Uvicorn（ASGI）

基于 `uvloop`（libuv 绑定，比标准 asyncio 快 2-4x）+ `httptools`（Node.js HTTP 解析器绑定）。

```bash
# 开发
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
# 生产推荐：Gunicorn + UvicornWorker（Gunicorn 管进程，Uvicorn 处理请求）
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 4 --bind 0.0.0.0:8000
```

**为什么不单独用 Uvicorn？** 多进程管理简陋——没有 Worker 健康检查、没有 `max_requests`、没有成熟的信号处理。Gunicorn Master 提供进程监控 + 自动重启崩溃 Worker + 优雅停机。

### 应用服务器对比

| 特性 | Gunicorn | Uvicorn | Daphne | Hypercorn |
|------|----------|---------|--------|-----------|
| 协议 | WSGI | ASGI | ASGI | ASGI |
| HTTP/2 | ❌ | ❌ | ✅ | ✅ |
| WebSocket | 需插件 | ✅ 原生 | ✅ 原生 | ✅ 原生 |
| 进程管理 | ✅ 成熟 | ⚠️ 基础 | ⚠️ 基础 | ⚠️ 基础 |
| 典型搭配 | Django/Flask | FastAPI | Django Channels | Quart |

### 请求链路

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Nginx
    participant G as Gunicorn/Uvicorn
    participant A as Application
    C->>N: HTTPS 请求
    Note over N: SSL 终止 / 静态文件 / 限流
    N->>G: HTTP（proxy_pass）
    G->>A: WSGI/ASGI 调用
    A-->>G: 响应
    G-->>N: 响应
    N-->>C: HTTPS 响应
```

---

<a id="s03"></a>

## 03 · Python 打包与依赖管理

### 工具对比

| 工具 | 锁文件 | 虚拟环境 | 速度 | 推荐场景 |
|------|--------|---------|------|---------|
| `pip` + requirements.txt | ❌ | ❌ | 慢 | 简单脚本 |
| `pip-tools` | ✅ | ❌ | 慢 | 传统项目加锁 |
| `Poetry` | ✅ (`poetry.lock`) | ✅ | 中 | 中大型项目 |
| `uv` | ✅ (`uv.lock`) | ✅ | 🚀 极快 | **新项目首选** |

### 常用工具示例

```bash
# pip-tools：精确锁定
pip-compile requirements.in -o requirements.txt && pip-sync requirements.txt

# Poetry
poetry install && poetry add httpx
poetry export -f requirements.txt -o requirements.txt  # Docker 构建用

# uv（Rust 实现，比 pip 快 10-100x）
uv init myproject && uv add fastapi sqlalchemy uvicorn
uv lock && uv sync && uv run uvicorn app.main:app
```

### pyproject.toml（PEP 621）

```toml
[project]
name = "myproject"
version = "1.0.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.110",
    "sqlalchemy[asyncio]>=2.0",
    "uvicorn[standard]>=0.29",
]
[project.optional-dependencies]
dev = ["pytest>=8.0", "ruff>=0.4", "mypy>=1.10"]
```

---

<a id="s04"></a>

## 04 · Docker 容器化

### 基础镜像选择

| 镜像 | 大小 | C 库 | 推荐 |
|------|------|------|------|
| `python:3.12-slim` | ~150 MB | glibc | ✅ **生产首选** |
| `python:3.12-alpine` | ~50 MB | musl | ⚠️ C 扩展编译失败/行为异常 |
| `python:3.12` | ~1 GB | glibc | 开发调试用 |

**为什么不用 alpine？** musl 与 glibc 不兼容 → `numpy`/`grpcio` 编译失败；无预编译 wheel → 构建慢 10x；DNS 行为差异 → K8s 服务发现可能出问题。slim 已经够小，省的 100MB 不值得踩坑。

### 生产级 Dockerfile

```dockerfile
# ====== 构建阶段 ======
FROM python:3.12-slim AS builder
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev \
    && rm -rf /var/lib/apt/lists/*
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ====== 生产阶段 ======
FROM python:3.12-slim AS production
RUN apt-get update && apt-get install -y --no-install-recommends libpq5 curl \
    && rm -rf /var/lib/apt/lists/*
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
# 非 root 用户（安全最佳实践）
RUN groupadd -r app && useradd -r -g app -d /app app
WORKDIR /app
COPY --chown=app:app . .
USER app
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD curl -f http://localhost:8000/healthz || exit 1
EXPOSE 8000
CMD ["gunicorn", "app.main:app", "-k", "uvicorn.workers.UvicornWorker", \
     "-w", "4", "--bind", "0.0.0.0:8000", "--access-logfile", "-"]
```

**构建要点**：① 先 COPY requirements → pip install → 再 COPY 源码（利用层缓存）；② 多阶段：builder 装依赖（需 gcc），production 只拷贝虚拟环境；③ `.dockerignore` 排除 `__pycache__/`, `.venv/`, `.git/`。

### Docker Compose 开发环境

```yaml
version: "3.9"
services:
  app:
    build: .
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgresql+asyncpg://postgres:secret@db:5432/mydb
      REDIS_URL: redis://redis:6379/0
    depends_on:
      db: { condition: service_healthy }
    command: uvicorn app.main:app --reload --host 0.0.0.0
  db:
    image: postgres:16-alpine
    environment: { POSTGRES_DB: mydb, POSTGRES_PASSWORD: secret }
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
  redis:
    image: redis:7-alpine
  celery-worker:
    build: .
    command: celery -A app.celery_app worker -l info -c 4
    depends_on: [db, redis]
```

---

<a id="s05"></a>

## 05 · Kubernetes 部署

### Deployment + Service + Probe

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  template:
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: api
          image: myregistry/python-api:v1.2.3
          ports: [{ containerPort: 8000 }]
          resources:
            requests: { cpu: "200m", memory: "256Mi" }
            limits:   { cpu: "1000m", memory: "512Mi" }
          env:
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: app-secrets, key: database-url } }
          # ---- 三种探针 ----
          startupProbe:          # 启动宽限（Python 启动慢时必须配）
            httpGet: { path: /healthz, port: 8000 }
            periodSeconds: 5
            failureThreshold: 12   # 最多等 60s
          livenessProbe:         # 进程存活（不要检查外部依赖！）
            httpGet: { path: /healthz, port: 8000 }
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:        # 是否能接收流量（可检查 DB）
            httpGet: { path: /ready, port: 8000 }
            periodSeconds: 5
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 5"] }  # 等 Endpoints 传播
---
apiVersion: v1
kind: Service
metadata: { name: python-api }
spec:
  selector: { app: python-api }
  ports: [{ port: 80, targetPort: 8000 }]
```

### Probe 要点

| 探针 | 失败后果 | 实现建议 |
|------|---------|---------|
| `startupProbe` | 重启容器 | 加载模型/预热缓存时**必须配** |
| `livenessProbe` | 重启容器 | **只返回 200，不检查 DB** → 否则 DB 抖动导致全部重启（雪崩） |
| `readinessProbe` | 从 Service 摘除 | 检查 DB/Redis 连接 |

```python
# FastAPI 健康检查端点
from fastapi import FastAPI, status
from fastapi.responses import JSONResponse
from sqlalchemy import text

@app.get("/healthz")
async def liveness():
    return {"status": "alive"}          # 只检查进程存活

@app.get("/ready")
async def readiness():
    try:
        async with async_session() as s:
            await s.execute(text("SELECT 1"))
        return {"status": "ready"}
    except Exception as e:
        return JSONResponse(status_code=503, content={"error": str(e)})
```

### HPA 自动扩缩

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: python-api }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # 缩容冷却 5 分钟防震荡
    scaleUp:
      stabilizationWindowSeconds: 30
```

---

<a id="s06"></a>

## 06 · 优雅停机深度

### 全链路时序

```mermaid
sequenceDiagram
    participant K as K8s
    participant E as Endpoints
    participant P as Pod
    participant G as Gunicorn
    K->>P: SIGTERM
    K->>E: 更新 Endpoints（摘除 Pod）
    Note over E: 传播到 kube-proxy/Ingress（1-5s）
    rect rgb(255, 240, 230)
        Note over P: preStop: sleep 5（等传播）
    end
    G->>G: 停止 accept → 处理剩余请求 → Worker 退出
    P->>K: Pod 终止
    Note over K: 超时 → SIGKILL
```

**为什么 preStop sleep 5？** SIGTERM 和 Endpoints 更新**并行**发生。如果应用立刻退出但 Endpoints 还没传播 → 流量仍打进来 → **502**。

### Python 信号处理

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
import logging

logger = logging.getLogger(__name__)

@asynccontextmanager
async def lifespan(app: FastAPI):
    logger.info("Starting: init DB pool, Redis, load models...")
    yield
    logger.info("Shutting down: close DB pool, flush buffers...")

app = FastAPI(lifespan=lifespan)
```

```python
# 手动信号处理（底层场景）
import signal, asyncio

shutdown_event = asyncio.Event()

def handle_sigterm(signum, frame):
    shutdown_event.set()

signal.signal(signal.SIGTERM, handle_sigterm)

async def background_worker():
    while not shutdown_event.is_set():
        try:
            await asyncio.wait_for(shutdown_event.wait(), timeout=1.0)
        except asyncio.TimeoutError:
            await do_some_work()
    # 清理退出
```

---

<a id="s07"></a>

## 07 · 结构化日志

### 为什么结构化？

```text
# ❌ 非结构化 → 正则解析噩梦
2024-06-15 10:23:45 INFO User 12345 logged in from 192.168.1.1

# ✅ 结构化 JSON → ELK/Loki 直接索引
{"ts":"2024-06-15T10:23:45Z","level":"info","event":"user_login",
 "user_id":12345,"ip":"192.168.1.1","request_id":"abc-123"}
```

### Python logging 架构

```mermaid
graph LR
    CODE["logger.info()"] --> LOGGER["Logger<br/>层级过滤"]
    LOGGER --> HANDLER["Handler<br/>stdout / file"]
    HANDLER --> FMT["Formatter<br/>JSON / text"]
    style CODE fill:#3498db,stroke:#2980b9,color:#fff
    style LOGGER fill:#2ecc71,stroke:#27ae60,color:#fff
    style HANDLER fill:#e67e22,stroke:#d35400,color:#fff
    style FMT fill:#9b59b6,stroke:#8e44ad,color:#fff
```

### structlog + request_id 中间件

```python
# app/logging_config.py
import structlog, logging, sys

def setup_logging(json_format: bool = True):
    processors = [
        structlog.contextvars.merge_contextvars,
        structlog.stdlib.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.UnicodeDecoder(),
    ]
    renderer = (structlog.processors.JSONRenderer() if json_format
                else structlog.dev.ConsoleRenderer())
    structlog.configure(
        processors=[*processors, structlog.stdlib.ProcessorFormatter.wrap_for_formatter],
        logger_factory=structlog.stdlib.LoggerFactory(),
    )
    handler = logging.StreamHandler(sys.stdout)
    handler.setFormatter(structlog.stdlib.ProcessorFormatter(processor=renderer))
    logging.root.handlers = [handler]
    logging.root.setLevel("INFO")
```

```python
# app/middleware/logging.py — 自动注入 request_id
import uuid, time, structlog
from starlette.middleware.base import BaseHTTPMiddleware

logger = structlog.get_logger()

class RequestLoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(
            request_id=request_id, method=request.method, path=request.url.path,
        )
        start = time.perf_counter()
        response = await call_next(request)
        logger.info("request_completed",
                     status=response.status_code,
                     duration_ms=round((time.perf_counter() - start) * 1000, 2))
        response.headers["X-Request-ID"] = request_id
        return response
```

**最佳实践**：容器内日志**一律 stdout**（Twelve-Factor App 第 11 条）→ Promtail/Fluentd 统一采集 → Loki/ELK。

---

<a id="s08"></a>

## 08 · Prometheus 指标埋点

### 四种指标类型

| 类型 | 语义 | 示例 | 查询 |
|------|-----|------|------|
| **Counter** | 只增不减 | 请求总数 | `rate(counter[5m])` → QPS |
| **Gauge** | 可增可减 | 活跃连接数 | 直接取值 |
| **Histogram** | 值分布（分桶） | 请求延迟 | `histogram_quantile(0.95, ...)` |
| **Summary** | 客户端分位数 | 类似 Histogram | ⚠️ 不可跨实例聚合，不推荐 |

### FastAPI Prometheus 中间件

```python
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.responses import Response
import time

REQUEST_COUNT = Counter("http_requests_total", "Total requests",
                        ["method", "path", "status_code"])
REQUEST_DURATION = Histogram("http_request_duration_seconds", "Request duration",
                             ["method", "path"],
                             buckets=(.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10))
IN_PROGRESS = Gauge("http_requests_in_progress", "In-flight requests", ["method"])

class PrometheusMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        if request.url.path == "/metrics":
            return await call_next(request)
        method = request.method
        path = self._normalize(request.url.path)  # /users/123 → /users/{id}
        IN_PROGRESS.labels(method=method).inc()
        start = time.perf_counter()
        try:
            resp = await call_next(request)
            REQUEST_COUNT.labels(method, path, resp.status_code).inc()
            REQUEST_DURATION.labels(method, path).observe(time.perf_counter() - start)
            return resp
        except Exception:
            REQUEST_COUNT.labels(method, path, 500).inc()
            raise
        finally:
            IN_PROGRESS.labels(method=method).dec()

    @staticmethod
    def _normalize(path: str) -> str:
        return "/" + "/".join("{id}" if p.isdigit() else p
                             for p in path.strip("/").split("/"))

@app.get("/metrics")
async def metrics():
    return Response(content=generate_latest(), media_type="text/plain")
```

### 常用 PromQL

```promql
rate(http_requests_total[5m])                                          # QPS
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) # P95
sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))                                  # 错误率
```

---

<a id="s09"></a>

## 09 · 知识地图

```text
部署与运维
├── 应用服务器                     → WSGI/ASGI 协议
│   ├── Gunicorn                  → Master-Worker / sync / gthread / gevent
│   │   ├── 关键参数               → workers / timeout / max_requests
│   │   └── 信号处理               → SIGHUP / SIGTERM / SIGUSR2
│   ├── Uvicorn                   → uvloop + httptools
│   │   └── 生产部署               → Gunicorn + UvicornWorker
│   └── 对比                      → Gunicorn vs Uvicorn vs Daphne vs Hypercorn
│
├── 打包与依赖                     → Python 工程化
│   ├── pip / pip-tools / Poetry  → 传统 → 现代
│   ├── uv                       → Rust 极速，新项目首选
│   └── pyproject.toml            → PEP 621 标准
│
├── Docker 容器化                  → 容器技术
│   ├── 基础镜像                   → slim 首选 / alpine 慎用
│   ├── 多阶段构建                 → builder → production
│   └── Docker Compose            → 开发环境编排
│
├── Kubernetes                    → K8s 核心概念
│   ├── Deployment                → replicas / strategy / resources
│   ├── Probe 探针                 → startup / liveness / readiness
│   └── HPA                      → CPU / Memory 自动扩缩
│
├── 优雅停机                       → 高可用架构
│   ├── 全链路                    → SIGTERM → preStop → drain → 退出
│   └── Python 实现               → lifespan / signal handler
│
├── 结构化日志                     → 可观测性
│   ├── structlog                 → JSON + contextvars
│   └── request_id 追踪           → 中间件注入
│
├── Prometheus 指标                → 监控告警
│   ├── 四种类型                   → Counter / Gauge / Histogram / Summary
│   └── FastAPI 中间件             → RED 指标自动采集
│
└── 关联
    ├── 并发编程          → asyncio / 多进程
    ├── Web框架深度       → WSGI/ASGI 协议
    ├── ORM与数据库交互   → 连接池 / 健康检查
    └── API设计与认证鉴权 → 中间件 / 安全
```

---

[← 上一篇 · pytest、Mock 与代码质量](Day08-测试与代码质量.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · Python 设计模式与异步任务 →](Day10-设计模式与系统设计.md)
