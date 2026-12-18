# MCP 协议与服务端开发

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [24 Agent 工具与协作](../../CATALOG.md#unit-24) · 第 02 课

> **学习目标**　如何向客户端暴露工具、资源和提示模板？

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · MCP 是什么?](#s01)
- [02 · MCP 架构](#s02)
- [03 · 三大核心能力: Resources, Tools, Prompts](#s03)
- [04 · Client 端特性](#s04)
- [05 · Transport 传输层](#s05)
- [06 · JSON-RPC 2.0 协议格式](#s06)
- [07 · 能力协商机制 (Capability Negotiation)](#s07)
- [08 · 完整 MCP Server 开发实战](#s08)
- [09 · Claude Desktop 配置](#s09)
- [10 · MCP 生态全景](#s10)
- [11 · MCP vs Function Calling 对比](#s11)

</details>

<a id="s01"></a>

## 01 · MCP 是什么?

> **一句话定义**: MCP (Model Context Protocol) 是 Anthropic 于 2024 年 11 月
> 发布的 **开放协议**, 用于标准化 LLM 应用与外部数据源/工具之间的通信。

### 为什么需要 MCP?

在没有 MCP 之前, 每个 AI 应用要对接每个外部服务, 都需要写 **独立的集成代码**:

```
没有 MCP 的世界 (M×N 问题):

  AI 应用                        外部服务
  ┌──────────┐                  ┌──────────┐
  │ Claude   │──── 定制代码 ───>│ GitHub   │
  │          │──── 定制代码 ───>│ Slack    │
  │          │──── 定制代码 ───>│ Database │
  └──────────┘                  └──────────┘
  ┌──────────┐                  ┌──────────┐
  │ ChatGPT  │──── 定制代码 ───>│ GitHub   │
  │          │──── 定制代码 ───>│ Slack    │
  │          │──── 定制代码 ───>│ Database │
  └──────────┘                  └──────────┘
  ┌──────────┐                  ┌──────────┐
  │ 自研App  │──── 定制代码 ───>│ GitHub   │
  │          │──── 定制代码 ───>│ Slack    │
  │          │──── 定制代码 ───>│ Database │
  └──────────┘                  └──────────┘

  3 个应用 × 3 个服务 = 9 套集成代码  (M×N)
```

```
有了 MCP 的世界 (M+N 问题):

  AI 应用              MCP 协议             MCP Server
  ┌──────────┐                            ┌──────────────┐
  │ Claude   │◄────────────────────────►  │ GitHub Server│
  └──────────┘        ┌──────┐            └──────────────┘
  ┌──────────┐        │      │            ┌──────────────┐
  │ ChatGPT  │◄──────►│  MCP │◄──────────►│ Slack Server │
  └──────────┘        │      │            └──────────────┘
  ┌──────────┐        └──────┘            ┌──────────────┐
  │ 自研App  │◄────────────────────────►  │ DB Server    │
  └──────────┘                            └──────────────┘

  3 个应用 + 3 个服务 = 6 套代码  (M+N)
  任何应用都能对接任何 Server, 无需额外开发
```

> **核心价值**: 把 **M×N** 的集成问题降低为 **M+N**。

### USB-C 类比

```
┌─────────────────────────────────────────────────────────────┐
│                     USB-C 类比                              │
│                                                             │
│   以前:                                                    │
│   手机A ── 专用线A ── 充电器A                               │
│   手机B ── 专用线B ── 充电器B                               │
│   手机C ── 专用线C ── 充电器C                               │
│                                                             │
│   现在 (USB-C):                                            │
│   手机A ┐                    ┌ 充电器X                      │
│   手机B ┼── USB-C 标准接口 ──┼ 充电器Y                      │
│   手机C ┘                    └ 充电器Z                      │
│                                                             │
│   MCP 就是 AI 世界的 "USB-C"                                │
│   - AI 应用 = 设备                                          │
│   - MCP 协议 = USB-C 标准                                   │
│   - MCP Server = 各种外设/充电器                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

<a id="s02"></a>

## 02 · MCP 架构

### 三层架构: Host / Client / Server

```
┌─────────────────────────────────────────────────────────────┐
│                        HOST (宿主应用)                      │
│                     如: Claude Desktop                      │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                      LLM                             │   │
│  └──────────┬──────────────────────┬────────────────────┘   │
│             │                      │                        │
│  ┌──────────▼──────────┐ ┌────────▼─────────────┐          │
│  │   MCP Client A      │ │   MCP Client B       │          │
│  │   (1:1 对应 Server) │ │   (1:1 对应 Server)  │          │
│  └──────────┬──────────┘ └────────┬─────────────┘          │
│             │                      │                        │
└─────────────┼──────────────────────┼────────────────────────┘
              │ MCP 协议              │ MCP 协议
              │ (JSON-RPC)           │ (JSON-RPC)
              │                      │
   ┌──────────▼──────────┐ ┌────────▼─────────────┐
   │   MCP Server A      │ │   MCP Server B       │
   │   (如: 文件系统)    │ │   (如: GitHub)       │
   │                     │ │                       │
   │  ┌──────────────┐   │ │  ┌──────────────┐    │
   │  │ Resources    │   │ │  │ Tools        │    │
   │  │ Tools        │   │ │  │ Prompts      │    │
   │  │ Prompts      │   │ │  │ Resources    │    │
   │  └──────────────┘   │ │  └──────────────┘    │
   └─────────────────────┘ └───────────────────────┘
```

| 角色 | 职责 | 示例 |
|------|------|------|
| **Host** | 宿主应用, 管理 Client 生命周期 | Claude Desktop, VS Code, IDE |
| **Client** | 协议客户端, 与 Server 1:1 通信 | Host 内部创建, 每个 Server 一个 |
| **Server** | 提供能力 (工具/数据/模板) | 文件系统 Server, GitHub Server |

> **关键**: 一个 Host 可以连接多个 Server (通过多个 Client),
> 但每个 Client 只对应一个 Server。

---

<a id="s03"></a>

## 03 · 三大核心能力: Resources, Tools, Prompts

### Resources (资源 — 数据提供)

> Resources 是 Server 向 Client **暴露数据** 的方式,
> 类似 REST API 中的 GET 请求。

```
┌─────────────────────────────────────────┐
│              Resources                  │
│                                         │
│  特点:                                 │
│  - 由 应用程序/用户 控制 (非 LLM)      │
│  - 用 URI 标识: file:///path/to/file   │
│  - 类似于上下文注入 (给 LLM 提供信息)  │
│  - 可以是静态或动态                     │
│                                         │
│  示例:                                 │
│  - file:///logs/app.log                 │
│  - postgres://db/users/schema           │
│  - screen://screenshot                  │
│                                         │
└─────────────────────────────────────────┘
```

```python
# MCP Server 暴露 Resource 示例
from mcp.server import Server
from mcp.types import Resource, TextContent

server = Server("demo-server")

@server.list_resources()
async def list_resources():
    return [
        Resource(
            uri="config://app/settings",
            name="应用配置",
            description="当前应用的配置信息",
            mimeType="application/json",
        )
    ]

@server.read_resource()
async def read_resource(uri: str):
    if uri == "config://app/settings":
        return TextContent(
            text='{"debug": true, "version": "1.0.0", "max_connections": 100}'
        )
    raise ValueError(f"未知资源: {uri}")
```

### Tools (工具 — 操作执行)

> Tools 是 Server 暴露给 **LLM** 调用的可执行功能,
> 类似于 24.01 学的 Function Calling, 但通过 MCP 协议标准化。

```
┌─────────────────────────────────────────┐
│                Tools                    │
│                                         │
│  特点:                                 │
│  - 由 LLM 控制 (模型决定是否调用)      │
│  - 输入参数用 JSON Schema 定义          │
│  - 可以有副作用 (写数据库、发消息)      │
│  - 需要人工审批机制 (安全考量)          │
│                                         │
│  与 Resources 的区别:                  │
│  ┌───────────┬────────────┬───────────┐ │
│  │           │ Resources  │ Tools     │ │
│  │ 控制方    │ 应用/用户  │ LLM       │ │
│  │ 类比      │ GET 请求   │ POST 请求 │ │
│  │ 副作用    │ 无         │ 可能有    │ │
│  │ 用途      │ 提供上下文 │ 执行操作  │ │
│  └───────────┴────────────┴───────────┘ │
│                                         │
└─────────────────────────────────────────┘
```

```python
from mcp.server import Server
from mcp.types import Tool, TextContent
import json

server = Server("db-tools")

@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="query_database",
            description="执行 SQL 查询并返回结果 (只读, 不支持 INSERT/UPDATE/DELETE)",
            inputSchema={
                "type": "object",
                "properties": {
                    "sql": {
                        "type": "string",
                        "description": "SELECT SQL 查询语句"
                    },
                    "database": {
                        "type": "string",
                        "enum": ["users", "orders", "products"],
                        "description": "目标数据库名称"
                    }
                },
                "required": ["sql", "database"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "query_database":
        sql = arguments["sql"]
        database = arguments["database"]

        # 安全检查: 只允许 SELECT
        if not sql.strip().upper().startswith("SELECT"):
            return [TextContent(text="错误: 只允许 SELECT 查询")]

        result = await execute_query(database, sql)
        return [TextContent(text=json.dumps(result, ensure_ascii=False))]

    raise ValueError(f"未知工具: {name}")
```

> **Tool Annotations (2025-03-26+)**: MCP 工具现在支持行为标注:
> ```json
> {
>   "name": "delete_file",
>   "description": "删除指定文件",
>   "inputSchema": {...},
>   "annotations": {
>     "readOnly": false,
>     "destructive": true
>   }
> }
> ```
> `readOnly: true` 表示工具只读（可安全自动执行），`destructive: true` 表示工具有破坏性（需用户确认）。
> Client 可根据标注实现不同的审批策略。

### Prompts (提示模板)

> Prompts 是 Server 提供的 **可复用提示词模板**,
> 用户可以选择使用, 类似于预定义的工作流模板。

```python
from mcp.types import Prompt, PromptArgument, PromptMessage, TextContent

@server.list_prompts()
async def list_prompts():
    return [
        Prompt(
            name="sql_analyst",
            description="SQL 数据分析专家模板, 帮助用户分析数据库数据",
            arguments=[
                PromptArgument(
                    name="table_name",
                    description="要分析的表名",
                    required=True
                ),
                PromptArgument(
                    name="analysis_goal",
                    description="分析目标, 如 '找出销售额最高的产品'",
                    required=True
                )
            ]
        )
    ]

@server.get_prompt()
async def get_prompt(name: str, arguments: dict):
    if name == "sql_analyst":
        return [
            PromptMessage(
                role="system",
                content=TextContent(
                    text=f"你是一个 SQL 数据分析专家。\n"
                         f"目标表: {arguments['table_name']}\n"
                         f"分析目标: {arguments['analysis_goal']}\n"
                         f"请先查询表结构, 再编写分析 SQL。"
                )
            )
        ]
```

### 三大能力总结对比

```
┌────────────────────────────────────────────────────────────┐
│            Resources vs Tools vs Prompts                   │
│                                                            │
│  ┌────────────┬──────────────┬────────────┬─────────────┐  │
│  │            │ Resources    │ Tools      │ Prompts     │  │
│  ├────────────┼──────────────┼────────────┼─────────────┤  │
│  │ 控制方     │ 应用/用户    │ LLM        │ 用户        │  │
│  │ 类比       │ 读文件       │ 调函数     │ 选模板      │  │
│  │ 方向       │ Server→Client│ Client→Srv │ Server→Clnt │  │
│  │ 副作用     │ 无           │ 可能有     │ 无          │  │
│  │ 典型用途   │ 提供上下文   │ 执行操作   │ 引导对话    │  │
│  │ 对标       │ GET API      │ POST API   │ API模板     │  │
│  └────────────┴──────────────┴────────────┴─────────────┘  │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

<a id="s04"></a>

## 04 · Client 端特性

### Sampling (采样请求)

> Server 可以 **反向** 请求 Client 的 LLM 进行推理。
> 这是 MCP 的独特设计, 使 Server 不需要自己集成 LLM。

```
正常流程:   Client ──(调工具)──> Server
Sampling:   Server ──(请帮我调LLM)──> Client ──(调LLM)──> 返回结果给 Server

应用场景:
  - Server 需要 LLM 帮忙理解/总结数据
  - Server 实现 Agentic 行为但自身没有 LLM
  - 嵌套 Agent 模式
```

### Roots (根目录)

> Client 告知 Server 可以访问的文件系统范围, 相当于权限边界。

```python
# Client 声明 Roots
roots = [
    {"uri": "file:///home/user/project", "name": "项目目录"},
    {"uri": "file:///home/user/data", "name": "数据目录"},
]
# Server 只能访问这些目录下的文件
```

### Elicitation (信息引出)

> Server 在执行过程中, 可以向用户 **请求补充信息**。

```
Server: "请确认是否要删除这 50 条记录? [y/n]"
Client: (弹出对话框, 用户确认)
User:   "y"
Server: (继续执行删除)
```

---

<a id="s05"></a>

## 05 · Transport 传输层

### 两种传输方式对比

```
┌──────────────────────────────────────────────────────────┐
│             Transport 对比                                │
│                                                          │
│  ┌─────────────────────┬─────────────────────────────┐   │
│  │      stdio          │      HTTP + SSE             │   │
│  ├─────────────────────┼─────────────────────────────┤   │
│  │ 本地进程通信        │ 网络通信                    │   │
│  │ Server 作为子进程   │ Server 独立部署             │   │
│  │ stdin/stdout 传输   │ HTTP POST + SSE 流          │   │
│  │ 延迟低              │ 延迟较高                    │   │
│  │ 无需网络            │ 需要网络                    │   │
│  │ 适合本地工具        │ 适合远程服务                │   │
│  │ 安全性高 (本地)     │ 需要认证鉴权               │   │
│  │                     │                             │   │
│  │ 例: 本地文件系统    │ 例: 云端数据库              │   │
│  │     本地 Git 操作   │     SaaS API 代理           │   │
│  └─────────────────────┴─────────────────────────────┘   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### stdio 模式通信流程

```
Host 进程
  │
  ├── 启动子进程: python my_mcp_server.py
  │
  │   ┌──────────────────────────────────┐
  │   │        MCP Server 子进程         │
  │   │                                  │
  │   │  stdin  ◄────── JSON-RPC 请求    │ ◄── Host 写入
  │   │  stdout ──────► JSON-RPC 响应    │ ──► Host 读取
  │   │  stderr ──────► 日志/调试信息    │ ──► Host 记录
  │   │                                  │
  │   └──────────────────────────────────┘
  │
  └── 通过 stdin/stdout 双向通信
```

### HTTP + SSE 模式通信流程

```
Client                                          Server
  │                                                │
  │  ── POST /message (JSON-RPC 请求) ──────────>  │
  │                                                │
  │  <── SSE 事件流 (JSON-RPC 响应/通知) ────────  │
  │      event: message                            │
  │      data: {"jsonrpc":"2.0","result":...}      │
  │                                                │
  │  ── POST /message (下一个请求) ──────────────>  │
  │                                                │
  │  <── SSE 事件流 ─────────────────────────────  │
  │                                                │
```

### Streamable HTTP（2025-03-26 新增，替代 HTTP+SSE）

> **重要**: 从 MCP 协议版本 `2025-03-26` 起，Streamable HTTP **取代** HTTP+SSE 成为推荐的远程传输方式。
> HTTP+SSE 已被标记为**废弃 (deprecated)**。

```
Streamable HTTP vs HTTP+SSE 对比:

HTTP+SSE (已废弃):
  - 需要两个端点: POST /messages + GET /sse
  - 强制有状态 (必须维护 SSE 连接)
  - 对基础设施不友好 (长连接、负载均衡困难)

Streamable HTTP (推荐):
  - 单一端点: POST /mcp (发消息) + GET /mcp (可选 SSE 升级)
  - 可以是无状态 (每个请求独立) 或有状态 (通过 Mcp-Session-Id 头)
  - 基础设施友好 (标准 HTTP、易于负载均衡和缓存)
```

**三种传输方式对比:**

| 特性 | stdio | Streamable HTTP | HTTP+SSE (废弃) |
|------|-------|----------------|----------------|
| 适用场景 | 本地进程 | 远程/云端 | 远程 (旧) |
| 连接方式 | stdin/stdout | 单端点 POST+GET | 双端点 POST+SSE |
| 状态管理 | 进程生命周期 | 可选（Session ID）| 强制有状态 |
| 基础设施 | 简单 | 标准 HTTP | 复杂（长连接） |
| 协议版本 | 所有 | ≥2025-03-26 | ≤2025-03-26 |

```python
"""Streamable HTTP Server 示例 (FastAPI)"""
from fastapi import FastAPI, Request, Response
from fastapi.responses import StreamingResponse
import json

app = FastAPI()

@app.post("/mcp")
async def handle_mcp(request: Request):
    """单一端点处理所有 MCP 消息"""
    body = await request.json()
    method = body.get("method")

    if method == "initialize":
        return {"jsonrpc": "2.0", "id": body["id"], "result": {
            "protocolVersion": "2025-11-25",
            "capabilities": {"tools": {}, "resources": {}},
            "serverInfo": {"name": "my-server", "version": "1.0"}
        }}
    elif method == "tools/list":
        return {"jsonrpc": "2.0", "id": body["id"], "result": {"tools": [...]}}
    elif method == "tools/call":
        # 处理工具调用...
        pass

@app.get("/mcp")
async def sse_stream():
    """可选: SSE 端点用于服务器推送通知"""
    async def event_generator():
        while True:
            yield f"data: {json.dumps(notification)}\n\n"
    return StreamingResponse(event_generator(), media_type="text/event-stream")
```

---

<a id="s06"></a>

## 06 · JSON-RPC 2.0 协议格式

> MCP 基于 **JSON-RPC 2.0** 协议通信。所有消息都是 JSON 格式。

### 三种消息类型

```python
# ---- 1. Request (请求) ----
# 有 id, 期待 Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
        "name": "query_database",
        "arguments": {
            "sql": "SELECT * FROM users LIMIT 10",
            "database": "users"
        }
    }
}

# ---- 2. Response (响应) ----
# 有 id (对应 Request), 有 result 或 error
# 成功:
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "content": [
            {"type": "text", "text": "[{\"id\": 1, \"name\": \"张三\"}, ...]"}
        ]
    }
}
# 失败:
{
    "jsonrpc": "2.0",
    "id": 1,
    "error": {
        "code": -32600,
        "message": "Invalid SQL query"
    }
}

# ---- 3. Notification (通知) ----
# 无 id, 不期待 Response
{
    "jsonrpc": "2.0",
    "method": "notifications/resources/updated",
    "params": {
        "uri": "config://app/settings"
    }
}
```

### JSON-RPC 消息类型对比

| 类型 | 有 id | 期待回复 | 用途 |
|------|-------|----------|------|
| Request | 有 | 是 | 请求执行操作 |
| Response | 有 (对应 Request) | 否 | 返回执行结果 |
| Notification | 无 | 否 | 单向通知 (事件) |

---

<a id="s07"></a>

## 07 · 能力协商机制 (Capability Negotiation)

> Client 和 Server 在建立连接时, 会通过 `initialize` 握手交换各自支持的能力。

```
Client                                         Server
  │                                               │
  │  ── initialize Request ─────────────────────> │
  │     {                                         │
  │       "method": "initialize",                 │
  │       "params": {                             │
  │         "protocolVersion": "2025-03-26",       │
  │         "clientInfo": {                       │
  │           "name": "claude-desktop",           │
  │           "version": "1.0.0"                  │
  │         },                                    │
  │         "capabilities": {                     │
  │           "sampling": {},                     │
  │           "roots": {"listChanged": true}      │
  │         }                                     │
  │       }                                       │
  │     }                                         │
  │                                               │
  │  <── initialize Response ──────────────────── │
  │     {                                         │
  │       "protocolVersion": "2025-03-26",         │
  │       "serverInfo": {                         │
  │         "name": "db-server",                  │
  │         "version": "0.1.0"                    │
  │       },                                      │
  │       "capabilities": {                       │
  │         "tools": {"listChanged": true},       │
  │         "resources": {"subscribe": true},     │
  │         "prompts": {"listChanged": true}      │
  │       }                                       │
  │     }                                         │
  │                                               │
  │  ── initialized Notification ──────────────>  │
  │     (确认初始化完成, 开始正常通信)             │
  │                                               │
```

> **协商规则**:
> - Client 和 Server 各自声明自己 **支持** 的能力
> - 双方只使用 **对方声明支持** 的能力
> - 版本不兼容时, 可以优雅降级或拒绝连接

### MCP 协议版本演进

```
MCP 版本时间线:

2024-11-05 (首个正式版)
  ├── JSON-RPC 2.0 基础
  ├── 三大原语: Resources, Tools, Prompts
  ├── 传输: stdio + HTTP+SSE
  └── Sampling (Server 发起 LLM 调用)

2025-03-26 (重大更新)
  ├── Streamable HTTP 替代 HTTP+SSE
  ├── OAuth 2.1 认证框架
  ├── Tool Annotations (readOnly, destructive 标注)
  ├── 结构化内容 (Audio Part)
  └── HTTP+SSE 标记为废弃

2025-06-18
  ├── MCP-Protocol-Version 请求头
  ├── 移除 Batching 支持
  └── Elicitation (Server 向用户提问)

2025-11-25 (当前最新)
  ├── Sampling 支持工具调用
  ├── 稳定性改进
  └── 安全增强
```

> **开发者注意**: 用最新版本的 SDK 会自动处理版本协商。
> 但如果手写 Client/Server，需要在 `initialize` 请求中正确设置 `protocolVersion`。

### OAuth 2.1 远程认证 (2025-03-26+)

```
MCP OAuth 2.1 认证流程:

Client                    MCP Server             Auth Server
  │                           │                       │
  │── GET /.well-known/ ────→│                       │
  │   resource-metadata       │                       │
  │◄── authorization_server ──│                       │
  │                           │                       │
  │── GET /.well-known/ ──────────────────────────────→│
  │   oauth-authorization-server-metadata             │
  │◄── token_endpoint, authorize_endpoint ────────────│
  │                           │                       │
  │── POST /register ─────────────────────────────────→│  (动态客户端注册)
  │◄── client_id, client_secret ──────────────────────│
  │                           │                       │
  │── 用户浏览器授权 ──────────────────────────────────→│
  │◄── authorization_code ────────────────────────────│
  │                           │                       │
  │── POST /token ────────────────────────────────────→│  (交换 access_token)
  │◄── access_token ──────────────────────────────────│
  │                           │                       │
  │── POST /mcp ─────────────→│                       │
  │   Authorization: Bearer xxx                       │
```

> **关键点**:
> - MCP 使用 **Protected Resource Metadata (RFC 9728)** 发现认证服务器
> - 支持 **Dynamic Client Registration (RFC 7591)** 自动注册客户端
> - 本地 stdio 连接通常不需要 OAuth（进程级隔离已足够安全）

---

<a id="s08"></a>

## 08 · 完整 MCP Server 开发实战

```python
"""
完整的 MCP Server 示例: 数据库查询服务
功能: 提供 SQL 查询工具 + 表结构 Resource + 分析 Prompt 模板
"""
import asyncio
import json
import sqlite3
from pathlib import Path

from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import (
    Resource,
    Tool,
    TextContent,
    Prompt,
    PromptArgument,
    PromptMessage,
)

# ============================================================
# 初始化
# ============================================================
DB_PATH = Path(__file__).parent / "example.db"
server = Server("database-query-server")


def get_db_connection():
    """获取数据库连接"""
    conn = sqlite3.connect(str(DB_PATH))
    conn.row_factory = sqlite3.Row
    return conn


def init_database():
    """初始化示例数据库"""
    conn = get_db_connection()
    cursor = conn.cursor()

    cursor.executescript("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            email TEXT,
            city TEXT,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        );

        CREATE TABLE IF NOT EXISTS orders (
            id INTEGER PRIMARY KEY,
            user_id INTEGER REFERENCES users(id),
            product TEXT NOT NULL,
            amount REAL NOT NULL,
            status TEXT DEFAULT 'pending',
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        );

        INSERT OR IGNORE INTO users (id, name, email, city) VALUES
            (1, '张三', 'zhangsan@example.com', '北京'),
            (2, '李四', 'lisi@example.com', '上海'),
            (3, '王五', 'wangwu@example.com', '广州');

        INSERT OR IGNORE INTO orders (id, user_id, product, amount, status) VALUES
            (1, 1, 'iPhone 15', 7999.0, 'completed'),
            (2, 1, 'AirPods Pro', 1899.0, 'completed'),
            (3, 2, 'MacBook Pro', 18999.0, 'pending'),
            (4, 3, 'iPad Air', 4799.0, 'completed');
    """)

    conn.commit()
    conn.close()


# ============================================================
# Resources: 暴露数据库表结构
# ============================================================
@server.list_resources()
async def list_resources():
    """列出所有可用的资源"""
    conn = get_db_connection()
    cursor = conn.cursor()
    cursor.execute("SELECT name FROM sqlite_master WHERE type='table'")
    tables = [row[0] for row in cursor.fetchall()]
    conn.close()

    resources = []
    for table in tables:
        resources.append(
            Resource(
                uri=f"db://schema/{table}",
                name=f"表结构: {table}",
                description=f"数据库表 {table} 的结构信息 (字段、类型)",
                mimeType="application/json",
            )
        )
    return resources


@server.read_resource()
async def read_resource(uri: str):
    """读取指定资源"""
    if uri.startswith("db://schema/"):
        table_name = uri.split("/")[-1]

        conn = get_db_connection()
        cursor = conn.cursor()
        cursor.execute(f"PRAGMA table_info({table_name})")
        columns = [
            {
                "name": row[1],
                "type": row[2],
                "notnull": bool(row[3]),
                "pk": bool(row[5]),
            }
            for row in cursor.fetchall()
        ]

        cursor.execute(f"SELECT COUNT(*) FROM {table_name}")
        count = cursor.fetchone()[0]
        conn.close()

        schema_info = {
            "table": table_name,
            "columns": columns,
            "row_count": count,
        }
        return TextContent(text=json.dumps(schema_info, ensure_ascii=False, indent=2))

    raise ValueError(f"未知资源: {uri}")


# ============================================================
# Tools: SQL 查询工具
# ============================================================
@server.list_tools()
async def list_tools():
    """列出所有可用的工具"""
    return [
        Tool(
            name="query_sql",
            description=(
                "对 SQLite 数据库执行只读 SQL 查询。"
                "只支持 SELECT 语句, 返回 JSON 格式结果。"
                "可用的表: users, orders。"
                "查询前建议先读取表结构 Resource。"
            ),
            inputSchema={
                "type": "object",
                "properties": {
                    "sql": {
                        "type": "string",
                        "description": "SQL SELECT 查询语句",
                    },
                },
                "required": ["sql"],
            },
        ),
        Tool(
            name="get_table_stats",
            description="获取指定表的统计信息: 行数、各列的基本统计",
            inputSchema={
                "type": "object",
                "properties": {
                    "table_name": {
                        "type": "string",
                        "enum": ["users", "orders"],
                        "description": "表名",
                    },
                },
                "required": ["table_name"],
            },
        ),
    ]


@server.call_tool()
async def call_tool(name: str, arguments: dict):
    """执行工具调用"""
    if name == "query_sql":
        sql = arguments["sql"].strip()

        # 安全检查
        if not sql.upper().startswith("SELECT"):
            return [TextContent(text="错误: 只允许 SELECT 查询, 不支持数据修改操作")]

        dangerous_keywords = ["DROP", "DELETE", "UPDATE", "INSERT", "ALTER", "TRUNCATE"]
        for kw in dangerous_keywords:
            if kw in sql.upper():
                return [TextContent(text=f"错误: SQL 中包含禁止的关键词 '{kw}'")]

        try:
            conn = get_db_connection()
            cursor = conn.cursor()
            cursor.execute(sql)
            columns = [desc[0] for desc in cursor.description]
            rows = [dict(zip(columns, row)) for row in cursor.fetchall()]
            conn.close()

            result = {
                "columns": columns,
                "rows": rows,
                "row_count": len(rows),
            }
            return [TextContent(text=json.dumps(result, ensure_ascii=False, indent=2))]

        except Exception as e:
            return [TextContent(text=f"查询错误: {str(e)}")]

    elif name == "get_table_stats":
        table_name = arguments["table_name"]
        conn = get_db_connection()
        cursor = conn.cursor()

        cursor.execute(f"SELECT COUNT(*) as total FROM {table_name}")
        total = cursor.fetchone()[0]

        cursor.execute(f"PRAGMA table_info({table_name})")
        columns_info = cursor.fetchall()
        conn.close()

        stats = {
            "table": table_name,
            "total_rows": total,
            "columns": [{"name": c[1], "type": c[2]} for c in columns_info],
        }
        return [TextContent(text=json.dumps(stats, ensure_ascii=False, indent=2))]

    raise ValueError(f"未知工具: {name}")


# ============================================================
# Prompts: 数据分析模板
# ============================================================
@server.list_prompts()
async def list_prompts():
    return [
        Prompt(
            name="data_analysis",
            description="数据分析专家模板, 引导 LLM 对数据库进行系统性分析",
            arguments=[
                PromptArgument(
                    name="analysis_goal",
                    description="分析目标, 如 '分析用户的消费情况'",
                    required=True,
                ),
            ],
        ),
    ]


@server.get_prompt()
async def get_prompt(name: str, arguments: dict):
    if name == "data_analysis":
        goal = arguments.get("analysis_goal", "通用数据分析")
        return [
            PromptMessage(
                role="system",
                content=TextContent(
                    text=(
                        f"你是一个数据分析专家。\n\n"
                        f"分析目标: {goal}\n\n"
                        f"请按以下步骤进行:\n"
                        f"1. 先使用 get_table_stats 了解可用表的基本信息\n"
                        f"2. 读取表结构 Resource 了解字段详情\n"
                        f"3. 编写 SQL 查询获取相关数据\n"
                        f"4. 基于数据给出分析结论和建议\n"
                    )
                ),
            )
        ]


# ============================================================
# 启动 Server
# ============================================================
async def main():
    init_database()
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream)


if __name__ == "__main__":
    asyncio.run(main())
```

---

<a id="s09"></a>

## 09 · Claude Desktop 配置

### 配置文件路径

```
macOS:   ~/Library/Application Support/Claude/claude_desktop_config.json
Windows: %APPDATA%\Claude\claude_desktop_config.json
Linux:   ~/.config/Claude/claude_desktop_config.json
```

### 配置示例

```json
{
  "mcpServers": {
    "database-query": {
      "command": "python",
      "args": ["/path/to/db_server.py"],
      "env": {
        "DB_PATH": "/path/to/database.db"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/username/Documents"
      ]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxx"
      }
    }
  }
}
```

> **配置说明**:
> - `command`: 启动 Server 的命令
> - `args`: 命令行参数
> - `env`: 环境变量 (敏感信息如 API Key)
> - Claude Desktop 会为每个 Server 自动创建一个 MCP Client

### 调试技巧

```bash
# 1. 手动测试 Server 是否能启动
python db_server.py

# 2. 使用 MCP Inspector 调试
npx @modelcontextprotocol/inspector python db_server.py

# 3. 查看 Claude Desktop 日志
# macOS:
tail -f ~/Library/Logs/Claude/mcp*.log

# 4. 使用 mcp CLI 测试
pip install mcp[cli]
mcp dev db_server.py
```

---

<a id="s10"></a>

## 10 · MCP 生态全景

```
┌──────────────────────────────────────────────────────────────┐
│                    MCP 生态全景                              │
│                                                              │
│  官方 SDK:                                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Python SDK    │ TypeScript SDK │ Java SDK │ Rust SDK │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  官方 Server (由 Anthropic/社区维护):                       │
│  ┌────────────┬────────────┬────────────┬────────────┐      │
│  │ Filesystem │ GitHub     │ PostgreSQL │ Slack      │      │
│  │ Git        │ GitLab     │ SQLite     │ Google     │      │
│  │ Docker     │ Sentry     │ Redis      │ Notion     │      │
│  │ Puppeteer  │ Brave      │ MongoDB    │ Jira       │      │
│  └────────────┴────────────┴────────────┴────────────┘      │
│                                                              │
│  Host 应用 (支持 MCP 协议):                                 │
│  ┌────────────┬────────────┬────────────┬────────────┐      │
│  │ Claude     │ Cursor     │ Windsurf   │ VS Code    │      │
│  │ Desktop    │            │            │ (Copilot)  │      │
│  └────────────┴────────────┴────────────┴────────────┘      │
│                                                              │
│  社区资源:                                                  │
│  - https://github.com/modelcontextprotocol                  │
│  - https://modelcontextprotocol.io  (官方文档)              │
│  - https://glama.ai/mcp/servers  (Server 目录)              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

<a id="s11"></a>

## 11 · MCP vs Function Calling 对比

| 维度 | Function Calling | MCP |
|------|-----------------|-----|
| 定义方 | OpenAI 专有 | Anthropic 开放标准 |
| 适用范围 | 仅 OpenAI API | 跨平台, 跨模型 |
| 工具定义 | JSON Schema (内联) | JSON Schema (Server 端) |
| 通信方式 | HTTP API 参数 | JSON-RPC (stdio/SSE) |
| 工具运行位置 | 开发者应用内 | 独立 MCP Server 进程 |
| 生态复用 | 不可复用 | 标准化, 可复用 |
| 额外能力 | 无 | Resources, Prompts, Sampling |
| 部署复杂度 | 简单 (代码内嵌) | 中等 (需要独立 Server) |

```
Function Calling:
  ┌──────────┐     tools 参数     ┌──────────┐
  │ 你的应用 │ ──────────────────> │ OpenAI   │
  │          │ <── tool_calls ──── │ API      │
  │ 本地执行 │                    └──────────┘
  └──────────┘
  工具函数和应用代码耦合在一起

MCP:
  ┌──────────┐    MCP 协议    ┌────────────┐
  │ 你的应用 │ ◄────────────► │ MCP Server │ (独立进程)
  │ (Host)   │                │ (可复用)   │
  └──────────┘                └────────────┘
  工具实现解耦, 任何 Host 都能用
```

---

[← 上一篇 · Agent 与函数调用](Day01-Agent基础与Function-Calling.md) · [本单元目录](../../CATALOG.md#unit-24) · [下一篇 · LangGraph 状态与工作流 →](Day03-LangGraph核心概念与开发实战.md)
