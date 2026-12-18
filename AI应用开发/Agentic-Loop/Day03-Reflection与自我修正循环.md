# Reflection 与自我修正

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [25 Agent 执行循环](../../CATALOG.md#unit-25) · 第 03 课

> **学习目标**　如何把验证结果反馈给下一轮修正？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么需要 Reflection](#s01)
- [02 · 基本 Reflection 模式](#s02)
- [03 · Reflexion (Shinn et al., 2023)](#s03)
- [04 · ReflAct 模式：Reflection + ReAct](#s04)
- [05 · 实现方法比较](#s05)
- [06 · 退出条件（至关重要！）](#s06)
- [07 · LangGraph 实现：带 Reflection 的文章写作](#s07)
- [08 · 常见陷阱](#s08)
- [09 · 知识图谱总结](#s09)

</details>

<a id="s01"></a>

## 01 · 为什么需要 Reflection

### LLM 的第一次输出往往不够好

LLM 的生成是**一次性的自回归过程**——从左到右逐 token 生成，没有"回头修改"的能力。
这意味着：前面写错了后面跟着错、缺少全局审视、无法像人类一样"先写草稿再修改"。

### 人类的写作过程

```
人类写作:  草稿 → 审视 → 修改 → 再审视 → 最终版
LLM 生成:  一次输出 → 结束                    ← 缺少迭代过程

Reflection 的目标: 让 LLM 也能 "写草稿 → 审视 → 修改 → 再审视 → 最终版"
```

> **核心洞察**: Reflection 不是让 LLM 变得更聪明，而是给它"修改的机会"。
> 就像人类考试：检查一遍总比交了就走要好。

---

<a id="s02"></a>

## 02 · 基本 Reflection 模式

### Generate → Critique → Revise 循环

```
            ┌──────────────────────────────────────────┐
            │                                          │
            ▼                                          │
   ┌────────────────┐    ┌────────────────┐    ┌──────┴─────────┐
   │   GENERATE     │───▶│   CRITIQUE     │───▶│   REVISE       │
   │   (生成内容)    │    │   (批评审视)    │    │  (修改改进)     │
   └────────────────┘    └────────────────┘    └────────────────┘
         │                       │
         │                  质量达标？── Yes ──▶ 输出最终版
    (首次生成)                    No ──▶ 回到 REVISE
```

> **Anthropic 对标**: Reflection 模式对应 Anthropic 五大 Workflow 模式中的 **Evaluator-Optimizer**（评估-优化器）。
> Anthropic 定义: "一个 LLM 调用生成响应，另一个 LLM 调用提供评估和反馈，在循环中迭代。"
>
> **关键认知**: 在 Anthropic 的体系中，Evaluator-Optimizer 仍然是 **Workflow**（预定义代码路径），
> 而不是 Agent（LLM 自主控制流程）。因为"生成→评估→条件循环"的控制流是开发者预定义的，
> LLM 只负责生成和评估，不负责决定流程走向。

### 两种实现方式

| 方式 | 说明 | 优点 | 缺点 |
|------|------|------|------|
| **双 Agent** | Generator + Critic 是不同的 LLM 调用/提示 | 批评更客观 | 成本翻倍 |
| **自我反思** | 同一个 LLM 先生成后自评 | 成本低 | 可能"自我陶醉" |

### 最简实现

```python
from openai import OpenAI
client = OpenAI()

def generate(task: str, feedback: str | None = None) -> str:
    """生成内容（首次生成或根据反馈修改）"""
    if feedback:
        prompt = f"之前的输出收到反馈:\n{feedback}\n请根据反馈改进。原始任务: {task}"
    else:
        prompt = task
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "你是一个专业的内容创作者。"},
            {"role": "user", "content": prompt}
        ],
    )
    return response.choices[0].message.content

def critique(task: str, content: str) -> tuple[bool, str]:
    """批评内容质量，返回 (是否合格, 反馈)"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": """你是严格的审稿人。
从准确性/完整性/清晰度/实用性四个维度打分(1-10)。
所有维度 >= 7 回复 "PASS"，否则回复 "NEEDS_IMPROVEMENT" 并给改进建议。"""},
            {"role": "user", "content": f"任务: {task}\n\n内容:\n{content}"}
        ],
    )
    result = response.choices[0].message.content
    return result.startswith("PASS"), result

def reflection_loop(task: str, max_iterations: int = 3) -> str:
    """完整的 Reflection 循环"""
    content = generate(task)
    print(f"[首次生成] 完成 ({len(content)} 字)")

    for i in range(max_iterations):
        is_pass, feedback = critique(task, content)
        print(f"[第 {i+1} 轮审视] {'通过' if is_pass else '需改进'}")
        if is_pass:
            return content
        content = generate(task, feedback)

    print(f"[完成] 达到最大迭代次数 {max_iterations}")
    return content

# 使用
result = reflection_loop("写一个 Python 装饰器教程，面向初学者")
```

---

<a id="s03"></a>

## 03 · Reflexion (Shinn et al., 2023)

### 论文概述

Reflexion 出自论文 *"Reflexion: Language Agents with Verbal Reinforcement Learning"*。
核心创新：Agent 不仅反思当前输出，还把**过去的失败经验和反思**存入记忆，避免重复犯错。

### 三大组件

| 组件 | 说明 | 类比 |
|------|------|------|
| **Actor (执行者)** | 执行任务的 Agent | 考生做题 |
| **Evaluator (评估者)** | 评估 Actor 的输出质量 | 阅卷老师 |
| **Self-Reflection (自我反思)** | 分析失败原因，生成文字反思 | 考生看错题本 |

### Reflexion 循环 ASCII 图

```
  ┌─────────────────────────────────────────────────┐
  │  MEMORY (反思记忆) → 读取历史反思                  │
  │        ▼                                        │
  │  ACTOR (执行者) → 基于任务+历史反思执行            │
  │        ▼                                        │
  │  EVALUATOR (评估) → 通过? Yes→返回 / No↓         │
  │        ▼                                        │
  │  SELF-REFLECTION → 分析失败 → 存入 MEMORY → 重试 │
  └─────────────────────────────────────────────────┘
```

### 与基本 Reflection 的关键区别

```
基本 Reflection:
  生成 → 批评 → 修改 → 批评 → ...  (只记住当前对话)

Reflexion:
  尝试1 → 失败 → 反思 "我搞错了X" → 存入记忆
  尝试2 → 失败 → 反思 "我还忽略了Y" → 存入记忆
  尝试3 → 带着 "X错误" + "Y遗漏" 的记忆重新尝试 → 成功！

关键: Reflexion 有跨尝试的"错题本"记忆
```

### Reflexion 实现

```python
class ReflexionMemory:
    """Reflexion 的反思记忆"""
    def __init__(self):
        self.reflections: list[str] = []

    def add(self, reflection: str):
        self.reflections.append(reflection)

    def get_context(self) -> str:
        if not self.reflections:
            return "暂无历史反思经验。"
        return "\n".join(f"反思 {i}: {r}" for i, r in enumerate(self.reflections, 1))

def reflexion_agent(task: str, max_trials: int = 3) -> str:
    """Reflexion Agent 实现"""
    memory = ReflexionMemory()

    for trial in range(1, max_trials + 1):
        print(f"\n{'='*40}\nTrial {trial}/{max_trials}\n{'='*40}")

        # ---- Actor: 执行任务 (附带历史反思) ----
        actor_prompt = f"""任务: {task}
过去的反思经验（请务必吸取教训）:
{memory.get_context()}
请完成任务。"""
        result = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": actor_prompt}],
        ).choices[0].message.content

        # ---- Evaluator: 评估 ----
        is_pass, feedback = critique(task, result)
        if is_pass:
            print(f"[Trial {trial}] 通过！")
            return result

        # ---- Self-Reflection: 反思并存入记忆 ----
        reflection_prompt = f"""任务: {task}
你的输出: {result}
评估反馈: {feedback}
请深入分析失败原因，总结 2-3 条改进要点。"""
        reflection = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": reflection_prompt}],
        ).choices[0].message.content
        memory.add(reflection)

    return result
```

---

<a id="s04"></a>

## 04 · ReflAct 模式：Reflection + ReAct

```
外层: Reflection 循环 (检查最终结果质量)
内层: ReAct 循环 (执行具体任务，使用工具)

┌──────────────────────────────────────────┐
│           Reflection 外循环              │
│   ┌──────────────────────────────────┐   │
│   │        ReAct 内循环              │   │
│   │  Think → Act → Observe → ...     │   │
│   └──────────┬───────────────────────┘   │
│         输出结果 → 质量评估                │
│         OK? Yes → 完成 / No → 带反馈重跑  │
└──────────────────────────────────────────┘
```

```python
def reflact_agent(
    user_query: str, max_reflect_rounds: int = 3, max_react_steps: int = 6,
) -> str:
    """ReflAct = Reflection + ReAct"""
    feedback = None
    for round_num in range(1, max_reflect_rounds + 1):
        enhanced_query = user_query
        if feedback:
            enhanced_query += f"\n\n注意上一轮反馈，请特别改进:\n{feedback}"

        result = react_agent(enhanced_query, max_steps=max_react_steps)
        is_pass, critique_text = critique(user_query, result)
        if is_pass:
            return result
        feedback = critique_text
    return result
```

---

<a id="s05"></a>

## 05 · 实现方法比较

### 方法一：双 LLM 调用（Generator + Critic）

```python
# Generator 和 Critic 使用不同的 system prompt
# 优点: Critic 更客观    缺点: 成本 2x
generator_result = llm_call(system="你是创作者...", user=task)
critic_result = llm_call(system="你是严格审稿人...", user=generator_result)
```

### 方法二：结构化自评

```python
from pydantic import BaseModel

class SelfEvaluation(BaseModel):
    accuracy_score: int        # 1-10
    completeness_score: int    # 1-10
    clarity_score: int         # 1-10
    overall_pass: bool
    improvement_suggestions: list[str]

response = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "请评估你刚才的输出质量。"},
        {"role": "user", "content": f"你的输出:\n{content}\n\n请自评。"}
    ],
    response_format=SelfEvaluation,
)
eval_result = response.choices[0].message.parsed
```

### 方法三：外部验证器（最可靠）

```python
import subprocess

def validate_code(code: str) -> tuple[bool, str]:
    """用实际代码执行来验证生成的代码是否正确"""
    try:
        result = subprocess.run(
            ["python", "-c", code],
            capture_output=True, text=True, timeout=10,
        )
        if result.returncode == 0:
            return True, f"执行成功: {result.stdout}"
        return False, f"执行失败: {result.stderr}"
    except subprocess.TimeoutExpired:
        return False, "代码执行超时"
```

```
Anthropic 推荐的评估器优先级:

优先级 1: 确定性评估器 (Deterministic)
  ├── 代码执行 (pytest, 单元测试)
  ├── 格式验证 (JSON Schema, XML DTD)
  ├── 规则匹配 (正则表达式, 关键词)
  └── API 调用验证 (HTTP 状态码)

优先级 2: LLM 评估器 (LLM-as-Judge)
  ├── 独立 LLM 实例 (不同于生成器)
  ├── 结构化评分 (Rubric-based)
  └── 多维度评估 (准确性/完整性/风格)

优先级 3: 人工评估 (Human-in-the-Loop)
  └── 高风险决策的最终把关
```

---

<a id="s06"></a>

## 06 · 退出条件（至关重要！）

> **没有退出条件的 Reflection = 无限循环 + 无限花钱**

```python
class ReflectionController:
    """Reflection 循环控制器 —— 四种退出条件"""

    def __init__(self, max_iterations=3, quality_threshold=0.8,
                 improvement_threshold=0.05, cost_budget_usd=1.0):
        self.max_iterations = max_iterations
        self.quality_threshold = quality_threshold
        self.improvement_threshold = improvement_threshold
        self.cost_budget_usd = cost_budget_usd
        self.iteration = 0
        self.scores: list[float] = []
        self.cost_spent = 0.0

    def should_continue(self, score: float, cost: float) -> tuple[bool, str]:
        self.iteration += 1
        self.scores.append(score)
        self.cost_spent += cost

        if self.iteration >= self.max_iterations:
            return False, f"达到最大迭代次数 {self.max_iterations}"
        if score >= self.quality_threshold:
            return False, f"质量达标 ({score:.2f} >= {self.quality_threshold})"
        if len(self.scores) >= 2:
            delta = self.scores[-1] - self.scores[-2]
            if delta < self.improvement_threshold:
                return False, f"改进收敛 ({delta:.3f})"
        if self.cost_spent >= self.cost_budget_usd:
            return False, f"预算耗尽 (${self.cost_spent:.2f})"
        return True, "继续改进"
```

---

<a id="s07"></a>

## 07 · LangGraph 实现：带 Reflection 的文章写作

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage

class ReflectionState(TypedDict):
    task: str
    draft: str
    critique: str
    revision_count: int
    is_approved: bool

llm = ChatOpenAI(model="gpt-4o-mini")

def generator_node(state: ReflectionState) -> dict:
    """生成或修改内容"""
    if state.get("critique"):
        prompt = f"任务: {state['task']}\n当前版本:\n{state['draft']}\n反馈:\n{state['critique']}\n请改进。"
    else:
        prompt = state["task"]
    response = llm.invoke([
        SystemMessage(content="你是一个专业的技术文章作者。"),
        HumanMessage(content=prompt),
    ])
    return {"draft": response.content}

def critic_node(state: ReflectionState) -> dict:
    """批评审视当前版本"""
    response = llm.invoke([
        SystemMessage(content="""严格审稿人。从技术准确性/完整性/清晰度/代码质量
四个维度打分(1-10)。所有 >= 7 回复 "APPROVED"，否则 "NEEDS_REVISION" + 建议。"""),
        HumanMessage(content=f"任务: {state['task']}\n\n文章:\n{state['draft']}"),
    ])
    text = response.content
    approved = text.strip().startswith("APPROVED")
    return {
        "critique": text,
        "is_approved": approved,
        "revision_count": state["revision_count"] + 1,
    }

def should_continue(state: ReflectionState) -> str:
    if state["is_approved"] or state["revision_count"] >= 3:
        return "end"
    return "revise"

# 构建 Graph
workflow = StateGraph(ReflectionState)
workflow.add_node("generator", generator_node)
workflow.add_node("critic", critic_node)
workflow.add_edge(START, "generator")
workflow.add_edge("generator", "critic")
workflow.add_conditional_edges("critic", should_continue, {"revise": "generator", "end": END})
app = workflow.compile()

result = app.invoke({
    "task": "写一篇关于 Python 装饰器的教程，面向初学者",
    "draft": "", "critique": "", "revision_count": 0, "is_approved": False,
})
```

---

<a id="s08"></a>

## 08 · 常见陷阱

### 过度修正 (Over-correction)

```
第 1 轮: 通俗易懂  → 批评"可以更学术"
第 2 轮: 非常学术  → 批评"太学术看不懂"
第 3 轮: 又改回通俗              ← 来回摆动！
```

**解决方案**: Critic prompt 要求"渐进式改进"而非"颠覆式修改"。

### 自我陶醉 (Sycophantic Self-Evaluation)

```
LLM 自评: "准确性 9/10，完整性 9/10..."  ← 自己给自己高分
实际质量: 有明显错误和遗漏
```

**解决方案**: 外部验证器、要求"至少列出 3 个改进点"、用不同 LLM 做 Critic。

### 成本爆炸

```
每轮 = Generator(1次) + Critic(1次) = 2 次 LLM 调用
3 轮 Reflection + 每轮 5 步 ReAct = 3 × (5+1) = 18 次 LLM 调用!
```

**解决方案**: 严格成本预算；简单任务跳过 Reflection。

---

<a id="s09"></a>

## 09 · 知识图谱总结

```
25.03: Reflection 与自我修正循环
         │
         ├── 基本 Reflection
         │     ├── Generate → Critique → Revise 循环
         │     ├── 双 Agent vs 自我反思
         │     └── 退出条件: 迭代次数/质量阈值/收敛/预算
         │
         ├── Reflexion (Shinn 2023)
         │     ├── Actor + Evaluator + Self-Reflection
         │     └── 跨尝试的反思记忆 (错题本)
         │
         ├── ReflAct = Reflection + ReAct
         │     └── 外层质量控制 + 内层工具执行
         │
         ├── 实现方式
         │     ├── 双 LLM 调用 (更客观)
         │     ├── 结构化自评 (更经济)
         │     └── 外部验证器 (最可靠)
         │
         ├── 常见陷阱: 过度修正 / 自我陶醉 / 成本爆炸
         │
         └── 连接
               ├── ← 25.01: ReAct 作为内层执行
               ├── ← 25.02: Reflection 检查计划质量
               └── → 25.04: 模式组合 + 生产级实践
```

---

[← 上一篇 · Plan-and-Execute 任务规划](Day02-Plan-and-Execute模式.md) · [本单元目录](../../CATALOG.md#unit-25) · [下一篇 · Agent 循环控制与生产实践 →](Day04-高级模式与生产实践.md)
