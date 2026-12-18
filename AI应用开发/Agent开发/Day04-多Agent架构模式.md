# 多 Agent 协作架构

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [24 Agent 工具与协作](../../CATALOG.md#unit-24) · 第 04 课

> **学习目标**　什么情况下应把任务分给多个角色，怎样汇总结果？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 为什么需要多 Agent？](#s01)
- [02 · 四大编排模式](#s02)
- [03 · Supervisor 模式（主管模式）](#s03)
- [04 · Hierarchical 模式（层级模式）](#s04)
- [05 · Pipeline 模式（管道模式）](#s05)
- [06 · Swarm 模式（群体模式）](#s06)
- [07 · 框架对比](#s07)
- [08 · 完整 Supervisor 多 Agent 代码示例](#s08)

</details>

<a id="s01"></a>

## 01 · 为什么需要多 Agent？

### 单 Agent 的局限性

> **单 Agent** 将所有能力集中在一个 LLM 调用中，当任务复杂度增长时会迅速暴露问题。

| 问题 | 说明 |
|------|------|
| **Prompt 膨胀** | 一个 Agent 绑定 20+ 工具，System Prompt 过长导致 LLM 性能下降 |
| **职责模糊** | 所有任务由一个 Agent 处理，决策质量随复杂度线性下降 |
| **调试困难** | 出错时无法定位是哪个环节的问题 |
| **无法并行** | 单 Agent 只能串行处理，效率低 |
| **上下文窗口溢出** | 工具描述 + 历史消息 + 任务指令轻松超过 context window |

```text
单 Agent 困境：

 ┌──────────────────────────────────────────┐
 │              Super Agent                 │
 │                                          │
 │  工具1: 搜索    工具5: 代码生成           │
 │  工具2: 数据库  工具6: 图表绘制           │
 │  工具3: 邮件    工具7: 文件操作           │
 │  工具4: 计算    工具8: API调用  ...       │
 │                                          │
 │  System Prompt: 5000+ tokens             │
 │  决策准确率: ↓↓↓                          │
 └──────────────────────────────────────────┘
```

### 多 Agent 的核心思想

> **分而治之（Divide and Conquer）：** 将复杂任务拆解给多个专业化的 Agent，各司其职。

```text
多 Agent 架构：

         ┌──────────────┐
         │  Supervisor  │  ← 调度员
         └──┬───┬───┬───┘
            │   │   │
     ┌──────┘   │   └──────┐
     ▼          ▼          ▼
 ┌────────┐ ┌────────┐ ┌────────┐
 │搜索Agent│ │分析Agent│ │写作Agent│
 │ 3 tools │ │ 2 tools│ │ 2 tools│
 └────────┘ └────────┘ └────────┘

 每个 Agent 只关注自己的领域，Prompt 精简，决策准确
```

---

<a id="s02"></a>

## 02 · 四大编排模式

> 根据 LangGraph 社区统计，多 Agent 系统的编排模式使用占比如下：

```text
编排模式使用分布：

  Supervisor    ████████████████████████████████████████  38%
  Pipeline      ██████████████████████████               26%
  Hierarchical  ██████████████████████                   22%
  Swarm         ██████████████                           14%

                0%    10%    20%    30%    40%
```

| 模式 | 占比 | 核心特点 | 适用场景 |
|------|------|----------|----------|
| **Supervisor（主管模式）** | 38% | 中心化调度，一个主管分配任务 | 客服系统、任务分发 |
| **Pipeline（管道模式）** | 26% | 固定顺序流水线，逐步传递 | 数据处理、内容生成流水线 |
| **Hierarchical（层级模式）** | 22% | 多层管理，子图嵌套 | 大型企业级系统 |
| **Swarm（群体模式）** | 14% | 去中心化，Agent 之间直接交接 | 自适应对话、灵活路由 |

---

<a id="s03"></a>

## 03 · Supervisor 模式（主管模式）

> **Supervisor 模式**是最主流的多 Agent 编排模式。一个 Supervisor Agent 负责任务分析、子 Agent 选择和结果汇总。

### Supervisor 的五大职责

```text
Supervisor 的五大职责：

  ┌─────────────────────────────────────────────┐
  │               Supervisor                     │
  │                                              │
  │  1. 任务理解 ── 分析用户需求                   │
  │  2. 任务拆解 ── 将大任务分成子任务              │
  │  3. Agent 选择 ── 选择合适的子 Agent           │
  │  4. 结果汇总 ── 整合各 Agent 的输出            │
  │  5. 质量把控 ── 判断是否需要重试或补充          │
  └─────────────────────────────────────────────┘
```

### Supervisor 架构图

```text
完整的 Supervisor 执行流程：

  User: "帮我调研 GPT-5 的最新消息并写一份分析报告"
                │
                ▼
  ┌──────────────────────────┐
  │       Supervisor          │
  │  分析: 需要搜索+分析+写作  │
  │  决策: 先搜索            │
  └──────────┬───────────────┘
             │  dispatch("search_agent")
             ▼
  ┌──────────────────┐
  │  Search Agent    │ ── 调用搜索工具，返回原始信息
  └────────┬─────────┘
           │  结果返回 Supervisor
           ▼
  ┌──────────────────────────┐
  │       Supervisor          │
  │  决策: 搜索完成，分析      │
  └──────────┬───────────────┘
             │  dispatch("analysis_agent")
             ▼
  ┌──────────────────┐
  │  Analysis Agent  │ ── 整理分析，生成结构化报告
  └────────┬─────────┘
           │  结果返回 Supervisor
           ▼
  ┌──────────────────────────┐
  │       Supervisor          │
  │  决策: 任务完成 → FINISH   │
  └──────────┬───────────────┘
             │
             ▼
           END → 返回最终报告给用户
```

### LangGraph 实现 Supervisor 模式

```python
from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage

# ========== 1. 定义 State ==========
class SupervisorState(TypedDict):
    messages: Annotated[list, add_messages]
    next_agent: str          # 下一个要执行的 Agent
    task_status: str         # 任务状态

# ========== 2. 定义子 Agent ==========
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

def search_agent(state: SupervisorState):
    """搜索 Agent：负责信息检索"""
    system = SystemMessage(content=(
        "你是一个专业的搜索助手。根据用户需求搜索相关信息，"
        "返回结构化的搜索结果摘要。"
    ))
    messages = [system] + state["messages"]
    response = llm.invoke(messages)
    return {"messages": [response]}

def analysis_agent(state: SupervisorState):
    """分析 Agent：负责数据分析和报告生成"""
    system = SystemMessage(content=(
        "你是一个数据分析专家。根据提供的信息进行深入分析，"
        "生成结构化的分析报告，包含关键发现和建议。"
    ))
    messages = [system] + state["messages"]
    response = llm.invoke(messages)
    return {"messages": [response]}

# ========== 3. 定义 Supervisor ==========
MEMBERS = ["search_agent", "analysis_agent"]

def supervisor(state: SupervisorState):
    """Supervisor：分析任务并决定下一步"""
    system = SystemMessage(content=f"""你是一个任务调度主管。
可用的子 Agent: {MEMBERS}

根据当前对话状态，决定下一步：
- 如果需要搜索信息，返回 "search_agent"
- 如果需要分析数据，返回 "analysis_agent"
- 如果任务已完成，返回 "FINISH"

请只返回一个选项，不要其他内容。""")

    messages = [system] + state["messages"]
    response = llm.invoke(messages)
    next_agent = response.content.strip()

    return {
        "messages": [response],
        "next_agent": next_agent
    }

# ========== 4. 路由函数 ==========
def supervisor_router(state: SupervisorState) -> str:
    next_agent = state.get("next_agent", "FINISH")
    if next_agent == "FINISH":
        return END
    if next_agent in MEMBERS:
        return next_agent
    return END  # 兜底

# ========== 5. 构建图 ==========
graph_builder = StateGraph(SupervisorState)

# 添加节点
graph_builder.add_node("supervisor", supervisor)
graph_builder.add_node("search_agent", search_agent)
graph_builder.add_node("analysis_agent", analysis_agent)

# 添加边
graph_builder.add_edge(START, "supervisor")
graph_builder.add_conditional_edges("supervisor", supervisor_router)
graph_builder.add_edge("search_agent", "supervisor")    # 子 Agent → 回到 Supervisor
graph_builder.add_edge("analysis_agent", "supervisor")  # 子 Agent → 回到 Supervisor

# 编译
from langgraph.checkpoint.memory import MemorySaver
graph = graph_builder.compile(checkpointer=MemorySaver())
```

---

<a id="s04"></a>

## 04 · Hierarchical 模式（层级模式）

> **层级模式**是 Supervisor 模式的扩展：Supervisor 下面还有 Sub-Supervisor，形成树状管理结构。

### 层级架构图

```text
层级模式：

              ┌───────────────┐
              │ Top Supervisor│
              └───┬───────┬───┘
                  │       │
        ┌─────────┘       └─────────┐
        ▼                           ▼
  ┌───────────────┐          ┌───────────────┐
  │ Research Lead │          │ Writing Lead  │
  │ (Sub-Supvsr) │          │ (Sub-Supvsr)  │
  └──┬────────┬──┘          └──┬─────────┬──┘
     │        │                │         │
     ▼        ▼                ▼         ▼
 ┌──────┐ ┌──────┐       ┌──────┐  ┌──────┐
 │Search│ │Verify│       │Draft │  │Edit  │
 │Agent │ │Agent │       │Agent │  │Agent │
 └──────┘ └──────┘       └──────┘  └──────┘
```

### 子图（Subgraph）实现

> **子图** 是 LangGraph 实现层级模式的核心机制：将一组 Agent 编排为独立的图，作为节点嵌入到上层图中。

```python
# ========== 子图 1：研究团队 ==========
research_builder = StateGraph(SupervisorState)
research_builder.add_node("search_agent", search_agent)
research_builder.add_node("verify_agent", verify_agent)
research_builder.add_node("research_lead", research_lead)

research_builder.add_edge(START, "research_lead")
research_builder.add_conditional_edges("research_lead", research_router)
research_builder.add_edge("search_agent", "research_lead")
research_builder.add_edge("verify_agent", "research_lead")

research_graph = research_builder.compile()

# ========== 子图 2：写作团队 ==========
writing_builder = StateGraph(SupervisorState)
writing_builder.add_node("draft_agent", draft_agent)
writing_builder.add_node("edit_agent", edit_agent)
writing_builder.add_node("writing_lead", writing_lead)

writing_builder.add_edge(START, "writing_lead")
writing_builder.add_conditional_edges("writing_lead", writing_router)
writing_builder.add_edge("draft_agent", "writing_lead")
writing_builder.add_edge("edit_agent", "writing_lead")

writing_graph = writing_builder.compile()

# ========== 顶层图：组合子图 ==========
top_builder = StateGraph(SupervisorState)
top_builder.add_node("top_supervisor", top_supervisor)
top_builder.add_node("research_team", research_graph)   # 子图作为节点
top_builder.add_node("writing_team", writing_graph)     # 子图作为节点

top_builder.add_edge(START, "top_supervisor")
top_builder.add_conditional_edges("top_supervisor", top_router)
top_builder.add_edge("research_team", "top_supervisor")
top_builder.add_edge("writing_team", "top_supervisor")

top_graph = top_builder.compile()
```

---

<a id="s05"></a>

## 05 · Pipeline 模式（管道模式）

> **Pipeline 模式**是最简单的多 Agent 模式：Agent 按**固定顺序**依次执行，前一个的输出是后一个的输入。

### Pipeline 架构图

```text
Pipeline 模式：

  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
  │  Agent A │────▶│  Agent B │────▶│  Agent C │────▶│  Agent D │
  │  数据采集 │     │  数据清洗 │     │  数据分析 │     │  报告生成 │
  └──────────┘     └──────────┘     └──────────┘     └──────────┘

  特点：固定顺序，无条件边，简单可靠
```

### LangGraph 实现

```python
# Pipeline 模式 —— 全部使用固定边
pipeline_builder = StateGraph(AgentState)

pipeline_builder.add_node("collector", data_collector)
pipeline_builder.add_node("cleaner", data_cleaner)
pipeline_builder.add_node("analyzer", data_analyzer)
pipeline_builder.add_node("reporter", report_generator)

# 固定顺序连接 —— 全部用 add_edge
pipeline_builder.add_edge(START, "collector")
pipeline_builder.add_edge("collector", "cleaner")
pipeline_builder.add_edge("cleaner", "analyzer")
pipeline_builder.add_edge("analyzer", "reporter")
pipeline_builder.add_edge("reporter", END)

pipeline = pipeline_builder.compile()
```

**Pipeline 适用场景：**

- 数据 ETL 管道（提取 → 转换 → 加载）
- 内容生成流水线（大纲 → 初稿 → 审校 → 排版）
- 代码审查流水线（静态分析 → 安全扫描 → 代码规范检查）

---

<a id="s06"></a>

## 06 · Swarm 模式（群体模式）

> **Swarm 模式**是去中心化的多 Agent 协作：没有固定的调度者，Agent 之间通过 **Handoff（交接）** 机制直接转移控制权。

### Swarm 架构图

```text
Swarm 模式（去中心化）：

  ┌────────────┐   handoff   ┌────────────┐
  │ Agent 前台 │ ──────────▶ │ Agent 技术 │
  └──────┬─────┘             └──────┬─────┘
         │                          │
    handoff                    handoff
         │                          │
         ▼                          ▼
  ┌────────────┐             ┌────────────┐
  │ Agent 销售 │ ◀────────── │ Agent 售后 │
  └────────────┘   handoff   └────────────┘

  每个 Agent 自主决定是否要 handoff 给其他 Agent
  没有中央调度者
```

### Handoff 机制

> **Handoff** 是 Swarm 模式的核心：一个 Agent 决定自己无法处理当前任务时，主动将控制权交给另一个更合适的 Agent。

```python
from langchain_core.tools import tool

# 定义 Handoff 工具
@tool
def transfer_to_tech_agent():
    """当用户有技术问题时，转接给技术支持 Agent"""
    return "已转接到技术支持 Agent"

@tool
def transfer_to_sales_agent():
    """当用户有购买需求时，转接给销售 Agent"""
    return "已转接到销售 Agent"

@tool
def transfer_to_support_agent():
    """当用户有售后问题时，转接给售后 Agent"""
    return "已转接到售后 Agent"

# 前台 Agent 绑定 handoff 工具
receptionist_llm = llm.bind_tools([
    transfer_to_tech_agent,
    transfer_to_sales_agent,
    transfer_to_support_agent,
])
```

```python
# Swarm 的条件路由实现
def swarm_router(state):
    """根据最后一条消息中的工具调用决定路由"""
    last_msg = state["messages"][-1]
    if not hasattr(last_msg, "tool_calls") or not last_msg.tool_calls:
        return END

    tool_name = last_msg.tool_calls[0]["name"]
    route_map = {
        "transfer_to_tech_agent": "tech_agent",
        "transfer_to_sales_agent": "sales_agent",
        "transfer_to_support_agent": "support_agent",
    }
    return route_map.get(tool_name, END)
```

---

<a id="s07"></a>

## 07 · 框架对比

> 多 Agent 领域有多个框架可选，以下是主流框架对比。

| 框架 | 核心特点 | 编排模式 | 语言 | 优势 | 劣势 |
|------|----------|----------|------|------|------|
| **LangGraph** | 基于图的状态机 | 全部支持 | Python/JS | 灵活、可控、生态丰富 | 学习曲线较陡 |
| **CrewAI** | 角色扮演 Agent 团队 | Supervisor / Pipeline | Python | 简单直观、上手快 | 灵活性不足 |
| **OpenAI Agents SDK** | OpenAI 原生 | Handoff / Swarm | Python | 与 OpenAI 深度集成 | 锁定 OpenAI |
| **Microsoft AutoGen** | 多 Agent 对话 | 自由对话 | Python | 支持 Agent 间对话 | 调试复杂 |
| **Google ADK** | Vertex AI 集成 | Pipeline / Tree | Python | GCP 生态集成 | 生态较新 |
| **Claude Agent SDK** | Subagent 委派 | Supervisor / Subagent | Python | 独立上下文隔离、并发执行、文件系统定义 Agent | Anthropic 生态绑定 |

**选型建议：**

```text
选择框架的决策树：

  需要精细控制工作流？
    ├── 是 → LangGraph
    └── 否 → 需要快速原型？
              ├── 是 → CrewAI
              └── 否 → 只用 OpenAI？
                        ├── 是 → OpenAI Agents SDK
                        └── 否 → 只用 Claude？
                                  ├── 是 → Claude Agent SDK
                                  └── 否 → 需要 Agent 对话？
                                            ├── 是 → AutoGen
                                            └── 否 → Google ADK / 自研
```

### Claude Agent SDK: Subagent 模式

> **Claude Agent SDK** 通过 `Agent` 工具实现子 Agent 委派，主 Agent 自动决定何时调用哪个子 Agent。
> 子 Agent 在独立上下文中运行，互不干扰。

```python
"""Claude Agent SDK: Subagent 模式"""
from claude_agent_sdk import query

# 定义专业化子 Agent
agents = [
    {
        "name": "code-reviewer",
        "description": "审查代码质量、安全性和最佳实践",
        "prompt": "你是一位资深代码审查专家。仔细分析代码，指出问题并给出修改建议。",
        "allowed_tools": ["Read", "Grep", "Glob"]  # 只读权限
    },
    {
        "name": "test-writer",
        "description": "为代码编写单元测试和集成测试",
        "prompt": "你是一位测试工程师。为给定代码编写全面的测试用例。",
        "allowed_tools": ["Read", "Write", "Edit", "Bash"]
    }
]

# 主 Agent 自动决定何时调用哪个子 Agent
result = query(
    prompt="审查 src/auth.py 的代码并补充测试",
    agents=agents,
    allowed_tools=["Read", "Write", "Edit", "Bash", "Agent"]  # Agent 工具启用子Agent
)
```

> **关键特性：**
> - **独立上下文**: 每个子 Agent 在隔离的上下文中运行，不污染主 Agent 状态
> - **并发执行**: 多个子 Agent 可同时运行，提高效率
> - **自动委派**: 主 Agent 通过 `Agent` 工具自动决定何时调用哪个子 Agent
> - **文件系统定义**: 可在 `.claude/agents/` 目录下用 Markdown 文件定义 Agent，版本控制友好

### 共享状态 vs 消息传递

> 多 Agent 系统的通信机制分为两大范式，选择哪种直接影响架构设计。

```text
多 Agent 通信范式对比:

┌──────────────────────────────────────────────────────────┐
│        共享状态 (Shared State)                             │
│                                                          │
│   Agent A ──写入──→ ┌─────────┐ ←──读取── Agent B       │
│                     │  State  │                          │
│   Agent C ──写入──→ └─────────┘ ←──读取── Agent D       │
│                                                          │
│   代表: LangGraph (TypedDict State)                      │
│   优点: 实现简单, 全局可见, 易调试                        │
│   缺点: 紧耦合, 状态冲突风险, 扩展困难                    │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│        消息传递 (Message Passing)                          │
│                                                          │
│   Agent A ──消息──→ Agent B ──消息──→ Agent C            │
│      ↑                                   │               │
│      └────────────消息─────────────────┘               │
│                                                          │
│   代表: A2A, AutoGen, Claude Agent SDK Subagents         │
│   优点: 松耦合, 独立扩展, 跨网络分布                      │
│   缺点: 实现复杂, 调试困难, 消息丢失风险                  │
└──────────────────────────────────────────────────────────┘
```

| 维度 | 共享状态 | 消息传递 |
|------|---------|---------|
| 代表框架 | LangGraph | A2A, AutoGen |
| 耦合度 | 紧耦合 | 松耦合 |
| 适合 | 单进程多 Agent | 分布式多 Agent |
| 调试 | 容易（状态可检查） | 困难（需要消息追踪） |
| 扩展性 | 受限于单进程 | 可跨网络分布 |

---

<a id="s08"></a>

## 08 · 完整 Supervisor 多 Agent 代码示例

> 以下是一个完整的技术问答系统，包含搜索 Agent 和分析 Agent，由 Supervisor 协调。

```python
"""
完整示例：Supervisor 多 Agent 技术问答系统

架构：
  Supervisor
    ├── Search Agent  (信息检索)
    └── Analysis Agent (深度分析)
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.checkpoint.memory import MemorySaver
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage
from langchain_core.tools import tool

# ==========================================
# 1. 定义工具
# ==========================================

@tool
def web_search(query: str) -> str:
    """搜索互联网获取最新信息"""
    # 模拟搜索结果
    results = {
        "LangGraph": "LangGraph 是 LangChain 团队开发的 Agent 编排框架，基于有向图...",
        "GPT-5": "OpenAI 预计 2025 年发布 GPT-5，将支持更长的上下文窗口...",
        "AI Agent": "AI Agent 是能够自主决策和执行任务的智能系统...",
    }
    for key, value in results.items():
        if key.lower() in query.lower():
            return value
    return f"搜索 '{query}' 的结果：暂无相关信息"

@tool
def technical_analysis(topic: str) -> str:
    """对技术话题进行深度分析"""
    return f"关于 {topic} 的技术分析：这是一个重要的技术方向，需要从架构、性能、生态三个维度评估..."

# ==========================================
# 2. 定义 State
# ==========================================

class MultiAgentState(TypedDict):
    messages: Annotated[list, add_messages]
    next_agent: str
    iteration: int

# ==========================================
# 3. 初始化 LLM
# ==========================================

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# ==========================================
# 4. 定义 Supervisor 节点
# ==========================================

AGENT_MEMBERS = ["search_agent", "analysis_agent"]

def supervisor_node(state: MultiAgentState):
    """Supervisor：分析任务并路由到合适的子 Agent"""

    system_prompt = f"""你是一个智能任务调度主管。

可用的子 Agent:
- search_agent: 负责搜索和检索信息，当需要获取最新资料时使用
- analysis_agent: 负责深度分析和总结，当需要分析已有信息时使用

根据当前对话历史，决定下一步行动：
1. 如果需要搜索信息 → 输出: search_agent
2. 如果已有足够信息需要分析 → 输出: analysis_agent
3. 如果任务已经完成 → 输出: FINISH

规则：
- 每次只输出一个选项
- 不要输出其他内容
- 最多执行 3 轮后必须 FINISH"""

    messages = [SystemMessage(content=system_prompt)] + state["messages"]
    response = llm.invoke(messages)

    next_agent = response.content.strip().lower()

    # 迭代次数保护
    current_iter = state.get("iteration", 0) + 1
    if current_iter > 3:
        next_agent = "FINISH"

    return {
        "messages": [AIMessage(content=f"[Supervisor 决策] 下一步: {next_agent}")],
        "next_agent": next_agent,
        "iteration": current_iter
    }

# ==========================================
# 5. 定义子 Agent 节点
# ==========================================

search_llm = llm.bind_tools([web_search])

def search_agent_node(state: MultiAgentState):
    """Search Agent：使用搜索工具检索信息"""
    system = SystemMessage(content=(
        "你是一个专业的信息检索助手。"
        "使用 web_search 工具搜索用户需要的信息。"
        "将搜索结果整理为清晰的摘要。"
    ))
    messages = [system] + state["messages"]
    response = search_llm.invoke(messages)
    return {"messages": [response]}

analysis_llm = llm.bind_tools([technical_analysis])

def analysis_agent_node(state: MultiAgentState):
    """Analysis Agent：对信息进行深度分析"""
    system = SystemMessage(content=(
        "你是一个技术分析专家。"
        "根据已有的对话信息进行深度分析。"
        "生成结构化的分析报告，包含要点、优劣势和建议。"
    ))
    messages = [system] + state["messages"]
    response = analysis_llm.invoke(messages)
    return {"messages": [response]}

# ==========================================
# 6. 定义路由函数
# ==========================================

def route_supervisor(state: MultiAgentState) -> str:
    """根据 Supervisor 决策路由到对应的子 Agent"""
    next_agent = state.get("next_agent", "FINISH")

    if next_agent in ("finish", "FINISH"):
        return END
    if next_agent == "search_agent":
        return "search_agent"
    if next_agent == "analysis_agent":
        return "analysis_agent"
    return END

# ==========================================
# 7. 构建图
# ==========================================

builder = StateGraph(MultiAgentState)

# 添加节点
builder.add_node("supervisor", supervisor_node)
builder.add_node("search_agent", search_agent_node)
builder.add_node("analysis_agent", analysis_agent_node)

# 添加边
builder.add_edge(START, "supervisor")
builder.add_conditional_edges("supervisor", route_supervisor)
builder.add_edge("search_agent", "supervisor")
builder.add_edge("analysis_agent", "supervisor")

# 编译
multi_agent_graph = builder.compile(checkpointer=MemorySaver())

# ==========================================
# 8. 运行测试
# ==========================================

def run_query(question: str, thread_id: str = "test-001"):
    """运行多 Agent 问答"""
    config = {"configurable": {"thread_id": thread_id}}
    result = multi_agent_graph.invoke(
        {"messages": [HumanMessage(content=question)], "iteration": 0},
        config=config
    )

    # 提取最终回答
    print(f"\n{'='*60}")
    print(f"问题: {question}")
    print(f"{'='*60}")
    for msg in result["messages"]:
        role = msg.__class__.__name__
        print(f"[{role}] {msg.content[:200]}")
    print(f"{'='*60}\n")

# 测试用例
if __name__ == "__main__":
    run_query("LangGraph 是什么？有什么优势？请搜索后给我分析报告")
    run_query("帮我对比 LangGraph 和 CrewAI 的异同", thread_id="test-002")
```

---

[← 上一篇 · LangGraph 状态与工作流](Day03-LangGraph核心概念与开发实战.md) · [本单元目录](../../CATALOG.md#unit-24) · [下一篇 · A2A 协议与跨框架协作 →](Day05-A2A协议与跨框架协作.md)
