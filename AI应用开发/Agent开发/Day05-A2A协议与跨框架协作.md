# A2A 协议与跨框架协作

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [24 Agent 工具与协作](../../CATALOG.md#unit-24) · 第 05 课

> **学习目标**　跨框架委派任务时，调用端怎样跟踪状态和产物？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 为什么需要 A2A 协议](#s01)
- [02 · MCP vs A2A：互补而非竞争](#s02)
- [03 · Agent Card：Agent 的名片](#s03)
- [04 · Task 生命周期与状态机](#s04)
- [05 · 消息与内容结构](#s05)
- [06 · 三种交互机制](#s06)
- [07 · 协议栈：JSON-RPC 2.0 over HTTP(S)](#s07)
- [08 · 跨框架协作架构实战](#s08)
- [09 · 核心价值总结](#s09)
- [10 · 动手练习](#s10)

</details>

<a id="s01"></a>

## 01 · 为什么需要 A2A 协议

### Agent 孤岛问题

> **核心痛点**: 每个框架（LangChain、AutoGen、CrewAI、Google ADK）都有自己的通信方式，Agent 之间无法直接协作。

```
没有A2A: N个框架需要 N*(N-1)/2 个适配器
  LangChain ←→ AutoGen    (适配器1)    5个框架 = 10个适配器！
  LangChain ←→ CrewAI     (适配器2)   10个框架 = 45个适配器！！
  AutoGen   ←→ CrewAI     (适配器3)

有了A2A: 每个框架只需1个A2A实现
  LangChain → [A2A协议] ← AutoGen     N个框架 = N个实现，互相兼容！
  CrewAI    → [A2A协议] ← Google ADK
```

### A2A 的定位

> **A2A (Agent-to-Agent Protocol)**: Google 于 2025年4月发布的开放协议，定义 Agent 间发现、通信、协作的标准。

核心设计原则：**框架无关** | **基于HTTP+JSON-RPC标准** | **Agent Card能力透明** | **异步优先**

---

<a id="s02"></a>

## 02 · MCP vs A2A：互补而非竞争

> **关键理解**: MCP 和 A2A 解决不同维度的问题，是互补关系。

```
         ┌────────┐  ┌────────┐  ┌────────┐
         │Agent A │  │Agent B │  │Agent C │
         └──┬──┬──┘  └──┬──┬──┘  └──┬──┬──┘
   A2A水平层│◄─┼────────►│  │◄──────►│  │  Agent↔Agent
            │  │         │  │        │  │
            │  ▼         │  ▼        │  ▼
         ┌──▼────┐   ┌──▼────┐  ┌──▼────┐
   MCP垂直层│ MCP  │   │ MCP  │  │ MCP  │  Agent↔Tool
         │Server │   │Server│  │Server│
         └───────┘   └──────┘  └──────┘
```

| 维度 | MCP | A2A |
|------|-----|-----|
| **方向** | 垂直（Agent↔Tool） | 水平（Agent↔Agent） |
| **类比** | USB接口（连接外设） | HTTP协议（连接服务） |
| **发起者** | Anthropic | Google |
| **通信模式** | 请求-响应为主 | 请求-响应 / SSE / Webhook |
| **能力发现** | Tool列表 | Agent Card |
| **状态管理** | 无状态 | 有状态（Task生命周期） |

---

<a id="s03"></a>

## 03 · Agent Card：Agent 的名片

> **Agent Card**: JSON 文件，托管在 `/.well-known/agent.json`，描述 Agent 的身份、能力和连接方式。

```json
{
  "name": "数据分析专家",
  "description": "专业的数据分析Agent，擅长数据清洗、统计分析和可视化",
  "url": "https://data-agent.example.com",
  "version": "1.0.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": true,
    "stateTransitionHistory": true
  },
  "authentication": {
    "schemes": ["Bearer"],
    "credentials": "OAuth2 token required"
  },
  "defaultInputModes": ["text/plain", "application/json"],
  "defaultOutputModes": ["text/plain", "application/json", "image/png"],
  "skills": [
    {
      "id": "data_cleaning",
      "name": "数据清洗",
      "description": "处理缺失值、异常值、重复数据",
      "tags": ["ETL", "preprocessing"],
      "examples": ["清洗这份CSV数据"]
    },
    {
      "id": "statistical_analysis",
      "name": "统计分析",
      "description": "描述性统计、假设检验、回归分析",
      "tags": ["statistics"],
      "examples": ["分析销售数据趋势"]
    }
  ]
}
```

| 字段 | 作用 | 重要性 |
|------|------|--------|
| `name/url` | Agent 标识和服务端点 | 必须 |
| `capabilities` | 支持的通信模式 | 关键 |
| `skills` | 能力列表（供发现和匹配） | 关键 |
| `authentication` | 认证方式 | 生产必须 |

---

<a id="s04"></a>

## 04 · Task 生命周期与状态机

> **Task（任务）**: A2A 中的核心概念，每次 Agent 间的协作请求都是一个 Task。

```
    ┌───────────┐
    │ submitted │ ── 初始状态
    └─────┬─────┘
          ▼
    ┌───────────┐    ┌─────────────────┐
    │  working  │───►│ input-required  │  (需要更多信息)
    └─────┬─────┘    └────────┬────────┘
          │    用户提供输入后   │
          │◄──────────────────┘
     ┌────┼────┐
     ▼    ▼    ▼
  ┌────┐┌────┐┌────────┐
  │完成││失败││已取消  │  ← 三种终态
  └────┘└────┘└────────┘
```

| 状态 | 英文 | 含义 | 终态 |
|------|------|------|------|
| 已提交 | submitted | 任务已接收，等待处理 | 否 |
| 处理中 | working | Agent 正在执行任务 | 否 |
| 需要输入 | input-required | 需要更多信息才能继续 | 否 |
| 已完成 | completed | 任务成功完成 | 是 |
| 已失败 | failed | 任务执行失败 | 是 |
| 已取消 | canceled | 任务被取消 | 是 |

---

<a id="s05"></a>

## 05 · 消息与内容结构

### Message 与 Part

> **Message**: Agent 间交换的消息，包含角色（user/agent）和 Parts 列表。

```python
message = {
    "role": "agent",
    "parts": [
        {"type": "text", "text": "分析结果如下..."},                          # TextPart
        {"type": "file", "file": {"name": "report.csv", "mimeType": "text/csv", "bytes": "base64..."}},  # FilePart
        {"type": "data", "data": {"chart_type": "bar", "values": [1, 2, 3]}}  # DataPart
    ]
}
```

### Artifact（产出物）

> **Artifact**: Task 完成后的最终交付成果，包含名称、描述和 Parts。

```python
artifact = {
    "name": "销售分析报告",
    "description": "2024年Q4销售数据分析报告",
    "parts": [
        {"type": "text", "text": "## 销售分析报告\n..."},
        {"type": "file", "file": {"name": "chart.png", "mimeType": "image/png", "uri": "https://..."}}
    ]
}
```

---

<a id="s06"></a>

## 06 · 三种交互机制

```
1. 请求/响应 (Request/Response) — 同步模式，适合快速任务
Client ── POST /tasks/send ──────► Server ── Response ──► Client

2. SSE 流式 (Server-Sent Events) — 长时间任务，实时推送进度
Client ── POST /tasks/sendSubscribe ──► Server
Client ◄── SSE: working ──────────────── Server
Client ◄── SSE: progress 50% ────────── Server
Client ◄── SSE: completed ───────────── Server

3. 推送通知 (Webhook) — 客户端注册回调URL，服务端状态变化时推送
Client ── POST /tasks/send ──► Server ── 202 Accepted
(客户端去做其他事...)
Client ◄── POST webhook_url ── Server (完成通知)
```

---

<a id="s07"></a>

## 07 · 协议栈：JSON-RPC 2.0 over HTTP(S)

```
┌───────────────────────────┐
│  A2A 应用层 (Agent Card,  │
│  Task, Message, Artifact) │
├───────────────────────────┤
│  JSON-RPC 2.0             │
├───────────────────────────┤
│  HTTP(S) + SSE            │
├───────────────────────────┤
│  TCP/TLS                  │
└───────────────────────────┘
```

**请求/响应示例**:

```json
// 请求
{"jsonrpc": "2.0", "id": "req-001", "method": "tasks/send",
 "params": {"id": "task-123", "message": {"role": "user",
   "parts": [{"type": "text", "text": "分析销售数据"}]}}}

// 响应
{"jsonrpc": "2.0", "id": "req-001",
 "result": {"id": "task-123", "status": {"state": "completed"},
   "artifacts": [{"name": "result", "parts": [{"type": "text", "text": "增长15%"}]}]}}
```

---

<a id="s08"></a>

## 08 · 跨框架协作架构实战

### 场景设计

```
用户: "分析上季度销售数据并生成报告"
  ┌────────────────────────────────────┐
  │  协调者 Agent (LangChain)          │  任务拆分与编排
  └──────┬────────────────┬────────────┘
    A2A  │                │ A2A
  ┌──────▼─────┐   ┌─────▼──────┐
  │ 数据分析    │   │ 报告撰写   │
  │ (AutoGen)  │   │ (CrewAI)   │
  └────────────┘   └────────────┘
```

### A2A 客户端实现

```python
import httpx, json, uuid
from typing import Optional, AsyncIterator

class A2AClient:
    """A2A 协议客户端"""
    def __init__(self, agent_url: str, auth_token: Optional[str] = None):
        self.agent_url = agent_url.rstrip("/")
        self.headers = {"Content-Type": "application/json"}
        if auth_token:
            self.headers["Authorization"] = f"Bearer {auth_token}"

    async def get_agent_card(self) -> dict:
        async with httpx.AsyncClient() as client:
            resp = await client.get(f"{self.agent_url}/.well-known/agent.json", headers=self.headers)
            return resp.json()

    async def send_task(self, message: str, task_id: Optional[str] = None) -> dict:
        task_id = task_id or str(uuid.uuid4())
        payload = {
            "jsonrpc": "2.0", "id": str(uuid.uuid4()), "method": "tasks/send",
            "params": {"id": task_id,
                       "message": {"role": "user", "parts": [{"type": "text", "text": message}]}}
        }
        async with httpx.AsyncClient(timeout=120) as client:
            resp = await client.post(self.agent_url, json=payload, headers=self.headers)
            return resp.json()

    async def send_task_streaming(self, message: str) -> AsyncIterator[dict]:
        payload = {
            "jsonrpc": "2.0", "id": str(uuid.uuid4()), "method": "tasks/sendSubscribe",
            "params": {"id": str(uuid.uuid4()),
                       "message": {"role": "user", "parts": [{"type": "text", "text": message}]}}
        }
        async with httpx.AsyncClient(timeout=300) as client:
            async with client.stream("POST", self.agent_url, json=payload, headers=self.headers) as resp:
                async for line in resp.aiter_lines():
                    if line.startswith("data: "):
                        yield json.loads(line[6:])

    async def get_task(self, task_id: str) -> dict:
        payload = {"jsonrpc": "2.0", "id": str(uuid.uuid4()),
                   "method": "tasks/get", "params": {"id": task_id}}
        async with httpx.AsyncClient() as client:
            return (await client.post(self.agent_url, json=payload, headers=self.headers)).json()
```

### 协调者 Agent

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import SystemMessage, HumanMessage

class CoordinatorAgent:
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
        self.data_client = A2AClient("http://localhost:8001")
        self.report_client = A2AClient("http://localhost:8002")

    async def process_request(self, user_request: str) -> str:
        # 步骤1: LLM分析请求，决定任务拆分
        plan = self.llm.invoke([
            SystemMessage(content="你是任务协调专家"),
            HumanMessage(content=f"分析请求并拆分子任务：{user_request}")
        ])
        # 步骤2: 调用数据分析Agent (A2A)
        analysis = await self.data_client.send_task(f"分析数据：{user_request}")
        analysis_text = self._extract_text(analysis)
        # 步骤3: 调用报告撰写Agent (A2A)
        report = await self.report_client.send_task(f"基于分析撰写报告：\n{analysis_text}")
        return self._extract_text(report)

    def _extract_text(self, response: dict) -> str:
        try:
            result = response.get("result", {})
            for source in [result.get("artifacts", []), result.get("messages", [])]:
                if source:
                    parts = (source[0] if isinstance(source[0], dict) else source[-1]).get("parts", [])
                    return " ".join(p["text"] for p in parts if p.get("type") == "text")
        except (KeyError, IndexError):
            pass
        return str(response)
```

### FastAPI A2A 服务端

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
import asyncio

app = FastAPI(title="数据分析 A2A Agent")
tasks_store: dict = {}

AGENT_CARD = {
    "name": "数据分析专家", "url": "http://localhost:8001", "version": "1.0.0",
    "capabilities": {"streaming": True, "pushNotifications": False},
    "skills": [{"id": "data_analysis", "name": "数据分析", "description": "统计分析与数据挖掘"}]
}

@app.get("/.well-known/agent.json")
async def get_agent_card():
    return JSONResponse(content=AGENT_CARD)

@app.post("/")
async def handle_jsonrpc(request: Request):
    body = await request.json()
    method, req_id, params = body.get("method"), body.get("id"), body.get("params", {})

    if method == "tasks/send":
        task_id = params["id"]
        user_text = " ".join(p["text"] for p in params["message"]["parts"] if p.get("type") == "text")
        tasks_store[task_id] = {"status": "working"}
        await asyncio.sleep(1)
        result_text = f"分析完成：'{user_text}'关键指标呈上升趋势，环比增长12.5%。"
        tasks_store[task_id] = {"status": "completed"}
        return JSONResponse(content={"jsonrpc": "2.0", "id": req_id,
            "result": {"id": task_id, "status": {"state": "completed"},
                       "artifacts": [{"name": "result", "parts": [{"type": "text", "text": result_text}]}]}})
    elif method == "tasks/get":
        task = tasks_store.get(params["id"], {"status": "unknown"})
        return JSONResponse(content={"jsonrpc": "2.0", "id": req_id,
            "result": {"id": params["id"], "status": {"state": task["status"]}}})
    elif method == "tasks/cancel":
        tasks_store[params["id"]] = {"status": "canceled"}
        return JSONResponse(content={"jsonrpc": "2.0", "id": req_id,
            "result": {"id": params["id"], "status": {"state": "canceled"}}})
    return JSONResponse(content={"jsonrpc": "2.0", "id": req_id,
        "error": {"code": -32601, "message": f"Method not found: {method}"}})
# 启动: uvicorn server:app --host 0.0.0.0 --port 8001
```

---

<a id="s09"></a>

## 09 · 核心价值总结

| # | 价值 | 说明 |
|---|------|------|
| 1 | 互操作性 | 不同框架的Agent无缝协作 |
| 2 | 可发现性 | Agent Card让能力透明可查 |
| 3 | 标准化 | 基于成熟协议(HTTP+JSON-RPC)，低学习成本 |
| 4 | 灵活性 | 三种交互模式覆盖各种场景 |
| 5 | 生产就绪 | 内置认证、状态管理、错误处理 |
| 6 | 与MCP互补 | 垂直(Tool)+水平(Agent)=完整生态 |

---

<a id="s10"></a>

## 10 · 动手练习

### 练习1: 实现翻译 Agent Card

设计多语言翻译 Agent 的 Agent Card JSON，支持中英日三种语言翻译，声明流式能力。

### 练习2: 实现 SSE 流式服务端

扩展 FastAPI 服务端，实现 `tasks/sendSubscribe` 方法，支持 SSE 流式返回任务进度。

### 练习3: 多 Agent 协作流水线

实现3个 Agent 的文档处理流水线（解析→分析→格式化），用 A2A 协议连接。

---

[← 上一篇 · 多 Agent 协作架构](Day04-多Agent架构模式.md) · [本单元目录](../../CATALOG.md#unit-24) · [下一篇 · Agent 短期与长期记忆 →](Day06-Agent记忆系统设计.md)
