# LangGraph 状态与工作流

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [24 Agent 工具与协作](../../CATALOG.md#unit-24) · 第 03 课

> **学习目标**　如何保存中间状态并从中断位置恢复？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 为什么需要 LangGraph？](#s01)
- [02 · LangGraph 核心概念](#s02)
- [03 · LangGraph v1.0 API 变更（重要迁移指南）](#s03)
- [04 · 条件边与 should_continue 函数](#s04)
- [05 · Checkpointing —— 状态持久化](#s05)
- [06 · 完整 ReAct Agent 代码示例](#s06)
- [07 · create_react_agent 预构建助手](#s07)
- [08 · LangGraph vs LangChain 对比](#s08)

</details>

<a id="s01"></a>

## 01 · 为什么需要 LangGraph？

### LangChain 的局限性

> **LangChain** 最初以"链式调用"（Chain）为核心抽象，适合线性的 Prompt → LLM → Output 流程。

但在构建真正的 Agent 时，遇到了以下问题：

| 问题 | 说明 |
|------|------|
| **线性流程受限** | Chain 天然是单向的，难以表达循环、分支 |
| **状态管理困难** | 多轮对话 / 工具调用的中间状态无处存放 |
| **调试不透明** | AgentExecutor 内部是黑盒，难以追踪每一步决策 |
| **可控性差** | 无法在任意节点暂停、审批、回退 |
| **多 Agent 协作难** | 缺乏原生的多 Agent 编排能力 |

```text
LangChain AgentExecutor 的问题：
┌─────────────────────────────────────┐
│  User Input                         │
│    ↓                                │
│  AgentExecutor (黑盒循环)            │
│    ├── LLM 决策                     │
│    ├── Tool 调用                    │
│    ├── LLM 再决策                   │
│    └── ... (无法干预中间过程)        │
│    ↓                                │
│  Final Output                       │
└─────────────────────────────────────┘
```

### LangGraph 是什么？

> **LangGraph = 基于图（Graph）的 Agent 工作流引擎**

核心思想：把 Agent 的执行过程建模为一个**有向图**，每个节点是一个处理步骤，边定义了流转逻辑。

```text
LangGraph 的优势：
┌──────────────┐     ┌──────────────┐
│   START      │────▶│   chatbot    │
└──────────────┘     └──────┬───────┘
                            │
                    ┌───────▼────────┐
                    │ should_continue │  ← 条件判断
                    └───┬────────┬───┘
                        │        │
                   continue    end
                        │        │
                ┌───────▼──┐  ┌──▼──────────┐
                │  tools   │  │    END       │
                └───────┬──┘  └─────────────┘
                        │
                        └──────▶ chatbot (循环)
```

---

<a id="s02"></a>

## 02 · LangGraph 核心概念

### 六大核心组件

> **StateGraph / State / Node / Edge / START / END** —— 构成 LangGraph 的基本要素。

```text
核心组件关系图：
                    StateGraph
                   ┌──────────────────────────────────┐
                   │                                  │
    START ────▶  [Node A] ──Edge──▶ [Node B] ────▶ END
                   │          │                       │
                   │    ConditionalEdge               │
                   │          │                       │
                   │        [Node C] ─────────────────│
                   │                                  │
                   │  State (TypedDict) 在节点间流转    │
                   └──────────────────────────────────┘
```

### State —— 状态定义

> **State** 使用 `TypedDict` 定义，配合 `Annotated` 和 **reducer 函数** 控制状态更新方式。

```python
from typing import TypedDict, Annotated
from langgraph.graph.message import add_messages

# 定义 Agent 的状态
class AgentState(TypedDict):
    """Agent 运行过程中的所有状态"""
    messages: Annotated[list, add_messages]  # 消息列表，使用 add_messages reducer
    current_tool: str                         # 当前工具名
    iteration_count: int                      # 迭代次数
```

**add_messages reducer 的作用：**

```python
# 不使用 reducer（默认行为）—— 直接覆盖
state["messages"] = [new_msg]  # 之前的消息全丢了！

# 使用 add_messages reducer —— 追加合并
state["messages"] = [new_msg]  # 自动 append 到已有列表
# 等效于: state["messages"] = old_messages + [new_msg]
```

### Node —— 节点

> **Node（节点）** 是图中的处理单元，本质是一个 **接收 State、返回 State 更新** 的函数。

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# 节点函数：接收 state，返回 state 的部分更新
def chatbot(state: AgentState):
    """聊天节点：调用 LLM 生成回复"""
    response = llm.invoke(state["messages"])
    return {"messages": [response]}  # 只需返回需要更新的字段
```

### Edge —— 边

> **Edge（边）** 定义节点之间的流转关系，分为 **普通边** 和 **条件边**。

```python
from langgraph.graph import StateGraph, START, END

graph_builder = StateGraph(AgentState)

# 添加节点
graph_builder.add_node("chatbot", chatbot)
graph_builder.add_node("tools", tool_node)

# 普通边：无条件跳转
graph_builder.add_edge(START, "chatbot")       # 入口 → chatbot
graph_builder.add_edge("tools", "chatbot")     # tools → chatbot（循环回去）

# 条件边：根据函数返回值决定跳转目标
graph_builder.add_conditional_edges("chatbot", should_continue)
```

---

<a id="s03"></a>

## 03 · LangGraph v1.0 API 变更（重要迁移指南）

> **注意：** LangGraph v1.0 对旧版 API 做了大量清理，以下是关键变更。

### API 变更对照表

| 旧 API (v0.x) | 新 API (v1.0+) | 说明 |
|---------------|----------------|------|
| `MessageGraph()` | `StateGraph(MessagesState)` | MessageGraph 已废弃 |
| `graph.compile(checkpointer=...)` | 同，但 MemorySaver 仅限开发 | 生产环境用 PostgresSaver |
| `add_conditional_edges(node, func, {"continue": "tools", "end": END})` | `add_conditional_edges(node, func)` | 路由映射可省略，直接返回节点名 |
| `ToolInvocation` | `ToolCall` | 工具调用对象重命名 |
| `from langgraph.prebuilt import ...` | 路径不变，但部分函数签名变了 | 注意参数变化 |

### 条件边的新旧写法对比

```python
# ===== 旧写法 (v0.x) =====
def should_continue(state):
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "continue"
    return "end"

graph.add_conditional_edges(
    "chatbot",
    should_continue,
    {
        "continue": "tools",   # 需要手动映射
        "end": END,
    }
)

# ===== 新写法 (v1.0+) =====
def should_continue(state):
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "tools"     # 直接返回目标节点名
    return END             # 直接返回 END

graph.add_conditional_edges("chatbot", should_continue)
# 不再需要路由映射字典！
```

---

<a id="s04"></a>

## 04 · 条件边与 should_continue 函数

### 条件边的工作原理

```text
条件边执行流程：
                ┌─────────────┐
                │   chatbot   │
                └──────┬──────┘
                       │
                       ▼
              ┌────────────────┐
              │ should_continue│
              │   (条件函数)    │
              └───┬────────┬───┘
                  │        │
          有tool_calls  无tool_calls
                  │        │
                  ▼        ▼
            ┌─────────┐ ┌─────┐
            │  tools  │ │ END │
            └────┬────┘ └─────┘
                 │
                 └──▶ chatbot (继续循环)
```

### 完整的 should_continue 实现

```python
from langgraph.graph import END

def should_continue(state: AgentState) -> str:
    """
    判断 Agent 是否应该继续执行。

    决策逻辑：
    1. 如果 LLM 返回了 tool_calls → 需要执行工具 → 去 "tools" 节点
    2. 如果 LLM 没有 tool_calls → 回答完成 → 去 END
    """
    messages = state["messages"]
    last_message = messages[-1]

    # 检查最后一条消息是否包含工具调用
    if hasattr(last_message, "tool_calls") and last_message.tool_calls:
        return "tools"    # 跳转到工具执行节点

    return END            # 结束流程
```

---

<a id="s05"></a>

## 05 · Checkpointing —— 状态持久化

> **Checkpointer** 让 LangGraph 能够在每个节点执行后保存状态快照，支持回退、恢复和人工介入。

### 三种 Checkpointer

```python
# 1. MemorySaver —— 内存存储（仅开发/测试）
from langgraph.checkpoint.memory import MemorySaver
checkpointer = MemorySaver()

# 2. SqliteSaver —— SQLite 存储（单机持久化）
from langgraph.checkpoint.sqlite import SqliteSaver
checkpointer = SqliteSaver.from_conn_string("checkpoints.db")

# 3. PostgresSaver —— PostgreSQL 存储（生产推荐）
from langgraph.checkpoint.postgres import PostgresSaver
checkpointer = PostgresSaver.from_conn_string(
    "postgresql://user:pass@localhost/langgraph"
)
```

### 使用 Checkpointer

```python
# 编译时传入 checkpointer
graph = graph_builder.compile(checkpointer=MemorySaver())

# 调用时必须传入 thread_id 来标识会话
config = {"configurable": {"thread_id": "user-session-001"}}

# 第一轮对话
result1 = graph.invoke(
    {"messages": [HumanMessage(content="我叫张三")]},
    config=config
)

# 第二轮对话 —— 自动恢复上下文
result2 = graph.invoke(
    {"messages": [HumanMessage(content="我叫什么名字？")]},
    config=config  # 同一个 thread_id，状态自动恢复
)
# LLM 能记住：你叫张三
```

### Human-in-the-Loop（人工介入）

> **interrupt_before** 参数让图在执行到指定节点前暂停，等待人工审批。

```python
# 在 tools 节点前暂停，等待人工确认
graph = graph_builder.compile(
    checkpointer=MemorySaver(),
    interrupt_before=["tools"]    # 执行 tools 之前暂停
)

config = {"configurable": {"thread_id": "review-001"}}

# 第一次调用 —— 会在 tools 节点前暂停
result = graph.invoke(
    {"messages": [HumanMessage(content="帮我删除所有数据")]},
    config=config
)
# result 中 LLM 已经决定要调用 delete_all 工具，但还没执行

# 人工审查后，决定继续执行
# 传入 None 表示"继续执行，不追加新消息"
result = graph.invoke(None, config=config)

# 或者，人工拒绝，修改消息
from langchain_core.messages import HumanMessage
result = graph.invoke(
    {"messages": [HumanMessage(content="不要删除，只查询")]},
    config=config
)
```

### 流式输出 (Streaming)

> 生产环境中，用户需要看到 Agent 的中间步骤而非等待最终结果。
> LangGraph 提供三种流式模式。

```python
"""LangGraph Streaming: 三种模式"""

# 模式 1: values — 每个节点完成后输出完整 State
for state in graph.stream({"messages": [("user", "天气如何")]}, stream_mode="values"):
    print(state["messages"][-1])
    # 依次输出: LLM 思考 → 工具调用 → 工具结果 → 最终回复

# 模式 2: updates — 只输出每个节点的增量变化 (推荐)
for update in graph.stream({"messages": [...]}, stream_mode="updates"):
    node_name = list(update.keys())[0]
    print(f"[{node_name}] {update[node_name]}")
    # → [agent] {"messages": [AIMessage(tool_calls=[...])]}
    # → [tools] {"messages": [ToolMessage(content="晴, 28°C")]}

# 模式 3: messages — Token 级流式 (用户体验最佳)
async for event in graph.astream_events({"messages": [...]}, version="v2"):
    if event["event"] == "on_chat_model_stream":
        token = event["data"]["chunk"].content
        print(token, end="", flush=True)  # 逐 token 输出
```

| 模式 | 粒度 | 适用场景 |
|------|------|---------|
| `values` | 节点级 (完整 State) | 调试、日志 |
| `updates` | 节点级 (增量) | API 后端、多步展示 |
| `messages` / `astream_events` | Token 级 | 面向用户的实时聊天 |

> **生产提示**: 前端通常使用 SSE (Server-Sent Events) 将 LangGraph 的流式输出转发给浏览器。

---

<a id="s06"></a>

## 06 · 完整 ReAct Agent 代码示例

> **ReAct（Reasoning + Acting）** 是最经典的 Agent 模式：LLM 思考 → 调用工具 → 观察结果 → 继续思考。

### 定义工具

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """获取指定城市的天气信息。"""
    # 模拟天气数据
    weather_data = {
        "北京": "晴天，气温 25°C，湿度 40%",
        "上海": "多云，气温 28°C，湿度 65%",
        "深圳": "阵雨，气温 30°C，湿度 80%",
    }
    return weather_data.get(city, f"未找到 {city} 的天气信息")

@tool
def calculator(expression: str) -> str:
    """计算数学表达式。输入应为合法的 Python 数学表达式。"""
    try:
        result = eval(expression)  # 注意：生产环境应使用安全的计算方法
        return f"计算结果：{expression} = {result}"
    except Exception as e:
        return f"计算错误：{str(e)}"

tools = [get_weather, calculator]
```

### 构建完整的 ReAct Agent

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

# ========== 1. 定义 State ==========
class AgentState(TypedDict):
    messages: Annotated[list, add_messages]

# ========== 2. 初始化 LLM（绑定工具） ==========
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
llm_with_tools = llm.bind_tools(tools)

# ========== 3. 定义节点函数 ==========
def chatbot(state: AgentState):
    """聊天节点：调用绑定了工具的 LLM"""
    response = llm_with_tools.invoke(state["messages"])
    return {"messages": [response]}

# 使用 LangGraph 预构建的 ToolNode
tool_node = ToolNode(tools=tools)

# ========== 4. 定义条件函数 ==========
def should_continue(state: AgentState) -> str:
    last_message = state["messages"][-1]
    if hasattr(last_message, "tool_calls") and last_message.tool_calls:
        return "tools"
    return END

# ========== 5. 构建图 ==========
graph_builder = StateGraph(AgentState)

# 添加节点
graph_builder.add_node("chatbot", chatbot)
graph_builder.add_node("tools", tool_node)

# 添加边
graph_builder.add_edge(START, "chatbot")
graph_builder.add_conditional_edges("chatbot", should_continue)
graph_builder.add_edge("tools", "chatbot")

# ========== 6. 编译并运行 ==========
from langgraph.checkpoint.memory import MemorySaver

graph = graph_builder.compile(checkpointer=MemorySaver())
config = {"configurable": {"thread_id": "demo-001"}}

# 测试：天气查询
response = graph.invoke(
    {"messages": [HumanMessage(content="北京今天天气怎么样？")]},
    config=config
)
print(response["messages"][-1].content)

# 测试：数学计算
response = graph.invoke(
    {"messages": [HumanMessage(content="计算 (15 + 27) * 3 等于多少")]},
    config=config
)
print(response["messages"][-1].content)

# 测试：多轮对话（依赖 checkpointer）
response = graph.invoke(
    {"messages": [HumanMessage(content="刚才北京天气怎样来着？")]},
    config=config
)
print(response["messages"][-1].content)
```

### 执行流程追踪

```text
用户输入: "北京今天天气怎么样？"

Step 1: START → chatbot
  LLM 思考: 需要查天气 → 生成 tool_calls: [get_weather("北京")]

Step 2: chatbot → should_continue → "tools"
  发现有 tool_calls → 路由到 tools 节点

Step 3: tools 节点执行
  调用 get_weather("北京") → 返回 "晴天，气温 25°C，湿度 40%"

Step 4: tools → chatbot
  LLM 收到工具结果 → 生成自然语言回复

Step 5: chatbot → should_continue → END
  没有 tool_calls → 结束
```

---

<a id="s07"></a>

## 07 · create_react_agent 预构建助手

> LangGraph 提供了 **create_react_agent** 快速创建标准 ReAct Agent，无需手动建图。

```python
from langgraph.prebuilt import create_react_agent
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# 一行代码创建 ReAct Agent
agent = create_react_agent(
    model=llm,
    tools=[get_weather, calculator],
)

# 直接调用
result = agent.invoke(
    {"messages": [HumanMessage(content="北京天气如何？再算一下 100/7 保留两位小数")]}
)
print(result["messages"][-1].content)
```

**手动建图 vs create_react_agent 对比：**

| 对比项 | 手动建图 | create_react_agent |
|--------|----------|-------------------|
| 代码量 | 30-50 行 | 5-10 行 |
| 灵活性 | 完全自定义节点/边 | 只能用标准 ReAct 模式 |
| 适用场景 | 复杂、非标准流程 | 快速原型、标准 ReAct |
| 可读性 | 图结构清晰可见 | 黑盒，不易调试 |
| 推荐度 | 生产环境推荐 | 学习/原型推荐 |

---

<a id="s08"></a>

## 08 · LangGraph vs LangChain 对比

| 维度 | LangChain (Chain/AgentExecutor) | LangGraph |
|------|-------------------------------|-----------|
| **核心抽象** | Chain（线性链） | Graph（有向图） |
| **流程控制** | 线性，难以循环/分支 | 支持循环、条件分支、并行 |
| **状态管理** | 依赖 Memory 组件，不够灵活 | 内置 State + Reducer 机制 |
| **可观测性** | AgentExecutor 是黑盒 | 每个节点可独立监控/调试 |
| **人工介入** | 不原生支持 | interrupt_before/after |
| **持久化** | 需额外实现 | 内置 Checkpointer |
| **多 Agent** | 需手动编排 | 原生支持子图/多 Agent |
| **学习曲线** | 较低 | 中等（需理解图概念） |
| **定位** | LLM 应用开发框架 | Agent 工作流编排引擎 |
| **关系** | LangGraph 是 LangChain 生态的一部分 | 可独立使用，也可集成 LangChain |

> **总结：** LangChain 解决"如何调用 LLM"，LangGraph 解决"如何编排 Agent 的复杂工作流"。

---

[← 上一篇 · MCP 协议与服务端开发](Day02-MCP协议详解与Server开发.md) · [本单元目录](../../CATALOG.md#unit-24) · [下一篇 · 多 Agent 协作架构 →](Day04-多Agent架构模式.md)
