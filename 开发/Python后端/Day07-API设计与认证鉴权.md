# REST API、认证与授权

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 07 课

> **学习目标**　登录成功后，服务如何判断用户能否访问指定资源？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景图](#s01)
- [02 · RESTful API 设计](#s02)
- [03 · JWT 认证](#s03)
- [04 · OAuth2](#s04)
- [05 · Session vs Token 对比](#s05)
- [06 · CORS 跨域](#s06)
- [07 · API 安全](#s07)
- [08 · WebSocket](#s08)
- [09 · GraphQL 简介](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　[FastAPI、Django 与 Flask](Day05-Web框架深度.md) · [Python ORM 与数据库访问](Day06-ORM与数据库交互.md) · [Python 线程、进程与 asyncio](Day04-并发编程.md) · [网络协议基础](../../DevOps/网络/tcp.md) · [微服务架构](../Go后端/Day22-微服务通信与服务发现.md) · 安全与加密

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph API_SYSTEM ["API 体系"]
        direction TB
        PROTOCOL["协议与风格"]
        AUTH["认证与鉴权"]
        SECURITY["安全防护"]
    end

    subgraph PROTO_DETAIL ["协议层"]
        REST["REST<br/>资源 + HTTP 语义"]
        GRAPHQL["GraphQL<br/>按需查询"]
        GRPC["gRPC<br/>Protobuf + HTTP/2"]
        WS["WebSocket<br/>全双工"]
    end

    subgraph AUTH_DETAIL ["认证层"]
        SESSION["Session<br/>服务端状态"]
        JWT["JWT<br/>无状态 Token"]
        OAUTH2["OAuth2<br/>授权委托"]
        APIKEY["API Key<br/>服务间调用"]
    end

    subgraph SEC_DETAIL ["安全层"]
        CORS["CORS<br/>跨域资源共享"]
        CSRF["CSRF<br/>跨站请求伪造"]
        RATE["Rate Limit<br/>令牌桶 / 滑动窗口"]
        INPUT["输入验证<br/>Pydantic / DRF"]
    end

    API_SYSTEM --> PROTOCOL
    API_SYSTEM --> AUTH
    API_SYSTEM --> SECURITY

    PROTOCOL --> REST
    PROTOCOL --> GRAPHQL
    PROTOCOL --> GRPC
    PROTOCOL --> WS

    AUTH --> SESSION
    AUTH --> JWT
    AUTH --> OAUTH2
    AUTH --> APIKEY

    SECURITY --> CORS
    SECURITY --> CSRF
    SECURITY --> RATE
    SECURITY --> INPUT

    style API_SYSTEM fill:#2c3e50,stroke:#1a252f,color:#fff
    style REST fill:#3498db,stroke:#2980b9,color:#fff
    style GRAPHQL fill:#e74c3c,stroke:#c0392b,color:#fff
    style GRPC fill:#27ae60,stroke:#1e8449,color:#fff
    style WS fill:#f39c12,stroke:#e67e22,color:#fff
    style JWT fill:#9b59b6,stroke:#8e44ad,color:#fff
    style OAUTH2 fill:#1abc9c,stroke:#16a085,color:#fff
    style SESSION fill:#e67e22,stroke:#d35400,color:#fff
    style CORS fill:#d35400,stroke:#a04000,color:#fff
    style RATE fill:#2ecc71,stroke:#27ae60,color:#fff
```

---

<a id="s02"></a>

## 02 · RESTful API 设计

### REST 成熟度模型（Richardson Maturity Model）

| Level | 名称 | 特征 | 示例 |
|-------|------|------|------|
| **Level 0** | The Swamp of POX | 一个 URL，所有操作用 POST | `POST /api` body: `{action: "getUser"}` |
| **Level 1** | Resources | 引入资源概念，不同 URL | `POST /users/get`, `POST /orders/create` |
| **Level 2** | HTTP Verbs | 正确使用 HTTP 方法 + 状态码 | `GET /users/1`, `POST /users`, `DELETE /users/1` |
| **Level 3** | HATEOAS | 响应中包含超媒体链接 | 返回 `_links: {self, next, orders}` |

### 资源命名规范

```
✅ 正确示例：
GET    /users                     # 获取用户列表
GET    /users/{id}                # 获取单个用户
POST   /users                     # 创建用户
GET    /users/{id}/orders          # 获取用户的订单（嵌套资源）
GET    /users/{id}/orders/{oid}    # 获取用户的某个订单

❌ 错误示例：
GET    /getUsers                   # 动词命名
POST   /createUser                 # 动词命名
GET    /user/1                     # 单数形式
GET    /getUserOrders?userId=1     # RPC 风格
```

核心原则：**名词复数、层级嵌套不超过 2 层、避免动词**。

### HTTP 方法语义

| 方法 | 语义 | 幂等性 | 安全性 | 请求体 |
|------|------|:------:|:------:|:------:|
| **GET** | 查询资源 | ✅ | ✅ | ❌ |
| **POST** | 创建资源 | ❌ | ❌ | ✅ |
| **PUT** | 全量替换 | ✅ | ❌ | ✅ |
| **PATCH** | 部分更新 | ❌* | ❌ | ✅ |
| **DELETE** | 删除资源 | ✅ | ❌ | ❌ |

> *PATCH 是否幂等取决于实现：`{"name": "new"}` 是幂等的，`{"score": "+1"}` 不是。

### 状态码使用规范

```
2xx 成功：
  200 OK              → GET/PUT/PATCH 成功
  201 Created          → POST 创建成功，Location 头返回新资源 URI
  204 No Content       → DELETE 成功，无返回体

4xx 客户端错误：
  400 Bad Request      → 请求格式错误（JSON 解析失败等）
  401 Unauthorized     → 未认证（未登录 / Token 过期）
  403 Forbidden        → 已认证但无权限
  404 Not Found        → 资源不存在
  409 Conflict         → 资源冲突（重复创建等）
  422 Unprocessable    → 请求格式正确但语义错误（Pydantic 验证失败）
  429 Too Many Requests → 限流触发

5xx 服务端错误：
  500 Internal Server Error → 未处理的异常
  502 Bad Gateway           → 上游服务无响应
  503 Service Unavailable   → 服务不可用（维护/过载）
```

### 分页设计

| 方案 | 实现 | 优势 | 劣势 |
|------|------|------|------|
| **Offset/Limit** | `?offset=20&limit=10` | 简单、可跳页 | 大 offset 性能差、数据变动时翻页不一致 |
| **Cursor-based** | `?cursor=eyJpZCI6MTB9&limit=10` | 性能稳定、数据一致 | 不可跳页、实现略复杂 |

```python
# Cursor-based 分页原理（基于 id 排序）
# 客户端传入上一页最后一条的 id 作为 cursor
SELECT * FROM users
WHERE id > :cursor
ORDER BY id ASC
LIMIT :limit + 1;  -- 多取一条判断是否有下一页
```

### 过滤、排序、搜索

```
GET /users?status=active&role=admin     # 过滤
GET /users?sort=-created_at,name        # 排序（- 表示降序）
GET /users?search=john                  # 搜索
GET /users?fields=id,name,email         # 字段选择（稀疏字段集）
```

### 统一错误响应格式

```json
{
    "detail": "Validation failed",
    "code": "VALIDATION_ERROR",
    "errors": [
        {
            "field": "email",
            "message": "Invalid email format",
            "code": "INVALID_FORMAT"
        },
        {
            "field": "age",
            "message": "Must be >= 0",
            "code": "MIN_VALUE"
        }
    ]
}
```

### API 版本管理

| 方案 | 示例 | 优势 | 劣势 |
|------|------|------|------|
| **URL 路径** | `/api/v1/users` | 简单直观、易于路由 | URL 变化、缓存隔离 |
| **Header** | `Accept: application/vnd.api+json;version=1` | URL 不变、语义清晰 | 不直观、调试困难 |
| **Query** | `/api/users?version=1` | 简单、可选参数 | 污染查询参数 |

> **生产建议**：URL 路径方案最常用，简单且客户端友好。大版本用 URL（v1→v2），小版本用 Header。

### HATEOAS

```json
{
    "id": 1,
    "name": "John",
    "_links": {
        "self": {"href": "/users/1"},
        "orders": {"href": "/users/1/orders"},
        "update": {"href": "/users/1", "method": "PUT"}
    }
}
```

> 客户端不需要硬编码 URL，通过返回的链接发现可用操作。实际项目中使用较少，了解即可。

### FastAPI RESTful CRUD 完整示例

```python
from fastapi import FastAPI, HTTPException, Query, Depends
from pydantic import BaseModel, EmailStr
from typing import Optional
from enum import Enum

app = FastAPI()

# ---------- 模型定义 ----------
class UserStatus(str, Enum):
    active = "active"
    inactive = "inactive"

class UserCreate(BaseModel):
    name: str
    email: EmailStr
    status: UserStatus = UserStatus.active

class UserUpdate(BaseModel):
    name: Optional[str] = None
    email: Optional[EmailStr] = None
    status: Optional[UserStatus] = None

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    status: UserStatus

class ErrorResponse(BaseModel):
    detail: str
    code: str
    errors: list = []

# ---------- 统一错误处理 ----------
@app.exception_handler(HTTPException)
async def custom_http_handler(request, exc):
    from fastapi.responses import JSONResponse
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.detail, "code": f"HTTP_{exc.status_code}", "errors": []},
    )

# ---------- CRUD 路由 ----------
fake_db: dict[int, dict] = {}
next_id = 1

@app.get("/api/v1/users", response_model=list[UserResponse])
async def list_users(
    status: Optional[UserStatus] = None,
    search: Optional[str] = None,
    sort: str = Query("id", regex=r"^-?[a-z_]+$"),
    offset: int = Query(0, ge=0),
    limit: int = Query(20, ge=1, le=100),
):
    """列表查询：支持过滤、搜索、排序、分页"""
    users = list(fake_db.values())
    if status:
        users = [u for u in users if u["status"] == status]
    if search:
        users = [u for u in users if search.lower() in u["name"].lower()]
    # 排序
    desc = sort.startswith("-")
    key = sort.lstrip("-")
    users.sort(key=lambda u: u.get(key, ""), reverse=desc)
    return users[offset : offset + limit]

@app.post("/api/v1/users", response_model=UserResponse, status_code=201)
async def create_user(user: UserCreate):
    global next_id
    data = {"id": next_id, **user.model_dump()}
    fake_db[next_id] = data
    next_id += 1
    return data

@app.get("/api/v1/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    return fake_db[user_id]

@app.patch("/api/v1/users/{user_id}", response_model=UserResponse)
async def update_user(user_id: int, user: UserUpdate):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    update_data = user.model_dump(exclude_unset=True)
    fake_db[user_id].update(update_data)
    return fake_db[user_id]

@app.delete("/api/v1/users/{user_id}", status_code=204)
async def delete_user(user_id: int):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    del fake_db[user_id]
```

---

<a id="s03"></a>

## 03 · JWT 认证

### JWT 结构

JWT 由三段 Base64URL 编码的字符串以 `.` 连接：

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMSIsImV4cCI6MTcwMH0.SflKxwRJ...
|______ Header ______||_________ Payload _________||____ Signature ____|
```

```json
// Header
{"alg": "HS256", "typ": "JWT"}

// Payload（Claims）
{"sub": "user1", "exp": 1700000000, "iat": 1699999000, "jti": "abc-123"}

// Signature
HMACSHA256(base64url(header) + "." + base64url(payload), secret_key)
```

> **关键理解**：Payload 是 Base64URL 编码（不是加密），**任何人都能解码读取**。所以绝不能在 Payload 中存密码、手机号等敏感信息。

### JWT 认证流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    participant DB as 数据库

    C->>S: POST /auth/login {username, password}
    S->>DB: 校验用户凭证
    DB-->>S: 用户信息
    S->>S: 生成 access_token + refresh_token
    S-->>C: {access_token, refresh_token, token_type: "bearer"}

    Note over C: 后续请求携带 Token

    C->>S: GET /users<br/>Authorization: Bearer <access_token>
    S->>S: 验证签名 + 检查 exp
    S-->>C: 200 {users: [...]}

    Note over C: access_token 过期

    C->>S: GET /users<br/>Authorization: Bearer <expired_token>
    S-->>C: 401 Token expired

    style C fill:#3498db,stroke:#2980b9,color:#fff
    style S fill:#e74c3c,stroke:#c0392b,color:#fff
    style DB fill:#27ae60,stroke:#1e8449,color:#fff
```

### 签名算法对比

| 算法 | 类型 | 密钥 | 验证方 | 适用场景 |
|------|------|------|--------|----------|
| **HS256** | 对称加密 | 一个 secret_key | 签发方 = 验证方 | 单体应用、内部服务 |
| **RS256** | 非对称加密 | 私钥签名 + 公钥验证 | 签发方 ≠ 验证方 | 微服务、第三方验证 |

> 微服务架构中推荐 **RS256**：Auth Service 用私钥签发，各业务服务只需公钥即可验证，私钥不会扩散。

### Payload 标准字段（Registered Claims）

| 字段 | 全称 | 说明 |
|------|------|------|
| `iss` | Issuer | 签发者，如 `"auth.example.com"` |
| `sub` | Subject | 主题/用户标识，如 `"user:123"` |
| `exp` | Expiration | 过期时间（Unix 时间戳） |
| `iat` | Issued At | 签发时间 |
| `jti` | JWT ID | 唯一标识，用于吊销和防重放 |
| `aud` | Audience | 受众，限定哪些服务可以使用 |
| `nbf` | Not Before | 生效时间 |

### 双 Token 机制

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as Auth Server

    Note over C,S: access_token 过期后

    C->>S: POST /auth/refresh<br/>{refresh_token: "xxx"}
    S->>S: 验证 refresh_token 有效性<br/>（签名 + exp + 黑名单检查）
    S->>S: 生成新 access_token<br/>（可选：旋转 refresh_token）
    S-->>C: {access_token: "new_at",<br/>refresh_token: "new_rt"}

    Note over C: 使用新 access_token 继续请求

    style C fill:#3498db,stroke:#2980b9,color:#fff
    style S fill:#9b59b6,stroke:#8e44ad,color:#fff
```

| Token | 过期时间 | 存储位置 | 用途 |
|-------|----------|----------|------|
| **access_token** | 15-30 min | 内存 / localStorage | 携带在 `Authorization` 头访问 API |
| **refresh_token** | 7-30 days | HttpOnly Cookie / 安全存储 | 仅用于获取新的 access_token |

> **为什么不直接用长过期的 access_token？** 因为 access_token 每次请求都传输，暴露面大；而 refresh_token 只在刷新时传输一次，暴露面小。即使 access_token 泄露，攻击窗口也仅有 15-30 分钟。

### Token 吊销（黑名单机制）

JWT 是无状态的，服务端无法直接"作废"一个已签发的 Token。解决方案：

```python
import redis

r = redis.Redis()

def revoke_token(jti: str, exp: int):
    """将 jti 加入黑名单，TTL 设为 Token 剩余过期时间"""
    ttl = exp - int(time.time())
    if ttl > 0:
        r.setex(f"blacklist:{jti}", ttl, "1")

def is_token_revoked(jti: str) -> bool:
    return r.exists(f"blacklist:{jti}") > 0
```

> TTL = Token 剩余有效期，过期后自动清除，不会让 Redis 无限膨胀。

### 安全注意事项

| 陷阱 | 说明 | 解决方案 |
|------|------|----------|
| Payload 存敏感信息 | Base64URL 可逆，谁都能看 | 只存 user_id、role 等非敏感字段 |
| Token 存 localStorage | XSS 可偷走 | HttpOnly Cookie（防 XSS）+ SameSite（防 CSRF） |
| 未校验 `alg` 字段 | 攻击者改为 `"none"` 绕过签名 | 服务端固定算法，忽略 Header 中的 alg |
| Secret 太短 | 暴力破解 | ≥ 256 位随机密钥，生产用 RS256 |
| 未使用 HTTPS | 中间人截获 Token | 全链路 HTTPS |

### FastAPI + python-jose 完整实现

```python
from datetime import datetime, timedelta, timezone
from typing import Optional

from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt
from passlib.context import CryptContext
from pydantic import BaseModel

# ---------- 配置 ----------
SECRET_KEY = "your-256-bit-secret-key-keep-it-safe"  # 生产环境从环境变量读取
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7

app = FastAPI()
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")

# ---------- 模型 ----------
class Token(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"

class TokenPayload(BaseModel):
    sub: str
    exp: int
    token_type: str  # "access" | "refresh"

class UserInDB(BaseModel):
    username: str
    hashed_password: str
    role: str = "user"

# ---------- 模拟数据库 ----------
fake_users_db = {
    "admin": UserInDB(
        username="admin",
        hashed_password=pwd_context.hash("secret"),
        role="admin",
    )
}

# ---------- 工具函数 ----------
def create_token(data: dict, expires_delta: timedelta) -> str:
    payload = data.copy()
    payload["exp"] = datetime.now(timezone.utc) + expires_delta
    payload["iat"] = datetime.now(timezone.utc)
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def create_tokens(username: str) -> Token:
    access_token = create_token(
        {"sub": username, "token_type": "access"},
        timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES),
    )
    refresh_token = create_token(
        {"sub": username, "token_type": "refresh"},
        timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS),
    )
    return Token(access_token=access_token, refresh_token=refresh_token)

async def get_current_user(token: str = Depends(oauth2_scheme)) -> UserInDB:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Invalid or expired token",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        token_type: str = payload.get("token_type")
        if username is None or token_type != "access":
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    user = fake_users_db.get(username)
    if user is None:
        raise credentials_exception
    return user

# ---------- 路由 ----------
@app.post("/auth/login", response_model=Token)
async def login(form: OAuth2PasswordRequestForm = Depends()):
    user = fake_users_db.get(form.username)
    if not user or not pwd_context.verify(form.password, user.hashed_password):
        raise HTTPException(status_code=401, detail="Incorrect username or password")
    return create_tokens(form.username)

@app.post("/auth/refresh", response_model=Token)
async def refresh(refresh_token: str):
    try:
        payload = jwt.decode(refresh_token, SECRET_KEY, algorithms=[ALGORITHM])
        if payload.get("token_type") != "refresh":
            raise HTTPException(status_code=401, detail="Invalid token type")
        username = payload.get("sub")
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid refresh token")
    return create_tokens(username)

@app.get("/users/me")
async def read_me(current_user: UserInDB = Depends(get_current_user)):
    return {"username": current_user.username, "role": current_user.role}
```

---

<a id="s04"></a>

## 04 · OAuth2

### OAuth2 四个角色

| 角色 | 英文 | 说明 | 示例 |
|------|------|------|------|
| **资源所有者** | Resource Owner | 用户本人 | 你自己 |
| **客户端** | Client | 请求访问资源的应用 | 第三方 App |
| **授权服务器** | Authorization Server | 签发 Token | 微信开放平台 |
| **资源服务器** | Resource Server | 存放受保护资源 | 微信用户信息 API |

### 四种授权模式

| 模式 | 适用场景 | 安全性 | 是否需要后端 |
|------|----------|:------:|:----------:|
| **Authorization Code** | 服务端 Web 应用 | ⭐⭐⭐⭐⭐ | ✅ |
| **Authorization Code + PKCE** | SPA / 移动端 | ⭐⭐⭐⭐ | ❌ |
| **Client Credentials** | 服务间通信（M2M） | ⭐⭐⭐⭐ | ✅ |
| **Password**（已废弃） | 仅自有系统 | ⭐⭐ | ✅ |

### Authorization Code 流程

```mermaid
sequenceDiagram
    participant U as 用户浏览器
    participant C as 客户端后端
    participant AS as 授权服务器
    participant RS as 资源服务器

    U->>C: 点击"微信登录"
    C->>U: 302 重定向到授权服务器<br/>/authorize?response_type=code<br/>&client_id=xxx&redirect_uri=xxx<br/>&scope=openid profile&state=random

    U->>AS: 用户同意授权
    AS->>U: 302 重定向回 redirect_uri<br/>?code=AUTH_CODE&state=random

    U->>C: 携带 code 回调
    C->>AS: POST /token<br/>{grant_type=authorization_code,<br/>code=AUTH_CODE, client_id,<br/>client_secret, redirect_uri}
    AS-->>C: {access_token, refresh_token,<br/>id_token(OIDC), expires_in}

    C->>RS: GET /userinfo<br/>Authorization: Bearer access_token
    RS-->>C: {openid, nickname, avatar}

    style U fill:#3498db,stroke:#2980b9,color:#fff
    style C fill:#e74c3c,stroke:#c0392b,color:#fff
    style AS fill:#9b59b6,stroke:#8e44ad,color:#fff
    style RS fill:#27ae60,stroke:#1e8449,color:#fff
```

> **为什么需要两步（先 code 再 token）？** code 通过浏览器重定向传输（前端可见），但 code 只能用一次且有效期极短（通常 10 分钟）。真正的 access_token 是后端用 code + client_secret 从授权服务器换取的，**永远不经过浏览器**，防止 Token 在前端泄露。

**PKCE 扩展**（Proof Key for Code Exchange）：SPA / 移动端没有 client_secret，用 code_verifier + code_challenge 替代：

```python
import hashlib, base64, secrets

# 客户端生成
code_verifier = secrets.token_urlsafe(32)  # 随机字符串
code_challenge = base64.urlsafe_b64encode(
    hashlib.sha256(code_verifier.encode()).digest()
).rstrip(b"=").decode()

# 授权请求：发送 code_challenge
# Token 请求：发送 code_verifier（授权服务器验证 SHA256(verifier) == challenge）
```

### OpenID Connect (OIDC)

OIDC 是 OAuth2 的**身份层扩展**：

| | OAuth2 | OIDC |
|---|--------|------|
| **目的** | 授权（Authorization） | 认证（Authentication）+ 授权 |
| **返回** | access_token | access_token + **id_token** |
| **id_token** | 无 | JWT 格式，包含用户身份信息（sub, name, email） |
| **scope** | 自定义 | 标准化：`openid`, `profile`, `email` |

### FastAPI OAuth2 Password Flow 示例

```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# 简化示例，生产请使用 JWT（见第二章）
@app.post("/token")
async def login(form: OAuth2PasswordRequestForm = Depends()):
    # 校验用户名密码
    if form.username != "admin" or form.password != "secret":
        raise HTTPException(status_code=401, detail="Bad credentials")
    return {"access_token": "fake-token", "token_type": "bearer"}

@app.get("/protected")
async def protected(token: str = Depends(oauth2_scheme)):
    # FastAPI 自动从 Authorization: Bearer <token> 提取
    return {"token": token, "message": "You are authenticated"}
```

---

<a id="s05"></a>

## 05 · Session vs Token 对比

| 维度 | Session | JWT |
|------|---------|-----|
| **存储位置** | 服务端（内存/Redis） | 客户端（Header/Cookie） |
| **状态** | 有状态（Stateful） | 无状态（Stateless） |
| **可扩展性** | 需要共享 Session（Redis） | 天然支持分布式，无需共享 |
| **吊销能力** | ✅ 直接删除 Session | ❌ 需黑名单机制（Redis） |
| **跨域支持** | ❌ Cookie 同源限制 | ✅ Header 携带无限制 |
| **CSRF 风险** | ⚠️ Cookie 自动携带 | ✅ Header 手动携带，天然防 CSRF |
| **XSS 风险** | ✅ HttpOnly Cookie 防读取 | ⚠️ localStorage 可被 XSS 读取 |
| **带宽开销** | 小（仅 Session ID） | 大（整个 JWT 每次传输） |
| **典型框架** | Django、Flask（默认） | FastAPI、前后端分离 SPA |

> **选型建议**：传统 MVC（模板渲染）用 Session；前后端分离 / 微服务 / 移动端用 JWT；需要强吊销能力用 Session 或 JWT + Redis 黑名单。

---

<a id="s06"></a>

## 06 · CORS 跨域

### 同源策略

浏览器的**同源策略**（Same-Origin Policy）限制跨源 HTTP 请求。"同源"要求**协议 + 域名 + 端口**三者完全一致：

```
https://api.example.com:443/users  ← 基准
https://api.example.com:443/orders ← ✅ 同源（路径不同不影响）
http://api.example.com:443/users   ← ❌ 协议不同
https://web.example.com:443/users  ← ❌ 域名不同
https://api.example.com:8080/users ← ❌ 端口不同
```

### 预检请求（Preflight）

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器

    Note over B: 发送非简单请求前

    B->>S: OPTIONS /api/users<br/>Origin: https://web.example.com<br/>Access-Control-Request-Method: POST<br/>Access-Control-Request-Headers: Content-Type, Authorization
    S-->>B: 200 OK<br/>Access-Control-Allow-Origin: https://web.example.com<br/>Access-Control-Allow-Methods: GET, POST, PUT, DELETE<br/>Access-Control-Allow-Headers: Content-Type, Authorization<br/>Access-Control-Max-Age: 86400

    Note over B: 预检通过，发送真实请求

    B->>S: POST /api/users<br/>Origin: https://web.example.com<br/>Authorization: Bearer xxx<br/>Content-Type: application/json
    S-->>B: 201 Created<br/>Access-Control-Allow-Origin: https://web.example.com

    style B fill:#3498db,stroke:#2980b9,color:#fff
    style S fill:#e74c3c,stroke:#c0392b,color:#fff
```

### 简单请求 vs 预检请求

| 条件 | 简单请求（直接发送） | 预检请求（先 OPTIONS） |
|------|---------------------|----------------------|
| 方法 | GET / HEAD / POST | PUT / PATCH / DELETE 等 |
| Content-Type | text/plain, multipart/form-data, application/x-www-form-urlencoded | application/json 等 |
| 自定义 Header | 无 | Authorization 等 |

> 实际项目中，携带 `Authorization` 头 + `application/json` 的请求**几乎都会触发预检**。

### FastAPI CORS 配置

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://web.example.com",
        "https://admin.example.com",
    ],  # 生产环境不要用 ["*"]！
    allow_credentials=True,       # 允许携带 Cookie
    allow_methods=["*"],          # 允许所有 HTTP 方法
    allow_headers=["*"],          # 允许所有请求头
    max_age=86400,                # 预检缓存 24 小时
)
```

> **安全提醒**：`allow_origins=["*"]` + `allow_credentials=True` 是**互斥的**——浏览器会拒绝。生产必须指定具体域名。

---

<a id="s07"></a>

## 07 · API 安全

### CSRF 防护

CSRF（Cross-Site Request Forgery）利用浏览器自动携带 Cookie 的特性：

```
攻击者页面：
<img src="https://bank.com/transfer?to=hacker&amount=10000" />
← 浏览器自动携带 bank.com 的 Cookie，请求被信任
```

防护方案：
- **同步 Token 模式**：服务端生成 CSRF Token 嵌入表单，提交时校验
- **SameSite Cookie**：`Set-Cookie: session=xxx; SameSite=Strict`（推荐 `Lax`）
- **JWT 方案天然免疫**：Token 放在 Authorization Header 中手动携带，不会被浏览器自动附加

### 限流（Rate Limiting）

| 算法 | 原理 | 优势 | 劣势 |
|------|------|------|------|
| **令牌桶** | 桶中按速率放令牌，请求取令牌 | 允许突发流量 | 实现略复杂 |
| **滑动窗口** | 统计时间窗口内请求数 | 精确、平滑 | 内存较大 |
| **固定窗口** | 按固定时间段统计 | 简单 | 窗口边界突发 |
| **漏桶** | 请求入桶，匀速流出 | 流量平滑 | 不允许突发 |

### API Key 认证

```python
from fastapi import FastAPI, Security, HTTPException
from fastapi.security import APIKeyHeader

app = FastAPI()
api_key_header = APIKeyHeader(name="X-API-Key")

VALID_API_KEYS = {"service-a-key-xxx", "service-b-key-yyy"}

async def verify_api_key(api_key: str = Security(api_key_header)):
    if api_key not in VALID_API_KEYS:
        raise HTTPException(status_code=403, detail="Invalid API Key")
    return api_key

@app.get("/internal/data")
async def get_data(api_key: str = Security(verify_api_key)):
    return {"data": "internal resource", "authenticated_by": "api_key"}
```

### SQL 注入防护

```python
# ❌ 危险：字符串拼接
query = f"SELECT * FROM users WHERE name = '{user_input}'"
# 攻击者输入：' OR '1'='1

# ✅ 安全：参数化查询
cursor.execute("SELECT * FROM users WHERE name = %s", (user_input,))

# ✅ 安全：ORM（SQLAlchemy / Django ORM）自动参数化
User.query.filter(User.name == user_input).all()
```

### FastAPI 限流中间件（Redis + 滑动窗口）

```python
import time
import redis.asyncio as redis
from fastapi import FastAPI, Request, HTTPException

app = FastAPI()
redis_client = redis.Redis(host="localhost", port=6379, decode_responses=True)

RATE_LIMIT = 100       # 最大请求数
WINDOW_SIZE = 60       # 窗口大小（秒）

@app.middleware("http")
async def rate_limit_middleware(request: Request, call_next):
    # 以客户端 IP 作为限流 key
    client_ip = request.client.host
    key = f"rate_limit:{client_ip}"
    now = time.time()
    window_start = now - WINDOW_SIZE

    pipe = redis_client.pipeline()
    pipe.zremrangebyscore(key, 0, window_start)  # 清除窗口外的记录
    pipe.zadd(key, {str(now): now})              # 添加当前请求
    pipe.zcard(key)                               # 统计窗口内请求数
    pipe.expire(key, WINDOW_SIZE + 1)            # 设置 key 过期
    results = await pipe.execute()

    request_count = results[2]
    if request_count > RATE_LIMIT:
        raise HTTPException(
            status_code=429,
            detail="Too many requests",
            headers={"Retry-After": str(WINDOW_SIZE)},
        )

    response = await call_next(request)
    response.headers["X-RateLimit-Limit"] = str(RATE_LIMIT)
    response.headers["X-RateLimit-Remaining"] = str(max(0, RATE_LIMIT - request_count))
    return response
```

> **滑动窗口原理**：用 Redis Sorted Set，member 是请求时间戳，score 也是时间戳。每次请求先清除窗口外的记录，再统计剩余数量。精确度高，无固定窗口的边界突发问题。

---

<a id="s08"></a>

## 08 · WebSocket

### HTTP vs WebSocket

| 维度 | HTTP | WebSocket |
|------|------|-----------|
| **通信模式** | 请求-响应（半双工） | 全双工 |
| **连接** | 短连接（HTTP/1.1 Keep-Alive 复用） | 长连接（持久） |
| **发起方** | 客户端主动 | 双方随时发送 |
| **协议** | `http://` / `https://` | `ws://` / `wss://` |
| **头部开销** | 每次携带完整 Header | 握手后仅 2-14 字节帧头 |
| **适用场景** | CRUD、RESTful API | 实时聊天、推送、股票行情 |

### 握手过程

```
客户端请求：
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket              ← 请求升级协议
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZQ==
Sec-WebSocket-Version: 13

服务端响应：
HTTP/1.1 101 Switching Protocols  ← 101 表示协议切换成功
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

> 握手阶段使用 HTTP，完成后升级为 WebSocket 协议，后续通信不再走 HTTP。

### 心跳机制

```python
# WebSocket Ping/Pong 帧保活
# 服务端定期发送 Ping，客户端自动回复 Pong
# 如果连续 N 次未收到 Pong，判定连接断开

import asyncio

async def heartbeat(websocket, interval=30, timeout=10):
    while True:
        try:
            await asyncio.wait_for(
                websocket.ping(), timeout=timeout
            )
        except asyncio.TimeoutError:
            await websocket.close()
            break
        await asyncio.sleep(interval)
```

### WebSocket 认证

WebSocket 握手阶段是 HTTP 请求，可以在此阶段传递 Token：

```python
# 方案 1：Query 参数（简单但 Token 暴露在 URL 中）
ws://server.com/ws?token=xxx

# 方案 2：子协议（Sec-WebSocket-Protocol）
# 客户端发送 Token 作为子协议，服务端解析

# 方案 3：首条消息认证（推荐）
# 连接后第一条消息发送 {"type": "auth", "token": "xxx"}
# 服务端验证后才开始正式通信
```

### FastAPI WebSocket 聊天室示例

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from typing import Dict, Set

app = FastAPI()

class ConnectionManager:
    """管理 WebSocket 连接"""

    def __init__(self):
        self.rooms: Dict[str, Set[WebSocket]] = {}

    async def connect(self, room: str, websocket: WebSocket):
        await websocket.accept()
        if room not in self.rooms:
            self.rooms[room] = set()
        self.rooms[room].add(websocket)

    def disconnect(self, room: str, websocket: WebSocket):
        self.rooms.get(room, set()).discard(websocket)
        if room in self.rooms and not self.rooms[room]:
            del self.rooms[room]

    async def broadcast(self, room: str, message: str, sender: WebSocket):
        for ws in self.rooms.get(room, set()):
            if ws != sender:
                await ws.send_text(message)

manager = ConnectionManager()

@app.websocket("/ws/{room}/{username}")
async def websocket_endpoint(websocket: WebSocket, room: str, username: str):
    await manager.connect(room, websocket)
    await manager.broadcast(room, f"📢 {username} 加入了房间", websocket)
    try:
        while True:
            data = await websocket.receive_text()
            await manager.broadcast(room, f"{username}: {data}", websocket)
    except WebSocketDisconnect:
        manager.disconnect(room, websocket)
        await manager.broadcast(room, f"📢 {username} 离开了房间", websocket)
```

### 断线重连策略（客户端）

```javascript
// 指数退避重连（前端 JavaScript 示例）
class ReconnectingWebSocket {
    constructor(url) {
        this.url = url;
        this.retries = 0;
        this.maxRetries = 10;
        this.connect();
    }

    connect() {
        this.ws = new WebSocket(this.url);
        this.ws.onopen = () => { this.retries = 0; };
        this.ws.onclose = () => {
            if (this.retries < this.maxRetries) {
                const delay = Math.min(1000 * 2 ** this.retries, 30000);
                setTimeout(() => this.connect(), delay);
                this.retries++;
            }
        };
    }
}
```

---

<a id="s09"></a>

## 09 · GraphQL 简介

### 核心思想

传统 REST：**一个资源一个端点**，客户端可能需要多次请求 + 获得冗余字段。
GraphQL：**一个端点，客户端声明需要什么数据**，服务端精确返回。

```graphql
# 客户端查询：只要 name 和 orders 的 total
query {
    user(id: 1) {
        name
        orders {
            id
            total
        }
    }
}

# 服务端精确返回（无冗余字段）
{
    "data": {
        "user": {
            "name": "John",
            "orders": [
                {"id": 1, "total": 99.9},
                {"id": 2, "total": 49.9}
            ]
        }
    }
}
```

### Query / Mutation / Subscription

| 操作 | 用途 | 等价 REST |
|------|------|-----------|
| **Query** | 读取数据 | GET |
| **Mutation** | 修改数据 | POST / PUT / DELETE |
| **Subscription** | 实时推送 | WebSocket 推送 |

### Python 库对比

| 库 | 风格 | 适配框架 | 特点 |
|---|------|---------|------|
| **Graphene** | 类继承 | Django / Flask | 成熟、文档多、社区大 |
| **Strawberry** | 类型注解 / dataclass | FastAPI | 现代、类型安全、轻量 |
| **Ariadne** | Schema-first | 任意框架 | SDL 优先、灵活 |

```python
# Strawberry 示例（FastAPI 风格）
import strawberry
from fastapi import FastAPI
from strawberry.fastapi import GraphQLRouter

@strawberry.type
class User:
    id: int
    name: str
    email: str

@strawberry.type
class Query:
    @strawberry.field
    def user(self, id: int) -> User:
        return User(id=id, name="John", email="john@example.com")

schema = strawberry.Schema(query=Query)
app = FastAPI()
app.include_router(GraphQLRouter(schema), prefix="/graphql")
```

### GraphQL vs REST 选型

| 维度 | REST | GraphQL |
|------|------|---------|
| **数据形状固定** | ✅ 简单高效 | 过度设计 |
| **多层级关联查询** | 多次请求 / 嵌套 URL | ✅ 一次查询 |
| **移动端按需裁剪** | 接口多版本 | ✅ 字段自选 |
| **缓存** | ✅ HTTP 缓存原生支持 | 需额外方案（Apollo Cache） |
| **上传文件** | ✅ multipart | 需特殊处理 |
| **学习曲线** | ✅ 低 | 中等 |
| **监控/限流** | ✅ 按 URL 粒度 | 难（一个端点） |

> **选型结论**：简单 CRUD 后台用 **REST**；复杂关系查询 + 多端适配用 **GraphQL**；两者可以共存。

### N+1 问题与 DataLoader

```python
# N+1 问题：查询 10 个用户 → 1 次查 users + 10 次查 orders
# 解决方案：DataLoader 批量加载

from strawberry.dataloader import DataLoader

async def load_orders(user_ids: list[int]) -> list[list]:
    # 一次 SQL 查出所有用户的订单
    # SELECT * FROM orders WHERE user_id IN (1, 2, 3, ...)
    all_orders = await db.fetch_orders_by_user_ids(user_ids)
    # 按 user_id 分组返回
    return [
        [o for o in all_orders if o.user_id == uid]
        for uid in user_ids
    ]

order_loader = DataLoader(load_fn=load_orders)
```

---

<a id="s10"></a>

## 10 · 知识地图

```
API 设计与认证鉴权
├── RESTful API 设计               → REST 成熟度模型
│   ├── 资源命名                   → 名词复数、嵌套 ≤ 2 层
│   ├── HTTP 方法语义              → GET/POST/PUT/PATCH/DELETE
│   ├── 状态码规范                 → 2xx/4xx/5xx
│   ├── 分页                       → offset vs cursor-based
│   ├── 过滤/排序/搜索             → 查询参数规范
│   ├── 错误响应格式               → {detail, code, errors}
│   ├── 版本管理                   → URL 路径 / Header
│   └── HATEOAS                    → 超媒体驱动（了解）
│
├── JWT 认证                       → 认证与鉴权
│   ├── 结构                       → Header.Payload.Signature
│   ├── 签名算法                   → HS256(对称) vs RS256(非对称)
│   ├── 标准字段                   → iss/sub/exp/iat/jti
│   ├── 双 Token 机制              → access(短) + refresh(长)
│   ├── Token 吊销                 → Redis 黑名单 + TTL
│   └── 安全陷阱                   → Payload 可逆 / alg=none 攻击
│
├── OAuth2                         → OAuth2 协议
│   ├── 四个角色                   → Owner/Client/AuthServer/ResourceServer
│   ├── Authorization Code         → 最安全、两步换 Token
│   ├── PKCE                       → SPA/移动端无 secret 方案
│   ├── Client Credentials         → 服务间通信
│   ├── OIDC                       → 身份层扩展、id_token
│   └── Python 库                  → authlib / FastAPI OAuth2
│
├── Session vs Token               → Web 认证方案
│   ├── 有状态 vs 无状态
│   ├── 可扩展性 vs 吊销能力
│   └── Cookie vs Header
│
├── CORS 跨域                      → 浏览器安全策略
│   ├── 同源策略                   → 协议 + 域名 + 端口
│   ├── 预检请求                   → OPTIONS + Access-Control-*
│   ├── 简单 vs 预检判定           → 方法/Content-Type/自定义Header
│   └── FastAPI CORSMiddleware     → allow_origins 不用 *
│
├── API 安全                       → Web 安全
│   ├── CSRF 防护                  → SameSite Cookie / Token
│   ├── 限流                       → 令牌桶 / 滑动窗口 / Redis
│   ├── 输入验证                   → Pydantic / DRF Serializer
│   ├── SQL 注入                   → ORM 参数化查询
│   ├── XSS 防护                   → CSP / 输出转义
│   └── API Key                    → Header / 服务间调用
│
├── WebSocket                      → 实时通信
│   ├── 全双工 vs 请求-响应
│   ├── 握手                       → HTTP Upgrade → 101
│   ├── 心跳                       → Ping/Pong 帧
│   ├── 认证                       → 握手阶段 / 首条消息
│   ├── 断线重连                   → 指数退避
│   └── Python 实现                → FastAPI / Django Channels
│
├── GraphQL                        → GraphQL 入门
│   ├── Query/Mutation/Subscription
│   ├── N+1 问题                   → DataLoader 批量加载
│   ├── Python 库                  → Strawberry / Graphene
│   └── vs REST 选型               → 关系复杂度 / 多端适配
│
└── 关联
    ├── Web框架深度       → WSGI/ASGI 与框架选型
    ├── 数据库与ORM       → 数据持久化与查询优化
    ├── 并发编程          → asyncio 异步 API
    ├── 微服务架构              → 服务间认证与 API 网关
    └── 网络协议基础            → HTTP/HTTPS/TCP 底层
```

---

[← 上一篇 · Python ORM 与数据库访问](Day06-ORM与数据库交互.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · pytest、Mock 与代码质量 →](Day08-测试与代码质量.md)
