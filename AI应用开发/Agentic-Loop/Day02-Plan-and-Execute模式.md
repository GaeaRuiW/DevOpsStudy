# Plan-and-Execute 任务规划

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [25 Agent 执行循环](../../CATALOG.md#unit-25) · 第 02 课

> **学习目标**　执行过程偏离计划时，何时需要重新规划？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · Anthropic Workflow 基础模式](#s01)
- [02 · 为什么需要 Plan-and-Execute（ReAct 的局限性）](#s02)
- [03 · 核心架构](#s03)
- [04 · 计划的表示方式](#s04)
- [05 · 动态重规划 (Dynamic Replanning)](#s05)
- [06 · 完整 LangGraph 实现](#s06)
- [07 · Plan-and-Execute vs ReAct 对比](#s07)
- [08 · 并行执行](#s08)
- [09 · 2025-2026 趋势](#s09)
- [10 · 知识图谱总结](#s10)

</details>

<a id="s01"></a>

## 01 · Anthropic Workflow 基础模式

> 在进入 Plan-and-Execute 之前，先补充 Anthropic 总结的两种最基础的 Workflow 模式。
> 它们是所有复杂编排的构建基块——大量生产系统只用这两种就够了。

### Prompt Chaining (提示链)

**定义**: 将任务分解为**固定的顺序步骤**, 每个 LLM 调用处理上一个的输出。步骤之间可加入程序化**验证门 (Gate)**, 确保中间结果质量。

```
Prompt Chaining 工作流:

  Input → [ LLM Step 1 ] → Gate ✓ → [ LLM Step 2 ] → Gate ✓ → [ LLM Step 3 ] → Output
                              │                           │
                              ✗ 回退/终止                  ✗ 回退/终止
```

**适用场景**: 任务可以清晰分解为固定步骤; 不需要动态决策; 用确定性代码连接各步骤。

```python
def prompt_chain(input_text, steps: list[str]):
    """Prompt Chaining: 顺序执行, 带验证门"""
    result = input_text
    for i, step_prompt in enumerate(steps):
        result = llm_call(f"{step_prompt}\n\n输入:\n{result}")
        # 验证门(Gate): 可在此检查中间结果
        if not validate(result):
            raise ValueError(f"Step {i+1} 验证失败")
    return result

# 示例: 文档翻译流水线
steps = [
    "将以下中文文档翻译为英文",
    "检查翻译的专业术语是否准确，如有问题请修正",
    "将翻译结果格式化为 Markdown"
]
result = prompt_chain(document, steps)
```

**典型用例**: 文档翻译流水线 (翻译→审校→格式化), 代码生成→审查→优化

### Routing (路由)

**定义**: 先用**分类器** (LLM 或规则) 判断输入类型, 然后分发到专门的处理路径。每条路径可以使用不同的提示词甚至不同的模型。

```
Routing 工作流:

                          ┌→ [ Handler A: 技术问题 ] ─→ ┐
  Input → [ Classifier ] ─┼→ [ Handler B: 账单问题 ] ─→ ┼→ Output
                          └→ [ Handler C: 功能咨询 ] ─→ ┘
```

**适用场景**: 输入类型多样, 不同类型需要不同的提示词或模型; 需要关注点分离以提高质量。

```python
def route(input_text, routes: dict[str, str]):
    """Routing: 分类后分发到专用处理器"""
    # 1. 分类
    route_names = list(routes.keys())
    classification = llm_call(
        f"将以下输入分类到 {route_names} 之一。只返回类别名。\n\n输入: {input_text}"
    )
    selected = classification.strip()

    # 2. 分发到专用 prompt
    if selected in routes:
        return llm_call(f"{routes[selected]}\n\n输入: {input_text}")
    return llm_call(f"处理以下输入:\n{input_text}")  # fallback

# 示例: 客服工单分类
routes = {
    "技术问题": "你是一位技术支持专家，请提供详细的排障步骤...",
    "账单问题": "你是一位账单专员，请核实费用并提供解决方案...",
    "功能咨询": "你是一位产品顾问，请介绍相关功能..."
}
answer = route(user_message, routes)
```

**典型用例**: 客服工单分类, 多模型路由 (简单问题用小模型, 复杂问题用大模型)

> **Anthropic 定位**: Prompt Chaining 和 Routing 是最简单也最常用的 Workflow 模式。
> 大量生产系统其实只用这两种模式就够了——不需要 Agent。

---

<a id="s02"></a>

## 02 · 为什么需要 Plan-and-Execute（ReAct 的局限性）

### ReAct 是反应式的

ReAct 的工作方式是"走一步看一步"——每次只考虑**当前这一步**该做什么，没有全局规划。

```
ReAct 处理复杂任务时的问题:

用户: "帮我写一篇对比 React、Vue、Angular 的技术博客"

Step 1: search("React 特性")         ← 想到什么搜什么
Step 2: search("Vue 特性")           ← 没有全局计划
Step 3: search("Angular 特性")
Step 4: 开始写文章...                 ← 等等，要不要加性能对比？
Step 5: search("React vs Vue 性能")  ← 走回头路
Step 6: 重写文章...                   ← 效率低下
```

> **核心问题**: ReAct 缺少"大局观"，对于需要多步骤协调的复杂任务，效率低、容易遗漏。

### 类比理解

```
ReAct     ≈ 在陌生城市随便走，遇到岔路再想往哪拐
Plan-Exec ≈ 先打开 GPS 规划好路线，然后按路线走，遇到堵车再重新规划

ReAct     适合: 简单问答、单步工具调用、探索性任务
Plan-Exec 适合: 多步骤报告、数据分析流水线、复杂研究任务
```

---

<a id="s03"></a>

## 03 · 核心架构

### 三个核心角色

| 角色 | 职责 | 类比 |
|------|------|------|
| **Planner (规划者)** | 生成分步计划 | 项目经理制定计划 |
| **Executor (执行者)** | 执行单个步骤 | 工程师完成具体任务 |
| **Replanner (重规划者)** | 根据执行结果调整计划 | 项目经理根据进展调整 |

### 架构 ASCII 图

```
  User Query → PLANNER (生成计划)
                   │
          Plan: [Step1, Step2, Step3, Step4]
                   │
     ┌─────────────┼──────────────────────────────┐
     │             ▼                              │
     │   ┌────────────────┐                       │
     │   │  EXECUTOR      │  ← 执行当前步骤        │
     │   │ (执行 Step N)   │  (可以是 ReAct Agent)  │
     │   └────────┬───────┘                       │
     │            ▼                               │
     │   ┌────────────────┐                       │
     │   │  REPLANNER     │  ← 需要重新规划?       │
     │   └────────┬───────┘                       │
     │     继续执行 / 重规划 → 回到 PLANNER         │
     │       │                                    │
     └───────┘                                    │
     └────────────────────────────────────────────┘
                   │
          所有步骤完成 → 最终响应
```

> **Anthropic 对标**: Plan-and-Execute 模式对应 Anthropic 五大模式中的 **Orchestrator-Workers**。
> 关键区别：固定计划版本是 **Workflow**（代码路径预定义），动态重规划版本更接近 **Agent**（LLM 自主控制流程）。

---

<a id="s04"></a>

## 04 · 计划的表示方式

### 最简方式：步骤列表

```python
plan = [
    "Step 1: 搜索 React 的核心特性和最新版本信息",
    "Step 2: 搜索 Vue 的核心特性和最新版本信息",
    "Step 3: 搜索 Angular 的核心特性和最新版本信息",
    "Step 4: 从性能、学习曲线、生态系统三个维度进行对比",
    "Step 5: 撰写总结和推荐建议",
]
```

### 结构化计划（推荐：Pydantic 模型）

```python
from pydantic import BaseModel, Field
from typing import Literal

class PlanStep(BaseModel):
    """计划中的单个步骤"""
    id: int = Field(description="步骤编号")
    description: str = Field(description="步骤描述")
    depends_on: list[int] = Field(default=[], description="依赖的前置步骤ID")
    tool_hint: str | None = Field(default=None, description="建议使用的工具")

class Plan(BaseModel):
    """完整的执行计划"""
    goal: str = Field(description="最终目标")
    steps: list[PlanStep] = Field(description="执行步骤列表")
    estimated_complexity: Literal["low", "medium", "high"] = Field(
        description="预估复杂度"
    )
```

### 用 LLM 生成结构化计划

```python
from openai import OpenAI

client = OpenAI()

def generate_plan(user_query: str) -> Plan:
    """使用 LLM 生成结构化计划"""
    response = client.beta.chat.completions.parse(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": """你是一个任务规划专家。
请将用户的任务分解为 3-7 个可执行的步骤。
每个步骤应该是具体、可执行的。
标注步骤之间的依赖关系。"""},
            {"role": "user", "content": user_query}
        ],
        response_format=Plan,
    )
    return response.choices[0].message.parsed

# 示例
plan = generate_plan("对比 React、Vue、Angular 并写一篇技术博客")
for step in plan.steps:
    deps = f" (依赖: {step.depends_on})" if step.depends_on else ""
    print(f"  Step {step.id}: {step.description}{deps}")
```

### DAG 表示（支持并行步骤）

```
                    Step 1 (搜索 React)
                   /
  Start ── Step 0 ── Step 2 (搜索 Vue)     ──→ Step 4 (对比分析) ──→ Step 5 (撰写)
                   \
                    Step 3 (搜索 Angular)

  Step 1, 2, 3 互相独立 → 可以并行执行！
  Step 4 依赖 1, 2, 3 → 必须等待所有搜索完成
```

---

<a id="s05"></a>

## 05 · 动态重规划 (Dynamic Replanning)

### 什么时候需要重规划？

| 触发条件 | 示例 | 重规划策略 |
|----------|------|-----------|
| 步骤执行失败 | 搜索 API 返回错误 | 替换为备用工具或修改步骤 |
| 发现新信息 | 搜索中发现新框架 Svelte | 添加新的搜索步骤 |
| 计划不合理 | 发现两个步骤可以合并 | 精简计划 |
| 中间结果改变方向 | 用户需求被更好地理解 | 完全重新规划 |

### 重规划代码示例

```python
class ReplanDecision(BaseModel):
    """重规划决策"""
    action: Literal["continue", "replan", "finish"] = Field(
        description="继续执行 / 重新规划 / 已完成"
    )
    reason: str = Field(description="决策理由")
    updated_steps: list[PlanStep] | None = Field(
        default=None, description="如果 replan，提供更新后的步骤"
    )

def should_replan(
    original_plan: Plan,
    completed_steps: list[dict],
    current_step_result: str,
) -> ReplanDecision:
    """决定是否需要重新规划"""
    context = f"""
原始计划: {original_plan.model_dump_json()}
已完成步骤及结果: {json.dumps(completed_steps, ensure_ascii=False)}
当前步骤结果: {current_step_result}

请判断:
1. 当前步骤是否成功？
2. 是否需要调整后续计划？
3. 任务是否已经可以给出最终答案？
"""
    response = client.beta.chat.completions.parse(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "你是一个任务重规划专家。"},
            {"role": "user", "content": context}
        ],
        response_format=ReplanDecision,
    )
    return response.choices[0].message.parsed
```

---

<a id="s06"></a>

## 06 · 完整 LangGraph 实现

### 状态定义

```python
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
import operator

class PlanExecuteState(TypedDict):
    """Plan-and-Execute 的状态"""
    user_input: str                    # 用户原始输入
    plan: list[str]                    # 当前计划步骤列表
    completed_steps: Annotated[        # 已完成步骤 + 结果
        list[dict], operator.add
    ]
    current_step_index: int            # 当前执行到第几步
    final_response: str | None         # 最终响应
```

### 各节点实现

```python
llm = ChatOpenAI(model="gpt-4o-mini")

# ---- Planner 节点 ----
def planner_node(state: PlanExecuteState) -> dict:
    """生成执行计划"""
    response = llm.invoke([
        SystemMessage(content="""请将用户任务分解为 3-6 个步骤。
每行一个步骤，格式: "步骤N: 具体描述"
只输出步骤列表，不要其他内容。"""),
        HumanMessage(content=state["user_input"]),
    ])

    steps = [
        line.strip()
        for line in response.content.strip().split("\n")
        if line.strip()
    ]
    print(f"[Planner] 生成计划: {len(steps)} 步")
    for s in steps:
        print(f"  {s}")

    return {"plan": steps, "current_step_index": 0}

# ---- Executor 节点 ----
def executor_node(state: PlanExecuteState) -> dict:
    """执行当前步骤"""
    idx = state["current_step_index"]
    current_step = state["plan"][idx]

    # 收集已完成步骤的上下文
    context = "\n".join(
        f"- {s['step']}: {s['result']}"
        for s in state["completed_steps"]
    )

    response = llm.invoke([
        SystemMessage(content=f"""你是一个任务执行者。
请执行以下步骤并给出结果。

用户原始任务: {state['user_input']}

已完成的步骤:
{context if context else '(无)'}
"""),
        HumanMessage(content=f"请执行: {current_step}"),
    ])

    result = {
        "step": current_step,
        "result": response.content,
    }
    print(f"[Executor] 完成: {current_step[:50]}...")

    return {
        "completed_steps": [result],
        "current_step_index": idx + 1,
    }

# ---- Replanner 节点 ----
def replanner_node(state: PlanExecuteState) -> dict:
    """决定下一步: 继续 / 重规划 / 完成"""
    idx = state["current_step_index"]
    total = len(state["plan"])

    # 所有步骤完成 → 生成最终响应
    if idx >= total:
        context = "\n".join(
            f"- {s['step']}: {s['result']}"
            for s in state["completed_steps"]
        )
        response = llm.invoke([
            SystemMessage(content="根据以下已完成步骤的结果，生成最终的完整回答。"),
            HumanMessage(content=f"任务: {state['user_input']}\n\n已完成:\n{context}"),
        ])
        return {"final_response": response.content}

    print(f"[Replanner] 继续执行步骤 {idx + 1}/{total}")
    return {}
```

### 构建 Graph

```python
def should_end(state: PlanExecuteState) -> str:
    """条件边：判断是否完成"""
    if state.get("final_response"):
        return "end"
    return "execute"

# 构建图
workflow = StateGraph(PlanExecuteState)

workflow.add_node("planner", planner_node)
workflow.add_node("executor", executor_node)
workflow.add_node("replanner", replanner_node)

workflow.add_edge(START, "planner")
workflow.add_edge("planner", "executor")
workflow.add_edge("executor", "replanner")
workflow.add_conditional_edges(
    "replanner",
    should_end,
    {"execute": "executor", "end": END},
)

app = workflow.compile()

# 运行
result = app.invoke({
    "user_input": "对比 Python 和 Go 语言的优缺点并给出学习建议",
    "completed_steps": [],
    "current_step_index": 0,
})
print(result["final_response"])
```

---

<a id="s07"></a>

## 07 · Plan-and-Execute vs ReAct 对比

| 维度 | ReAct | Plan-and-Execute |
|------|-------|------------------|
| **规划范围** | 无规划，逐步反应 | 先全局规划，再逐步执行 |
| **适合任务** | 简单问答、1-3步任务 | 复杂多步骤任务(5+步) |
| **上下文消耗** | 每步累积所有历史 | 可以按步骤隔离上下文 |
| **错误恢复** | 靠 LLM 自行调整 | 有显式重规划机制 |
| **成本** | 低-中 | 中-高（多了规划步骤） |
| **可解释性** | 中（思维链可见） | 高（计划本身就是解释） |
| **延迟** | 低（直接开始执行） | 高（先规划再执行） |
| **最佳实践** | 作为 Executor 使用 | 外层框架 |

> **黄金组合**: Plan-and-Execute 做外层编排，ReAct 做内层执行器。
> 即：Planner 制定计划 → 每个步骤由一个 ReAct Agent 执行。

---

<a id="s08"></a>

## 08 · 并行执行

### 识别可并行步骤

```python
def find_parallel_groups(plan: Plan) -> list[list[PlanStep]]:
    """找出可以并行执行的步骤组"""
    completed = set()
    groups = []

    remaining = list(plan.steps)
    while remaining:
        # 找出所有依赖已满足的步骤
        ready = [
            step for step in remaining
            if all(dep in completed for dep in step.depends_on)
        ]
        if not ready:
            raise ValueError("检测到循环依赖！")

        groups.append(ready)
        for step in ready:
            completed.add(step.id)
            remaining.remove(step)

    return groups

# 示例输出:
# Group 1: [Step1(搜索React), Step2(搜索Vue), Step3(搜索Angular)]  ← 并行
# Group 2: [Step4(对比分析)]                                        ← 串行
# Group 3: [Step5(撰写博客)]                                        ← 串行
```

### LangGraph Send API 实现并行

```python
from langgraph.constants import Send

def plan_executor_with_parallel(state: PlanExecuteState):
    """使用 Send API 并行执行独立步骤"""
    parallel_steps = find_independent_steps(state["plan"], state["completed_steps"])

    # 为每个独立步骤创建一个 Send
    return [
        Send("executor", {
            **state,
            "current_step": step,
        })
        for step in parallel_steps
    ]
```

> **Anthropic 对标**: 并行执行对应 Anthropic 的 **Parallelization** 模式。
> Anthropic 区分两种并行: **Sectioning**（拆分为独立子任务并行）和 **Voting**（同一任务运行 N 次取多数）。

---

<a id="s09"></a>

## 09 · 2025-2026 趋势

| 趋势 | 说明 |
|------|------|
| **LLM 原生规划能力增强** | 模型本身越来越擅长制定计划，减少 prompt 工程 |
| **计划验证 (Plan Verification)** | 生成计划后用另一个 LLM 检查合理性 |
| **MCTS 规划** | 用蒙特卡洛树搜索探索多个计划，选最优 |
| **自适应粒度** | 简单任务粗粒度计划，复杂任务细粒度 |
| **多 Agent 协作执行** | 不同步骤由不同专家 Agent 执行 |

---

<a id="s10"></a>

## 10 · 知识图谱总结

```
25.02: Plan-and-Execute 模式
         │
         ├── Anthropic Workflow 基础模式 (新增)
         │     ├── Prompt Chaining → 顺序执行 + 验证门
         │     └── Routing → 分类分发到专用处理器
         │
         ├── 动机: ReAct 缺乏全局规划能力
         │
         ├── 三角色架构 (≈ Anthropic Orchestrator-Workers)
         │     ├── Planner  → 生成分步计划
         │     ├── Executor → 执行单步 (可以是 ReAct Agent)
         │     └── Replanner → 动态调整计划
         │
         ├── 计划表示
         │     ├── 步骤列表 (简单)
         │     ├── DAG (支持并行)
         │     └── Pydantic 结构化 (推荐)
         │
         ├── 关键机制
         │     ├── 动态重规划
         │     └── 并行执行 (≈ Anthropic Parallelization)
         │
         └── 连接
               ├── ← 25.01: ReAct 作为 Executor
               ├── → 25.03: Reflection 检查计划和执行质量
               └── → 25.04: 组合模式 + 生产优化
```

---

[← 上一篇 · ReAct 推理与行动循环](Day01-Agent-Loop基础与ReAct模式.md) · [本单元目录](../../CATALOG.md#unit-25) · [下一篇 · Reflection 与自我修正 →](Day03-Reflection与自我修正循环.md)
