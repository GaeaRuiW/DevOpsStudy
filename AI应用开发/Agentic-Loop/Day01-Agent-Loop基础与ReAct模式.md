# ReAct 推理与行动循环

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [25 Agent 执行循环](../../CATALOG.md#unit-25) · 第 01 课

> **学习目标**　一次工具返回的观察结果如何影响下一次行动？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · Anthropic Agentic Systems 框架总览](#s01)
- [02 · 什么是 Agent Loop](#s02)
- [03 · ReAct 模式深度解析 (Yao et al., 2022)](#s03)
- [04 · 从零实现 ReAct](#s04)
- [05 · 循环控制机制](#s05)
- [06 · ReAct 的常见失败模式](#s06)
- [07 · ReAct 在 LangGraph 中的实现](#s07)
- [08 · 知识图谱总结](#s08)

</details>

<a id="s01"></a>

## 01 · Anthropic Agentic Systems 框架总览

> **核心文献**: Anthropic, *"Building Effective Agents"* (2024.12)
> **核心定义**: Agent = LLM 在循环中自主使用工具 ("LLMs autonomously using tools in a loop")

### Agentic Systems: Workflow vs Agent

Anthropic 将所有 LLM 驱动的系统统称为 **Agentic Systems**（智能体系统），并做出了一个关键区分：

| 类型 | 定义 | 控制流 | 特点 |
|------|------|--------|------|
| **Workflow** (工作流) | LLM 和工具通过**预定义代码路径**编排 | 开发者决定 | 可预测、可调试、成本可控 |
| **Agent** (智能体) | LLM **动态自主**决定流程和工具使用 | 模型决定 | 灵活但成本高、需要信任模型决策 |

```
Anthropic 的黄金法则：

  "找到最简单的可行方案，只在必要时增加复杂度。
   这可能意味着根本不需要构建 Agentic System。"

  决策路径：
  单次 LLM 调用 (够用吗？) → 是 → 就用它
                              ↓ 否
  Workflow (五大模式够用吗？) → 是 → 用 Workflow
                               ↓ 否
  Agent (需要动态决策？)     → 是 → 用 Agent
```

> **实践启示**: 在工程中，不要一上来就造 Agent。先问自己："一次 LLM 调用能解决吗？"
> 如果不能，"用 Workflow 编排几次调用能解决吗？" 只有在任务的分支结构**无法预先穷举**时，
> 才需要升级为真正的 Agent，让 LLM 自主控制流程。

### 基础积木：Augmented LLM（增强型 LLM）

所有 Agentic System 的基础构建块不是裸 LLM，而是 **Augmented LLM**：

```
Augmented LLM = LLM + Retrieval(检索) + Tools(工具) + Memory(记忆)
```

```
                    ┌─────────────┐
                    │  Retrieval  │
                    │  (检索/RAG)  │
                    └──────┬──────┘
                           │
                           ▼
  ┌──────────┐     ┌──────────────┐     ┌──────────┐
  │  Memory  │────▶│     LLM      │◀────│  Tools   │
  │  (记忆)   │     │  (大语言模型)  │     │  (工具)   │
  └──────────┘     └──────────────┘     └──────────┘
                           │
                           ▼
                      Response
```

- **Retrieval (检索)**: 从知识库 / 向量数据库中拉取相关上下文 (RAG)
- **Tools (工具)**: 让 LLM 能调用外部 API、数据库、计算器等
- **Memory (记忆)**: 跨轮次维持状态，包括短期（对话历史）和长期（持久化存储）

> **关键理解**: 本系列所有课程中出现的 "LLM"，实际上都是指 **Augmented LLM**。
> 没有增强能力的裸 LLM 只是一个补全引擎，增强后才具备构建 Agent 的资格。

### Anthropic 五大 Workflow 模式 + Agent 模式

Anthropic 在生产实践中总结了五种 **Workflow** 模式和一种 **Agent** 模式，按复杂度递增排列：

| # | 模式 | 架构 | 适用场景 | 本系列覆盖 |
|---|------|------|----------|-----------|
| 1 | **Prompt Chaining** (提示链) | A → B → C (顺序, 带验证门) | 可分解为固定步骤的任务 | 25.02 补充 |
| 2 | **Routing** (路由) | 分类器 → 分发到专用路径 | 输入类型多样, 需不同处理策略 | 25.02 补充 |
| 3 | **Parallelization** (并行化) | 输入 → [A,B,C] → 合并 | 独立子任务并行 / 投票聚合 | 25.02 §7 |
| 4 | **Orchestrator-Workers** | 编排器 → 动态拆任务 → 工人执行 → 综合 | 任务不可预先分解 | 25.02 (Plan-and-Execute) |
| 5 | **Evaluator-Optimizer** | 生成器 ⇄ 评估器 (循环) | 有明确评估标准 | 25.03 (Reflection) |
| 6 | **Autonomous Agent** | LLM + Tools in a loop | 开放式问题, 需动态决策 | **25.01 (ReAct)** ← 本节 |

> **关键洞察**: 大多数生产级 "AI Agent" 实际上是 Workflow，不是真正的 Agent。
> Workflow 可预测、可调试、成本低。真正的 Agent 灵活但昂贵且脆弱。
> **先用 Workflow，只在任务的分支结构无法预先穷举时才升级为 Agent。**

```
复杂度递增 →
┌──────────┐  ┌───────────┐  ┌────────────┐  ┌───────────────┐  ┌──────────────┐  ┌──────────┐
│ Prompt   │→│ Routing   │→│ Parallel   │→│ Orchestrator- │→│ Evaluator-   │→│ Agent    │
│ Chaining │  │           │  │ ization    │  │ Workers       │  │ Optimizer    │  │ (Loop)   │
└──────────┘  └───────────┘  └────────────┘  └───────────────┘  └──────────────┘  └──────────┘
  Workflow ◄──────────────────────────────────────────────────────────────────►  Agent
  (预定义路径)                                                                    (LLM 自主)
```

> **本节课定位**: 我们从最右端——**Autonomous Agent (ReAct Loop)** 开始学起，
> 因为理解了 Agent Loop 的内核，才能更好地理解 Workflow 模式为什么能用更简单的方式解决大部分问题。

---

<a id="s02"></a>

## 02 · 什么是 Agent Loop

### 核心洞察：Agent = while 循环 + LLM + 工具

传统 LLM 调用是**一次性的**——输入 prompt，返回 response，结束。
Agent 的本质突破在于：**把 LLM 放进一个循环里**，让它能够反复思考、调用工具、观察结果，直到任务完成。

```
最简公式:  Agent = while loop + LLM + Tools
```

### 最简 Agent Loop 伪代码

```python
def agent_loop(user_query, tools, max_steps=10):
    """最简 Agent Loop —— 所有复杂 Agent 框架的内核"""
    messages = [{"role": "user", "content": user_query}]

    for step in range(max_steps):
        # ---- Think: LLM 决定下一步 ----
        response = llm.chat(messages)

        # ---- 判断是否结束 ----
        if not response.tool_calls:
            return response.content        # 直接回复 → 循环终止

        # ---- Act: 执行工具 ----
        for tool_call in response.tool_calls:
            result = execute_tool(tool_call)

            # ---- Observe: 将工具结果送回 LLM ----
            messages.append({"role": "tool", "content": result})

    return "达到最大步数，任务未完成"
```

> **关键理解**: 这 20 行代码就是 LangChain、LangGraph、AutoGen 等所有 Agent 框架的核心内核。
> 框架只是在此基础上增加了**状态管理**、**流式输出**、**错误处理**等工程能力。

### 每轮迭代的三个阶段: Think → Act → Observe

| 阶段 | 执行者 | 说明 |
|------|--------|------|
| **Think** (思考) | LLM | 分析当前状态，决定下一步行动 |
| **Act** (行动) | 工具/代码 | 执行 LLM 选择的工具调用 |
| **Observe** (观察) | LLM | 接收工具返回结果，更新理解 |

### Agent Loop ASCII 示意图

```
          User Query → Messages List
                          │
        ┌─────── while step < max_steps ────────┐
        │                 ▼                      │
        │   ┌──────────────────────────┐         │
        │   │   THINK: LLM 生成响应     │         │
        │   └────────────┬─────────────┘         │
        │         ┌──────┴──────┐                │
        │         │ tool_calls? │                 │
        │         └──────┬──────┘                │
        │      No /            \ Yes             │
        │  ┌───▼─────┐   ┌─────▼──────────┐     │
        │  │返回最终   │   │ ACT: 执行工具   │     │
        │  │回复(终止) │   └─────┬──────────┘     │
        │  └─────────┘         │                 │
        │               ┌──────▼──────────┐      │
        │               │OBSERVE: 结果     │      │
        │               │追加到 messages   │      │
        │               └──────┬──────────┘      │
        │                      │                 │
        └──────────────────────┘                 │
        └────────────────────────────────────────┘
```

---

<a id="s03"></a>

## 03 · ReAct 模式深度解析 (Yao et al., 2022)

### 论文起源与核心贡献

ReAct 出自论文 *"ReAct: Synergizing Reasoning and Acting in Language Models"*（Yao et al., 2022）。

核心贡献：**将推理(Reasoning)和行动(Acting)交织在一起**，让 LLM 在每一步都先 "想一想"，再 "做一下"，然后 "看一看结果"。

### Thought-Action-Observation 循环详解

```
Thought 1: 我需要查找今天北京的天气
Action 1:  search("北京 今天 天气")
Observation 1: 北京今天晴，最高温度 28°C，最低 18°C

Thought 2: 用户还问了穿衣建议，28°C 应该穿轻薄衣物
Action 2:  finish("北京今天晴，28°C/18°C，建议穿短袖或轻薄衬衫")
```

- **Thought**: LLM 的推理过程（对人类可见，增强可解释性）
- **Action**: 调用工具或返回最终答案
- **Observation**: 工具返回的结果（来自外部世界的反馈）

### 为什么交织推理与行动更好？

| 方式 | 推理 | 行动 | 问题 |
|------|------|------|------|
| **Act-only** | 无 | 有 | 盲目调用工具，不知道为什么调 |
| **Think-only (CoT)** | 有 | 无 | 只在脑子里想，不与外界交互，容易幻觉 |
| **ReAct** | 有 | 有 | 每步都有推理支撑，行动结果又校正推理 |

> **核心洞察**: Think-only 容易产生幻觉（因为没有事实验证），Act-only 容易选错工具（因为没有推理）。
> ReAct 让推理和行动互相校正，形成正反馈循环。

### ReAct 完整执行 Trace

```
用户问题: "比较 Python 3.12 和 3.13 的主要区别，并告诉我哪个更适合生产环境"

─── Step 1 ───────────────────────────────────────────────
Thought 1: 我需要先查询 Python 3.12 的主要特性
Action 1:  search("Python 3.12 new features changelog")
Observation 1: Python 3.12 特性: 改进的错误消息、f-string 改进、
              typing 改进、per-interpreter GIL (实验性)...

─── Step 2 ───────────────────────────────────────────────
Thought 2: 现在需要查询 Python 3.13 的主要特性
Action 2:  search("Python 3.13 new features changelog")
Observation 2: Python 3.13 特性: 改进的交互式解释器、实验性 JIT、
              实验性 free-threaded 模式、移除 dead batteries...

─── Step 3 ───────────────────────────────────────────────
Thought 3: 现在我有了两个版本的信息。对于生产环境，稳定性最重要。
           Python 3.12 已经成熟，3.13 的 JIT 和 free-threaded
           还是实验性的。我可以给出建议了。
Action 3:  finish("Python 3.12 vs 3.13 对比: ...")
```

---

<a id="s04"></a>

## 04 · 从零实现 ReAct

### 完整 Python 代码：带工具的 ReAct Agent

```python
import json
import openai

client = openai.OpenAI()

# ---- 工具定义 ----
def search(query: str) -> str:
    """模拟搜索工具"""
    fake_db = {
        "Python 最新版本": "Python 3.13.1，发布于 2024年12月",
        "LangGraph 是什么": "LangGraph 是 LangChain 团队开发的 Agent 编排框架",
    }
    for key, value in fake_db.items():
        if key in query:
            return value
    return f"未找到关于 '{query}' 的结果"

def calculator(expression: str) -> str:
    """安全计算器"""
    try:
        result = eval(expression, {"__builtins__": {}}, {})
        return str(result)
    except Exception as e:
        return f"计算错误: {e}"

TOOLS = {
    "search": search,
    "calculator": calculator,
}

# ---- OpenAI Function Calling 工具定义 ----
TOOL_SCHEMAS = [
    {
        "type": "function",
        "function": {
            "name": "search",
            "description": "搜索信息。输入搜索关键词，返回相关信息。",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "搜索关键词"}
                },
                "required": ["query"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "calculator",
            "description": "数学计算器。输入数学表达式，返回计算结果。",
            "parameters": {
                "type": "object",
                "properties": {
                    "expression": {"type": "string", "description": "数学表达式"}
                },
                "required": ["expression"]
            }
        }
    }
]

# ---- ReAct System Prompt ----
SYSTEM_PROMPT = """你是一个有帮助的 AI 助手。
你可以使用工具来帮助回答问题。
在调用工具前，先思考为什么需要这个工具。
在获得工具结果后，分析结果并决定下一步。
当你有足够信息回答用户问题时，直接回复。"""

def react_agent(user_query: str, max_steps: int = 6) -> str:
    """完整的 ReAct Agent 实现"""
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": user_query}
    ]

    for step in range(1, max_steps + 1):
        print(f"\n{'='*50}")
        print(f"Step {step}/{max_steps}")
        print(f"{'='*50}")

        # ---- THINK: LLM 决策 ----
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=messages,
            tools=TOOL_SCHEMAS,
            tool_choice="auto",
        )
        msg = response.choices[0].message
        messages.append(msg)

        # ---- 无工具调用 → 任务完成 ----
        if not msg.tool_calls:
            print(f"[最终回复]: {msg.content}")
            return msg.content

        # ---- ACT: 执行工具 ----
        for tool_call in msg.tool_calls:
            func_name = tool_call.function.name
            func_args = json.loads(tool_call.function.arguments)
            print(f"[调用工具]: {func_name}({func_args})")

            # 执行工具
            tool_func = TOOLS.get(func_name)
            if tool_func:
                result = tool_func(**func_args)
            else:
                result = f"未知工具: {func_name}"

            print(f"[工具结果]: {result}")

            # ---- OBSERVE: 将结果送回 ----
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result,
            })

    return "达到最大步数限制，任务未完成。"

# ---- 使用示例 ----
if __name__ == "__main__":
    answer = react_agent("Python 最新版本是什么？它的版本号乘以 2 等于多少？")
    print(f"\n最终答案: {answer}")
```

### 经典 ReAct vs 现代 Function Calling 对比

| 维度 | 经典 ReAct (文本解析) | 现代 Function Calling |
|------|----------------------|----------------------|
| **输出格式** | Thought: ... Action: ... | JSON tool_calls |
| **解析方式** | 正则表达式 / 字符串分割 | SDK 自动解析 |
| **可靠性** | 低（LLM 可能格式错误） | 高（结构化输出） |
| **可解释性** | 高（Thought 可见） | 中（推理在内部） |
| **推荐** | 学习用 | 生产用 |

---

<a id="s05"></a>

## 05 · 循环控制机制

Agent Loop 最危险的问题：**无限循环**。没有控制的 Agent 可能永远不停下来。

### 五大控制手段

```python
class AgentLoopController:
    """Agent Loop 控制器 —— 防止失控"""

    def __init__(
        self,
        max_steps: int = 10,           # 1. 最大步数
        max_tokens_budget: int = 50000, # 2. Token 总预算
        max_tool_calls_per_step: int = 3, # 3. 每步最大工具调用数
        tool_timeout_seconds: int = 30,  # 4. 单工具超时
        max_consecutive_errors: int = 3,  # 5. 连续错误阈值
    ):
        self.max_steps = max_steps
        self.max_tokens_budget = max_tokens_budget
        self.max_tool_calls_per_step = max_tool_calls_per_step
        self.tool_timeout_seconds = tool_timeout_seconds
        self.max_consecutive_errors = max_consecutive_errors

        self.tokens_used = 0
        self.consecutive_errors = 0

    def should_continue(self, step: int, tool_calls_count: int) -> tuple[bool, str]:
        """判断是否应该继续循环"""
        if step >= self.max_steps:
            return False, f"达到最大步数 {self.max_steps}"

        if self.tokens_used >= self.max_tokens_budget:
            return False, f"Token 预算耗尽 ({self.tokens_used}/{self.max_tokens_budget})"

        if tool_calls_count > self.max_tool_calls_per_step:
            return False, f"单步工具调用过多 ({tool_calls_count})"

        if self.consecutive_errors >= self.max_consecutive_errors:
            return False, f"连续错误过多 ({self.consecutive_errors})"

        return True, "继续"

    def on_success(self):
        self.consecutive_errors = 0

    def on_error(self):
        self.consecutive_errors += 1

    def add_tokens(self, count: int):
        self.tokens_used += count
```

### 优雅降级策略

```
当 Agent 达到限制时，不应该直接崩溃，而应该：

1. max_steps 达到  → 返回当前已有的部分结果 + 说明未完成
2. token 预算耗尽  → 压缩历史上下文，继续尝试 (或切换小模型)
3. 工具连续失败   → 跳过该工具，用 LLM 知识代替
4. 超时           → 返回超时前已获得的信息
```

---

<a id="s06"></a>

## 06 · ReAct 的常见失败模式

### 工具选择错误

```
用户: "帮我计算 2+3"
Thought: 我需要搜索 2+3 的结果    ← 错误！应该用 calculator
Action: search("2+3")
Observation: 未找到结果
```

**解决方案**: 在工具描述中写清楚使用场景；在 system prompt 中添加工具选择指导。

### 观察误解

```
Observation: "Python 3.12 发布于 2023 年 10 月"
Thought: Python 的最新版本是 3.12    ← 可能已过时
```

**解决方案**: 在 observation 中包含时间戳；提示 LLM 考虑信息时效性。

### 死循环

```
Step 1: search("X") → 没找到
Step 2: search("X") → 没找到     ← 重复同样操作！
Step 3: search("X") → 没找到
...
```

**解决方案**: 检测重复的 action，强制 Agent 换策略。

```python
def detect_loop(actions_history: list[str], window: int = 3) -> bool:
    """检测 Agent 是否陷入循环"""
    if len(actions_history) < window:
        return False
    recent = actions_history[-window:]
    return len(set(recent)) == 1  # 最近 N 步完全相同
```

---

<a id="s07"></a>

## 07 · ReAct 在 LangGraph 中的实现

### create_react_agent 的内部结构

```python
from langgraph.prebuilt import create_react_agent
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

@tool
def search(query: str) -> str:
    """搜索互联网信息"""
    return f"搜索结果: {query} 的相关信息..."

@tool
def calculator(expression: str) -> str:
    """数学计算"""
    return str(eval(expression))

llm = ChatOpenAI(model="gpt-4o-mini")
agent = create_react_agent(llm, tools=[search, calculator])

# 运行
result = agent.invoke({"messages": [("user", "Python 3.13 发布日期？")]})
```

### ReAct → Graph 映射

```
create_react_agent 本质上创建了这样一个图:

    ┌────────────┐
    │  agent     │ ← LLM 节点(Think)
    │  (LLM)     │
    └─────┬──────┘
          │
    ┌─────▼──────┐     tool_calls?
    │ should_     │────── No ──→ END
    │ continue    │
    └─────┬──────┘
          │ Yes
    ┌─────▼──────┐
    │   tools    │ ← 工具节点(Act + Observe)
    │ (execute)  │
    └─────┬──────┘
          │
          └──→ 回到 agent 节点
```

> **核心映射关系**:
> - `agent` 节点 = Think 阶段（LLM 生成 thought + action）
> - `tools` 节点 = Act + Observe 阶段（执行工具，结果回传）
> - conditional edge = 判断是否有 tool_calls（控制循环终止）

---

<a id="s08"></a>

## 08 · 知识图谱总结

```
25.01: Agent Loop 基础与 ReAct
         │
         ├── Agent Loop 核心 = while + LLM + Tools
         │         │
         │         ├── Think → Act → Observe 循环
         │         └── 控制: max_steps / token budget / 超时
         │
         ├── ReAct 模式 (Yao 2022)
         │         │
         │         ├── Thought-Action-Observation 交织
         │         ├── 比 CoT 更准确 (有工具验证)
         │         └── 比 Act-only 更可靠 (有推理支撑)
         │
         └── 连接后续课程
                   │
                   ├──→ 25.02: 当 ReAct 不够时 → Plan-and-Execute
                   ├──→ 25.03: 当结果不够好时 → Reflection 自我改进
                   └──→ 25.04: 组合模式 + 生产实践
```

---

[← 上一篇 · 上下文管理与 Agent 部署](../Agent开发/Day07-上下文工程与Agent生产部署.md) · [本单元目录](../../CATALOG.md#unit-25) · [下一篇 · Plan-and-Execute 任务规划 →](Day02-Plan-and-Execute模式.md)
