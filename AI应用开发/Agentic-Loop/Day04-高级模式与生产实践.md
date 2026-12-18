# Agent 循环控制与生产实践

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [25 Agent 执行循环](../../CATALOG.md#unit-25) · 第 04 课

> **学习目标**　如何限制迭代次数、成本和失败重试，避免循环失控？

<details>
<summary>本篇目录 · 12 节</summary>

- [01 · 模式组合](#s01)
- [02 · LATS（Language Agent Tree Search）](#s02)
- [03 · Token 预算管理](#s03)
- [04 · 成本优化策略](#s04)
- [05 · Context Engineering: Agent 的生命线](#s05)
- [06 · Harness Engineering: 从 Prompt 到系统工程](#s06)
- [07 · 可观测性 (Observability)](#s07)
- [08 · 错误处理模式](#s08)
- [09 · Guardrails: Agent 安全防护](#s09)
- [10 · 三大模式速查表](#s10)
- [11 · 系列总结](#s11)
- [12 · Anthropic 模式完整映射](#s12)

</details>

<a id="s01"></a>

## 01 · 模式组合

### 三大模式的组合方式

| 组合方式 | 描述 | 适用场景 |
|----------|------|----------|
| **ReAct + Reflection** | ReAct 执行完后，Reflection 检查结果质量 | 需要高质量输出的工具任务 |
| **Plan + Reflection** | 生成计划后，Reflection 审核计划质量 | 复杂任务的计划验证 |
| **Plan + ReAct Executor** | Plan-and-Execute 框架，每步用 ReAct 执行 | 复杂多步任务 |
| **Plan + ReAct + Reflection** | 三者嵌套组合（最强大也最昂贵） | 高价值、高复杂度任务 |

### 嵌套循环架构

```
┌──────────────────────────────────────────────────────┐
│              Plan-and-Execute 外循环                  │
│  Plan: [Step1, Step2, Step3]                         │
│  ┌────────────────────────────────────────────────┐  │
│  │           Reflection 中间循环                   │  │
│  │  ┌──────────────────────────────────────────┐  │  │
│  │  │         ReAct 内循环                      │  │  │
│  │  │  Think → Act → Observe → Think → ...      │  │  │
│  │  └──────────┬───────────────────────────────┘  │  │
│  │        执行结果 → 质量合格? Yes → 下一步        │  │
│  │                         No → 带反馈重跑 ReAct  │  │
│  └────────────────────────────────────────────────┘  │
│  步骤完成 → 需要 Replan? No → 下一步 / Yes → 重规划 │
└──────────────────────────────────────────────────────┘
```

### 什么时候组合模式

```
决策树:
任务简单 (1-3 步)?
  ├── Yes → ReAct 就够了
  └── No → 需要 Plan-and-Execute
              ├── 输出质量要求高? → Yes: 加 Reflection / No: 不加
              └── 每步需要工具? → Yes: ReAct 做 Executor / No: 普通 LLM
```

### 组合模式代码框架

```python
def combined_agent(
    task: str,
    max_plan_steps: int = 6,
    max_react_steps: int = 5,
    max_reflection_rounds: int = 2,
) -> str:
    """Plan-and-Execute + ReAct + Reflection 三合一"""
    # ---- 外层: Plan ----
    plan = generate_plan(task)

    results = []
    for step in plan.steps:
        # ---- 中间层: Reflection ----
        for r in range(max_reflection_rounds):
            # ---- 内层: ReAct ----
            step_result = react_agent(
                step.description, max_steps=max_react_steps, context=results,
            )
            is_pass, feedback = critique(step.description, step_result)
            if is_pass:
                break
        results.append({"step": step.description, "result": step_result})

    return synthesize(task, results)
```

---

<a id="s02"></a>

## 02 · LATS（Language Agent Tree Search）

### 核心思想

ReAct 是**线性搜索**——每步只走一条路。LATS 把 Agent 的决策看作**搜索树**，每步生成多个候选行动，评估后选最优的展开。

```
类比:  ReAct = 走迷宫一条路走到黑
       LATS  = 每个岔路口都探索一下，选最有希望的方向
```

### MCTS 应用于 Agent 推理

```
                    Root (用户问题)
                   /       |       \
              Action A  Action B  Action C    ← 生成多个候选
              /    \       |
         Obs A1  Obs A2  Obs B1               ← 执行后观察
          /        \       |
      Act A1a   Act A2a  Act B1a              ← 继续展开

每个节点有"价值评分" → 选价值最高的路径
```

### LATS 四步循环

| 步骤 | 说明 | 对应 MCTS |
|------|------|-----------|
| **Selection** | 选最有前途的节点展开 | UCB1 公式 |
| **Expansion** | 生成多个子行动 | LLM 生成候选 |
| **Evaluation** | 评估每个子行动价值 | LLM 打分 |
| **Backpropagation** | 回传评估结果到父节点 | 更新价值估计 |

### 简化实现

```python
from dataclasses import dataclass, field
import math

@dataclass
class TreeNode:
    state: str
    action: str | None = None
    value: float = 0.0
    visits: int = 0
    children: list = field(default_factory=list)
    parent: 'TreeNode | None' = None

def lats_search(query: str, max_iterations: int = 10, num_candidates: int = 3):
    """简化版 LATS"""
    root = TreeNode(state=f"任务: {query}")
    for _ in range(max_iterations):
        node = select_node(root)              # 1. Selection
        candidates = generate_candidates(node.state, num_candidates)
        for action in candidates:
            obs = execute_action(action)       # 2. Expansion
            new_state = f"{node.state}\nAction: {action}\nObs: {obs}"
            value = evaluate_state(new_state, query)  # 3. Evaluation
            child = TreeNode(state=new_state, action=action, value=value, parent=node)
            node.children.append(child)
            backpropagate(child, value)        # 4. Backprop
    return extract_answer(find_best_leaf(root))

def select_node(node: TreeNode) -> TreeNode:
    """UCB1 选择"""
    while node.children:
        node = max(node.children, key=lambda c:
            c.value / (c.visits + 1) + math.sqrt(2 * math.log(node.visits + 1) / (c.visits + 1)))
    return node

def backpropagate(node: TreeNode, value: float):
    while node:
        node.visits += 1
        node.value = max(node.value, value)
        node = node.parent
```

### ReAct vs LATS 对比

| 维度 | ReAct | LATS |
|------|-------|------|
| LLM 调用 | O(步数) | O(步数 x 候选数) |
| 质量 | 中 | 高 |
| 成本 | 低 | 高 (3-10x) |
| 适用 | 一般任务 | 高价值关键任务 |

---

<a id="s03"></a>

## 03 · Token 预算管理

### 为什么预算管理至关重要

```
失控 Agent Loop 的消耗:
  10 步 ReAct × 4K tokens = 40K tokens
  + Reflection × 3 轮 = 24K tokens
  总计: 70K+ tokens ≈ $0.50-$2.00/task
  1000 任务/天 → $500-$2000/天!
```

### Token 预算管理器

```python
from dataclasses import dataclass

@dataclass
class TokenBudget:
    max_input_per_step: int = 4096
    max_output_per_step: int = 1024
    max_total: int = 50000
    warning_threshold: float = 0.8

class TokenBudgetManager:
    def __init__(self, budget: TokenBudget):
        self.budget = budget
        self.total_input = 0
        self.total_output = 0
        self.step_count = 0

    @property
    def total(self) -> int:
        return self.total_input + self.total_output

    @property
    def remaining(self) -> int:
        return self.budget.max_total - self.total

    def record(self, input_tokens: int, output_tokens: int):
        self.total_input += input_tokens
        self.total_output += output_tokens
        self.step_count += 1
        if self.total / self.budget.max_total >= self.budget.warning_threshold:
            print(f"[预算警告] 已用 {self.total}/{self.budget.max_total}")

    def can_continue(self) -> tuple[bool, str]:
        if self.total >= self.budget.max_total:
            return False, "Token 预算耗尽"
        return True, f"剩余 {self.remaining}"

    def step_budget(self) -> dict:
        r = self.remaining
        return {
            "max_input": min(self.budget.max_input_per_step, r - self.budget.max_output_per_step),
            "max_output": min(self.budget.max_output_per_step, r),
        }
```

### 预算耗尽时的三种策略

```
策略 1: 压缩历史   原始 20K tokens → 压缩为 system + summary = 5K
策略 2: 降级模型   gpt-4o → gpt-4o-mini
策略 3: 强制输出   "基于已有信息，请直接给出最终答案"
```

---

<a id="s04"></a>

## 04 · 成本优化策略

| 策略 | 实现方式 | 预估节省 |
|------|----------|----------|
| **模型路由** | 简单步骤 mini，复杂步骤 4o | 30-50% |
| **结果缓存** | 缓存工具和 LLM 响应 | 20-40% |
| **早停检测** | 收敛或重复时提前结束 | 10-30% |
| **上下文压缩** | 定期压缩对话历史 | 20-35% |

### 模型路由

```python
class ModelRouter:
    RULES = {
        "simple":  {"model": "gpt-4o-mini", "max_tokens": 512},
        "medium":  {"model": "gpt-4o-mini", "max_tokens": 1024},
        "complex": {"model": "gpt-4o",      "max_tokens": 2048},
    }
    def route(self, task: str) -> dict:
        complex_signals = ["分析", "对比", "生成代码", "推理", "设计"]
        simple_signals = ["查询", "搜索", "翻译", "转换"]
        if any(s in task for s in complex_signals):
            return self.RULES["complex"]
        if any(s in task for s in simple_signals):
            return self.RULES["simple"]
        return self.RULES["medium"]
```

### LLM 响应缓存

```python
import hashlib, json

class LLMCache:
    def __init__(self):
        self._cache: dict[str, str] = {}
        self.hits = self.misses = 0

    def _key(self, messages: list[dict], model: str) -> str:
        return hashlib.sha256((json.dumps(messages, sort_keys=True) + model).encode()).hexdigest()

    def get(self, messages, model) -> str | None:
        k = self._key(messages, model)
        if k in self._cache:
            self.hits += 1; return self._cache[k]
        self.misses += 1; return None

    def set(self, messages, model, response):
        self._cache[self._key(messages, model)] = response
```

---

<a id="s05"></a>

## 05 · Context Engineering: Agent 的生命线

> **定义**: Anthropic (2025.9) 将 Context Engineering 定义为 "在 LLM 推理时，策展和维护最优 token 集合（信息）的策略集"。
> 随着 Agent 从单轮对话走向长时运行，Context Engineering 已取代 Prompt Engineering 成为 Agent 工程的核心挑战。

### 为什么 Agent 需要 Context Engineering

```
单轮对话: Prompt Engineering 就够了
  ↓
多轮 Agent Loop:
  - 上下文窗口不断膨胀 (工具结果累积)
  - 关键信息被淹没 ("Lost in the Middle")
  - 成本随 token 数线性增长
  - 模型在接近上下文极限时出现 "上下文焦虑" (Context Anxiety)
  ↓
需要: Context Engineering
```

### 四大策略 (Write / Select / Compress / Isolate)

| 策略 | 含义 | 技术手段 | 示例 |
|------|------|----------|------|
| **Write** (写入) | 持久化信息到上下文外部存储 | Scratchpad/记事本、Memory Tool、Git Commit | Anthropic Research Agent 将计划写入 Memory 文件 |
| **Select** (选择) | 只在需要时拉取相关上下文 | RAG、MCP、文件路径而非文件内容 | 存储文件路径，需要时再读取 |
| **Compress** (压缩) | 缩短已有上下文 | 摘要、Auto-Compaction、修剪旧工具结果 | Claude Code 的自动压缩 |
| **Isolate** (隔离) | 将子任务分配到独立上下文 | Sub-Agent、多窗口并行 | 每个子任务一个独立 Agent 实例 |

```python
"""Context Engineering 实战: Scratchpad 模式"""

class AgentWithScratchpad:
    def __init__(self, llm, tools):
        self.llm = llm
        self.tools = tools
        self.scratchpad = {}  # 持久化到上下文外部

    def run(self, task: str, max_steps: int = 20):
        messages = [{"role": "user", "content": task}]

        for step in range(max_steps):
            # 注入 scratchpad 摘要 (而非完整历史)
            context = self._build_context(messages)
            response = self.llm.chat(context)

            if not response.tool_calls:
                return response.content

            for tc in response.tool_calls:
                result = self.execute(tc)
                messages.append({"role": "tool", "content": result})

            # 每 5 步压缩历史
            if step % 5 == 4:
                self._compress_history(messages)

    def _compress_history(self, messages):
        """Auto-Compaction: 摘要旧消息，保留最近的"""
        if len(messages) > 20:
            old = messages[1:-10]  # 保留 system + 最近10条
            summary = self.llm.chat([
                {"role": "system", "content": "将以下对话历史压缩为简洁摘要"},
                {"role": "user", "content": str(old)}
            ]).content
            messages[1:-10] = [{"role": "system", "content": f"[历史摘要] {summary}"}]

    def _build_context(self, messages):
        """注入 scratchpad 到上下文"""
        if self.scratchpad:
            pad = "\n".join(f"- {k}: {v}" for k, v in self.scratchpad.items())
            return [{"role": "system", "content": f"你的笔记本:\n{pad}"}] + messages
        return messages
```

> **Anthropic 的关键区分**:
> - **Compaction (压缩)**: 在同一上下文中摘要旧内容，Agent 继续运行。保持连续性但可能残留 "上下文焦虑"。
> - **Context Reset (重置)**: 完全清空上下文，启动新 Agent 实例，通过结构化交接文档传递状态。干净但需要交接机制。
> 生产建议: 对于长时任务（>100 轮），Context Reset + 结构化交接优于单纯 Compaction。

---

<a id="s06"></a>

## 06 · Harness Engineering: 从 Prompt 到系统工程

> **来源**: Anthropic, *"Effective Harnesses for Long-Running Agents"* (2025.11);
> Mitchell Hashimoto, *"Harness Engineering"* (2026);
> Alibaba Cloud Engineering Blog (2026)
> **核心问题**: Agent 必须跨越多个上下文窗口工作，但每个新窗口启动时没有前一个窗口的记忆。仅靠 Prompt 和 Context 已不够——我们需要围绕 Agent 构建完整的约束、反馈和控制系统。

### 范式演进: Prompt → Context → Harness Engineering

```
2023 ─────────────────> 2025 ─────────────────> 2026
Prompt Engineering     Context Engineering      Harness Engineering
   对模型喊话               给模型地图              修建高速公路 + 护栏

"请你扮演一个       "这是项目结构,          "每次代码变更必须通过
 资深工程师..."      这是编码规范,           8 道 Gate 验证;
                     这是历史决策..."         失败自动回滚;
                                              主会话只执行不思考"
```

| 阶段 | 核心关注 | 隐喻 | 代表产物 |
|------|---------|------|---------|
| **Prompt Engineering** | 如何措辞一段指令 | 对模型喊话 | system prompt, few-shot |
| **Context Engineering** | 如何策展最优 token 集合 | 给模型地图 | AGENTS.md, RAG, Scratchpad |
| **Harness Engineering** | 如何构建约束/反馈/控制系统 | 修高速公路 + 护栏 | Gate 系统, Hook, 多 Agent 流水线 |

> **Mitchell Hashimoto (HashiCorp 创始人, 2026)**: "Prompt Engineering 让你和 AI 对话;
> Context Engineering 让 AI 理解世界; **Harness Engineering 让 AI 在安全轨道上自主运行**。
> 未来的 AI 工程师，本质上是 Harness Engineer。"

**核心定义**:

```
Harness Engineering = 围绕 AI Agent 构建约束、反馈和控制系统

                     ┌─────────────────────────┐
                     │    Human (掌舵/决策)      │
                     └────────┬────────────────┘
                              │ 设计 Harness
                              ▼
              ┌───────────────────────────────────┐
              │          HARNESS LAYER             │
              │  ┌─────────┐ ┌───────┐ ┌───────┐  │
              │  │  Gates  │ │ Hooks │ │ Rules │  │
              │  └────┬────┘ └───┬───┘ └───┬───┘  │
              │       │         │         │       │
              │  ┌────▼─────────▼─────────▼────┐  │
              │  │        AI Agent (执行)        │  │
              │  │    LLM + Tools + Memory      │  │
              │  └──────────────────────────────┘  │
              └───────────────────────────────────┘
```

### Agent 失败模式 (Anthropic 总结)

在没有 Harness 时，Agent 有三种典型失败模式:

| 失败模式 | 描述 | 真实表现 | Harness 解法 |
|---------|------|---------|-------------|
| **One-shotting** | 一次性给出复杂方案而不验证 | Agent 生成 500 行代码，一个都跑不通 | Gate 验证: 每步必须通过测试 |
| **Premature Victory** | 过早宣告完成 | "我已完成所有功能！" (实际 3/8 没做) | Default-FAIL 契约 + 独立评估器 |
| **Premature Feature Completion** | 跳过边界情况和错误处理 | 主流程能跑，edge case 全挂 | 验证循环: 必须覆盖异常路径 |

```
没有 Harness 的 Agent:
  用户: "开发一个用户管理系统"
  Agent: [写 500 行代码] → "全部完成！✅"
  现实: 注册没有密码校验, 删除没有确认, SQL 注入漏洞...

有 Harness 的 Agent:
  用户: "开发一个用户管理系统"
  Agent: [写注册功能] → G1:Schema ✅ → G4:UnitTest ❌ → [修复] → G4 ✅
         [写删除功能] → G3:Security ❌ (缺权限检查) → [修复] → G3 ✅
         ... 逐个功能通过所有 Gate 后才标记完成
```

### Anthropic 两阶段 Harness 架构

```
┌────────────────────────────────────────────────────────┐
│                    HARNESS DRIVER                       │
│                   (你的 Python 脚本)                     │
└──────────┬───────────────────────────┬─────────────────┘
           │ 运行一次                    │ 运行 N 次
           ▼                            ▼
┌──────────────────────┐    ┌──────────────────────────┐
│  INITIALIZER AGENT   │    │     CODING AGENT         │
│                      │    │                          │
│ • 读取需求规格        │    │ • 读取 progress.txt     │
│ • 生成 feature_list  │    │ • 选择下一个未完成功能   │
│ • 创建项目脚手架      │    │ • 实现 + 测试           │
│ • 写入 progress.txt  │    │ • 提交代码              │
│ • Git init           │    │ • 更新 progress.txt     │
└──────────────────────┘    └──────────────────────────┘
```

**设计原则**:

1. **默认失败契约 (Default-FAIL)**: 每个功能默认标记为未完成，Agent 必须提供证据才能标记完成
2. **独立评估器**: 用单独的 Agent（无写权限）评估工作质量，避免自我评价偏差
3. **Agent 自维护交接文档**: Agent 在每个 session 结束时写入进度笔记和 Git commit

```python
"""长时运行 Agent Harness 简化实现"""
import subprocess

def run_harness(spec: str, max_sessions: int = 20):
    # Phase 1: 初始化
    init_agent = Agent(system_prompt=INITIALIZER_PROMPT)
    init_agent.run(f"请根据以下需求初始化项目:\n{spec}")

    # Phase 2: 迭代开发
    for session in range(max_sessions):
        coding_agent = Agent(system_prompt=CODING_PROMPT)  # 全新上下文!
        coding_agent.run(
            "读取 progress.txt，选择下一个未完成功能，实现并测试。"
            "完成后更新 progress.txt 并提交代码。"
        )

        # 独立评估
        evaluator = Agent(system_prompt=EVALUATOR_PROMPT, tools=["read"])  # 只读!
        result = evaluator.run("评估当前代码质量，检查 progress.txt 中的完成状态")

        if all_features_complete(result):
            break
```

> **2026 进展**: Anthropic 进一步扩展为三阶段架构 (Planner → Generator → Evaluator)，
> 支持多小时级自主编码 session，生成完整的全栈应用。

### 核心组件详解

#### Context Engineering (AGENTS.md / CLAUDE.md)

上下文不是随便堆砌信息——它是分层加载、按需注入的:

```
┌─────────────────────────────────────────────────────────┐
│                  3-Tier 上下文模型                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Tier 1: Session-Persistent (会话持久层) ≤8K tokens     │
│  ┌─────────────────────────────────────────────────┐    │
│  │ CLAUDE.md / AGENTS.md                           │    │
│  │ • 项目概述, 技术栈, 核心约束                      │    │
│  │ • 始终在上下文中, 每个 session 自动加载            │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  Tier 2: On-Demand (按需加载层) — 规则文件              │
│  ┌─────────────────────────────────────────────────┐    │
│  │ rules/*.md (build.md, security.md, ...)         │    │
│  │ • 仅在触发相关任务时自动注入                       │    │
│  │ • 例: 修改 API → 注入 api-conventions.md         │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  Tier 3: Cold Memory (冷记忆层) — 经验库                │
│  ┌─────────────────────────────────────────────────┐    │
│  │ .harness/lessons/*.md                           │    │
│  │ • Agent 从失败中学到的经验                        │    │
│  │ • 需要 Agent 主动检索 (RAG / Search Tool)        │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

> **"每条规则都是一次事故的墓碑"** — 规则文件不是凭空编写的，每一条都来自 Agent 犯过的错。
> 例如 `never-use-force-push.md` 背后一定有一次 Agent 用 `git push --force` 毁掉了生产分支的事故。

#### Agent Specialization: 专注型 > 通用型

```
❌ 一个"全能" Agent:
  "你是全栈工程师，负责需求分析、架构设计、编码、测试、部署..."
  → 角色模糊, 每个环节都做得马马虎虎

✅ 多个"专注" Agent:
  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
  │ 需求分析  │ → │ 架构设计  │ → │ 编码实现  │ → │ 质量守卫  │
  │ Agent    │   │ Agent    │   │ Agent    │   │ Agent    │
  │ 只读需求  │   │ 只写设计  │   │ 读写代码  │   │ 只读+测试 │
  └──────────┘   └──────────┘   └──────────┘   └──────────┘
  → 每个 Agent 职责单一, system prompt 精准, 工具集最小化
```

| 维度 | 通用型 Agent | 专注型 Agent |
|------|-------------|-------------|
| System Prompt | 长且模糊 | 短且精确 |
| 工具集 | 10-20 个 | 3-5 个 |
| 上下文效率 | 低 (大量无关信息) | 高 (只含相关上下文) |
| 失败影响 | 连锁反应 | 隔离可控 |
| 调试难度 | 困难 | 简单 |

#### Verification Loops (验证循环)

验证循环是 Harness 的核心机制——Agent 的每个产出都必须通过验证:

```
┌─────────────────────────────────────────────────┐
│              Verification Loop                   │
│                                                  │
│  Agent 产出 ──→ 确定性验证 (Gate) ──→ Pass? ─Y─→ ✅ 继续
│       ↑                                │         │
│       │                               No         │
│       │                                │         │
│       └──── 带错误反馈重试 ←───────────┘         │
│                                                  │
│  最大重试次数 → 超过则升级为 Human Review        │
└─────────────────────────────────────────────────┘
```

**关键原则**: 用确定性代码验证 Agent 的概率性产出

```
✅ 确定性验证 (推荐):
   - 代码编译通过? → subprocess.run(["python", "-m", "py_compile", file])
   - 测试通过?     → subprocess.run(["pytest", test_file])
   - Schema 合法?  → jsonschema.validate(output, schema)

❌ LLM 验证 (尽量避免):
   - "你觉得这段代码写得好吗?" → 主观, 不稳定, 自我偏差
```

#### G1-G8 Gate System (确定性验证函数)

Gate 系统是验证循环的具体实现——8 道门控，每道都是确定性检查:

```
Agent 产出
    │
    ▼
┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│ G1     │→ │ G2     │→ │ G3     │→ │ G4     │
│ Schema │  │ Deps   │  │Security│  │ Unit   │
│ Valid  │  │ Check  │  │ Scan   │  │ Test   │
└────────┘  └────────┘  └────────┘  └────────┘
    │
    ▼
┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│ G5     │→ │ G6     │→ │ G7     │→ │ G8     │
│ Integ  │  │ Perf   │  │  Doc   │  │ Final  │
│ Test   │  │Benchmk │  │ Check  │  │Review  │
└────────┘  └────────┘  └────────┘  └────────┘
                                        │
                                        ▼
                                    ✅ MERGE
```

| Gate | 名称 | 检查内容 | 工具/命令 |
|------|------|---------|----------|
| G1 | Schema Validation | 输出格式、类型、必填字段 | `jsonschema`, `pydantic` |
| G2 | Dependency Check | import 存在、版本兼容 | `pip check`, `import` 验证 |
| G3 | Security Scan | SQL 注入、XSS、硬编码密钥 | `bandit`, `semgrep` |
| G4 | Unit Test | 单元测试通过率 | `pytest` |
| G5 | Integration Test | 端到端流程测试 | `pytest -m integration` |
| G6 | Performance Benchmark | 响应时间、内存占用 | `pytest-benchmark`, `memory_profiler` |
| G7 | Documentation Check | docstring 覆盖率、API 文档 | `interrogate`, 自定义检查 |
| G8 | Final Review | 综合检查 + 变更摘要 | 独立 Evaluator Agent (只读) |

```python
"""G1-G8 Gate 验证系统 Python 实现"""
from dataclasses import dataclass
from enum import Enum
import subprocess
import json

class GateStatus(Enum):
    PASS = "pass"
    FAIL = "fail"
    SKIP = "skip"

@dataclass
class GateResult:
    gate_id: str
    status: GateStatus
    message: str
    details: dict | None = None

class GateSystem:
    """确定性验证 Gate 系统"""

    def __init__(self, project_dir: str):
        self.project_dir = project_dir
        self.gates = [
            ("G1", "Schema Validation",  self.g1_schema_validation),
            ("G2", "Dependency Check",    self.g2_dependency_check),
            ("G3", "Security Scan",       self.g3_security_scan),
            ("G4", "Unit Test",           self.g4_unit_test),
            ("G5", "Integration Test",    self.g5_integration_test),
            ("G6", "Performance Benchmark", self.g6_performance),
            ("G7", "Documentation Check", self.g7_doc_check),
            ("G8", "Final Review",        self.g8_final_review),
        ]

    def run_all(self, changed_files: list[str]) -> list[GateResult]:
        """依次执行所有 Gate, 遇到失败立即停止"""
        results = []
        for gate_id, name, gate_func in self.gates:
            result = gate_func(changed_files)
            results.append(result)
            print(f"  [{gate_id}] {name}: {result.status.value} - {result.message}")
            if result.status == GateStatus.FAIL:
                print(f"  ❌ 在 {gate_id} 失败, 停止后续 Gate")
                break
        return results

    def g1_schema_validation(self, files: list[str]) -> GateResult:
        """G1: 检查 Python 文件语法是否合法"""
        for f in files:
            if f.endswith(".py"):
                r = subprocess.run(
                    ["python", "-m", "py_compile", f],
                    capture_output=True, text=True
                )
                if r.returncode != 0:
                    return GateResult("G1", GateStatus.FAIL,
                        f"语法错误: {f}", {"stderr": r.stderr})
        return GateResult("G1", GateStatus.PASS, "所有文件语法合法")

    def g2_dependency_check(self, files: list[str]) -> GateResult:
        """G2: 检查 import 的依赖是否已安装"""
        r = subprocess.run(
            ["pip", "check"], capture_output=True, text=True
        )
        if r.returncode != 0:
            return GateResult("G2", GateStatus.FAIL,
                "依赖冲突", {"stdout": r.stdout})
        return GateResult("G2", GateStatus.PASS, "依赖检查通过")

    def g3_security_scan(self, files: list[str]) -> GateResult:
        """G3: 安全扫描 (使用 bandit)"""
        py_files = [f for f in files if f.endswith(".py")]
        if not py_files:
            return GateResult("G3", GateStatus.SKIP, "无 Python 文件")
        r = subprocess.run(
            ["bandit", "-r", "-f", "json"] + py_files,
            capture_output=True, text=True
        )
        if r.returncode != 0:
            try:
                issues = json.loads(r.stdout).get("results", [])
                high = [i for i in issues if i["issue_severity"] == "HIGH"]
                if high:
                    return GateResult("G3", GateStatus.FAIL,
                        f"发现 {len(high)} 个高危安全问题", {"issues": high})
            except json.JSONDecodeError:
                pass
        return GateResult("G3", GateStatus.PASS, "安全扫描通过")

    def g4_unit_test(self, files: list[str]) -> GateResult:
        """G4: 运行单元测试"""
        r = subprocess.run(
            ["pytest", "--tb=short", "-q", self.project_dir],
            capture_output=True, text=True, timeout=120
        )
        if r.returncode != 0:
            return GateResult("G4", GateStatus.FAIL,
                "单元测试失败", {"stdout": r.stdout, "stderr": r.stderr})
        return GateResult("G4", GateStatus.PASS, f"测试通过: {r.stdout.strip().split(chr(10))[-1]}")

    def g5_integration_test(self, files: list[str]) -> GateResult:
        """G5: 集成测试"""
        r = subprocess.run(
            ["pytest", "-m", "integration", "--tb=short", "-q", self.project_dir],
            capture_output=True, text=True, timeout=300
        )
        if r.returncode != 0 and "no tests ran" not in r.stdout:
            return GateResult("G5", GateStatus.FAIL,
                "集成测试失败", {"stdout": r.stdout})
        return GateResult("G5", GateStatus.PASS, "集成测试通过")

    def g6_performance(self, files: list[str]) -> GateResult:
        """G6: 性能基准 (简化版)"""
        # 生产中可接入 pytest-benchmark 或自定义基准
        return GateResult("G6", GateStatus.SKIP, "性能基准 (按需启用)")

    def g7_doc_check(self, files: list[str]) -> GateResult:
        """G7: 文档覆盖率检查"""
        missing = []
        for f in files:
            if f.endswith(".py"):
                with open(f) as fh:
                    content = fh.read()
                    if "def " in content and '"""' not in content:
                        missing.append(f)
        if missing:
            return GateResult("G7", GateStatus.FAIL,
                f"{len(missing)} 个文件缺少 docstring", {"files": missing})
        return GateResult("G7", GateStatus.PASS, "文档检查通过")

    def g8_final_review(self, files: list[str]) -> GateResult:
        """G8: 最终审核 — 可接入独立 Evaluator Agent"""
        # 生产中: 启动只读 Agent 做 code review
        return GateResult("G8", GateStatus.PASS, "最终审核通过")


# ---- 使用示例 ----
# gate_system = GateSystem("/path/to/project")
# results = gate_system.run_all(["src/auth.py", "src/api.py"])
# all_passed = all(r.status != GateStatus.FAIL for r in results)
```

#### Hook Interception (工具调用拦截)

Hook 在 Agent 调用工具**之前**进行拦截，实现参数过滤、权限控制、审计日志:

```
Agent 决定调用工具
        │
        ▼
┌──────────────────┐
│   Pre-Hook 拦截   │
│                  │
│ • 参数校验        │ ─── 不合法 → 拒绝执行, 返回错误信息给 Agent
│ • 权限检查        │
│ • 危险操作拦截    │ ─── 危险 → 请求 Human Approval
│ • 审计日志        │
└───────┬──────────┘
        │ 通过
        ▼
┌──────────────────┐
│   执行工具        │
└───────┬──────────┘
        │
        ▼
┌──────────────────┐
│  Post-Hook 处理   │
│                  │
│ • 结果清洗        │
│ • 敏感信息脱敏    │
│ • 结果缓存        │
└──────────────────┘
```

```python
"""Hook Interception 实现"""
from typing import Callable
from functools import wraps

class HookRegistry:
    """工具调用拦截器注册中心"""

    def __init__(self):
        self.pre_hooks: dict[str, list[Callable]] = {}   # 工具名 → 前置钩子列表
        self.post_hooks: dict[str, list[Callable]] = {}  # 工具名 → 后置钩子列表

    def before(self, tool_name: str):
        """注册前置拦截器"""
        def decorator(func):
            self.pre_hooks.setdefault(tool_name, []).append(func)
            return func
        return decorator

    def after(self, tool_name: str):
        """注册后置拦截器"""
        def decorator(func):
            self.post_hooks.setdefault(tool_name, []).append(func)
            return func
        return decorator

    def execute_with_hooks(self, tool_name: str, tool_func: Callable, args: dict):
        # 1. 执行前置钩子
        for hook in self.pre_hooks.get(tool_name, []):
            args = hook(tool_name, args)  # 钩子可修改参数
            if args is None:
                return "[Hook 拦截] 操作被拒绝"

        # 2. 执行工具
        result = tool_func(**args)

        # 3. 执行后置钩子
        for hook in self.post_hooks.get(tool_name, []):
            result = hook(tool_name, result)

        return result


# ---- 使用示例 ----
hooks = HookRegistry()

@hooks.before("shell_exec")
def block_dangerous_commands(tool_name, args):
    """拦截危险 shell 命令"""
    cmd = args.get("command", "")
    blocked = ["rm -rf /", "DROP TABLE", "format", "> /dev/sda"]
    if any(b in cmd for b in blocked):
        print(f"[HOOK] 拦截危险命令: {cmd}")
        return None  # 返回 None 表示拒绝
    return args

@hooks.before("file_write")
def restrict_write_paths(tool_name, args):
    """限制文件写入路径"""
    path = args.get("path", "")
    allowed_prefixes = ["/workspace/", "/tmp/"]
    if not any(path.startswith(p) for p in allowed_prefixes):
        print(f"[HOOK] 拒绝写入受限路径: {path}")
        return None
    return args
```

### 阿里巴巴 Harness 实践案例: 三层加载模型

阿里巴巴云效团队将 Harness Engineering 落地为一套完整的三层架构:

```
┌──────────────────────────────────────────────────────────────┐
│  Layer 1: 持久入口 (Session-Persistent)                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ CLAUDE.md (≤8K tokens)                                │  │
│  │ • 项目概述、技术栈、核心约束                              │  │
│  │ • 引用 Layer 2 规则文件的路径                             │  │
│  │                                                        │  │
│  │ CLAUDE.local.md (个人配置, .gitignore)                  │  │
│  │ • 开发者个人偏好、本地路径                                │  │
│  └────────────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────────────┤
│  Layer 2: 原子规则 (On-Demand Rules)                         │
│  ┌──────────┐ ┌──────────────────┐ ┌────────────────────┐   │
│  │ build.md │ │ branch-hygiene.md│ │ api-conventions.md │   │
│  └──────────┘ └──────────────────┘ └────────────────────┘   │
│  ┌────────────────┐ ┌──────────────┐ ┌────────────────┐     │
│  │ test-policy.md │ │ security.md  │ │ commit-msg.md  │     │
│  └────────────────┘ └──────────────┘ └────────────────┘     │
│  ┌──────────────────────┐                                    │
│  │ error-handling.md    │  共 7 个原子规则文件                 │
│  └──────────────────────┘                                    │
├──────────────────────────────────────────────────────────────┤
│  Layer 3: 角色 Agent 层 (Multi-Role Pipeline)                │
│                                                              │
│  ┌────────────┐                                              │
│  │ Dispatcher │  根据任务类型分发                              │
│  └─────┬──────┘                                              │
│        ▼                                                     │
│  ┌──────────────┐                                            │
│  │ Orchestrator │  编排执行顺序                                │
│  └─────┬────────┘                                            │
│        │                                                     │
│   ┌────▼────┐  ┌──────────┐  ┌──────────┐                   │
│   │ 需求分析 │  │ 技术架构  │  │ 质量守卫  │  3-Role Review   │
│   │ Agent   │  │ Agent    │  │ Agent    │                   │
│   │ (只读)  │  │ (设计)   │  │ (测试)   │                   │
│   └─────────┘  └──────────┘  └──────────┘                   │
└──────────────────────────────────────────────────────────────┘
```

**每个规则文件的内容示例** (`branch-hygiene.md`):

```markdown
# 分支管理规则 (branch-hygiene.md)

## 强制规则
- 永远不要直接在 main/master 分支上提交
- 功能分支命名: feat/<ticket-id>-<简短描述>
- 修复分支命名: fix/<ticket-id>-<简短描述>
- 提交前必须 rebase 到最新 main

## 事故来源
- 2024-03: Agent 直接 push 到 main, 触发生产部署, 造成 2 小时停机
- 2025-01: Agent 用 force push 覆盖了同事 3 天的工作
```

### "Thin Main Session" 哲学

> **核心思想**: 主会话只做执行，不做思考; 所有规划交给专门的 Planning Agent。

```
传统模式 (Fat Session):
┌─────────────────────────────────────┐
│           Main Session              │
│  分析需求 → 制定计划 → 编码 → 测试   │  所有工作在同一个上下文
│  → 调试 → 重构 → 文档 → ...         │  上下文迅速膨胀, 质量下降
└─────────────────────────────────────┘

Thin Main Session:
┌────────────────────────────────────────────────────────┐
│  Planning Agent (独立会话)                               │
│  • 分析需求                                             │
│  • 分解为原子任务列表                                     │
│  • 写入 tasks.json                                     │
└────────────────┬───────────────────────────────────────┘
                 │ tasks.json
                 ▼
┌────────────────────────────────────────────────────────┐
│  Main Session (Thin — 只做执行)                          │
│  while tasks.json 有未完成任务:                          │
│      task = 读取下一个任务                                │
│      执行 task (编码 / 测试 / 文档)                       │
│      通过 Gate 验证                                      │
│      标记 task 完成                                      │
│  # 上下文只包含: 当前任务 + 规则 + 最近结果               │
│  # 每完成一个任务可做 Context Reset                       │
└────────────────────────────────────────────────────────┘
```

**为什么 Thin 更好?**

| 维度 | Fat Session | Thin Main Session |
|------|------------|-------------------|
| 上下文大小 | 持续增长, 最终耗尽窗口 | 恒定小体积 |
| 注意力质量 | 信息被淹没 | 聚焦当前任务 |
| 失败恢复 | 整个会话重来 | 只重做当前任务 |
| 并行化 | 不可能 | 可启动多个 Worker |
| 可观测性 | 难以追踪 | tasks.json 即进度看板 |

### Harness vs 传统软件工程对比

| 维度 | 传统软件工程 | Harness Engineering |
|------|------------|-------------------|
| **执行者** | 人类开发者 | AI Agent |
| **代码审查** | PR Review (人审人) | Gate System (代码审 AI) |
| **CI/CD** | 代码提交后触发 | Agent 每步产出都触发验证 |
| **分支策略** | 约定俗成 | 硬编码规则, Agent 无法违反 |
| **错误处理** | 开发者判断 | 确定性检查 + 自动回滚 |
| **知识传承** | 文档 + 口口相传 | AGENTS.md + 规则文件 (Agent 可读) |
| **安全** | 权限管理 (人) | Hook 拦截 + 工具白名单 (Agent) |
| **迭代速度** | 天/周级 | 分钟/小时级 |
| **验证密度** | 提交时验证一次 | 每个原子操作都验证 |
| **质量保证** | 依赖开发者经验 | 依赖 Gate 规则的完备性 |

> **总结**: Harness Engineering 本质上是把传统软件工程中的**隐性知识** (约定、经验、直觉)
> 转化为**显性规则** (Gate 函数、Hook 拦截、规则文件)，让 AI Agent 可以可靠地执行。
>
> 人类的角色从"执行者"变为"规则设计者"——你不再写代码，你写**让 AI 写好代码的规则**。

---

<a id="s07"></a>

## 07 · 可观测性 (Observability)

### 监控仪表盘

```
┌─────────────────────────────────────────────────────┐
│  Task: task-20250715-001  Status: COMPLETED         │
│                                                     │
│  总步数: 7  │  耗时: 12s  │  Token: 15.2K  │ $0.02 │
│  工具调用: 4 │  成功率: 100%                         │
│                                                     │
│  Timeline:                                          │
│  ├── Step 1: Think (0.8s) → search (1.2s)          │
│  ├── Step 2: Think (0.6s) → calculator (0.1s)      │
│  ├── Step 3: Think (0.7s) → search (1.5s)          │
│  └── Step 4: Think (1.1s) → Final Answer           │
└─────────────────────────────────────────────────────┘
```

### 追踪数据结构

```python
import uuid
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class StepTrace:
    step_number: int
    action: str | None = None
    observation: str | None = None
    input_tokens: int = 0
    output_tokens: int = 0
    duration_ms: int = 0
    tool_success: bool = True

@dataclass
class TaskTrace:
    task_id: str = field(default_factory=lambda: str(uuid.uuid4())[:8])
    user_query: str = ""
    steps: list[StepTrace] = field(default_factory=list)
    status: str = "running"

    @property
    def total_tokens(self):
        return sum(s.input_tokens + s.output_tokens for s in self.steps)

    @property
    def total_cost_usd(self):
        inp = sum(s.input_tokens for s in self.steps) * 0.15 / 1e6
        out = sum(s.output_tokens for s in self.steps) * 0.60 / 1e6
        return inp + out

    def summary(self):
        return (f"Task {self.task_id} | {self.status} | "
                f"步数:{len(self.steps)} Token:{self.total_tokens:,} "
                f"成本:${self.total_cost_usd:.4f}")
```

> **生产观测工具推荐**:

| 工具 | 类型 | 特点 | 定价 |
|------|------|------|------|
| **LangSmith** | 商业 SaaS | LangChain 原生集成, 评估框架强 | 按 trace 付费 |
| **Langfuse** | 开源 (MIT) | 可自托管, 数据主权, LangChain/LlamaIndex 集成 | 免费 (自托管) |
| **OpenTelemetry** | 开源标准 | 通用追踪标准, 与 Jaeger/Grafana 集成 | 看后端选择 |
| **Arize Phoenix** | 开源 | LLM 专用, 评估+追踪+Playground | 免费 |

> **选择建议**: 个人项目/POC 用 Langfuse (一键 Docker 部署)；企业用 LangSmith (如果已用 LangChain) 或 Langfuse Cloud。

---

<a id="s08"></a>

## 08 · 错误处理模式

### 弹性工具执行器

```python
import time

class ResilientToolExecutor:
    def __init__(self, max_retries=3, retry_delay=1.0):
        self.max_retries = max_retries
        self.retry_delay = retry_delay

    def execute(self, tool_func, tool_name, args, fallback_func=None):
        for attempt in range(1, self.max_retries + 1):
            try:
                return tool_func(**args), True
            except Exception as e:
                print(f"[工具错误] {tool_name} 第{attempt}次: {e}")
                if attempt < self.max_retries:
                    time.sleep(self.retry_delay * attempt)

        if fallback_func:
            try:
                return f"[回退] {fallback_func(**args)}", True
            except Exception:
                pass

        return f"工具 {tool_name} 失败(已重试{self.max_retries}次)，请换方法。", False
```

### 无限循环检测

```python
def detect_loop(action_history: list[dict], window: int = 4) -> bool:
    if len(action_history) < window:
        return False
    recent = [f"{a['name']}:{a.get('args','')}" for a in action_history[-window:]]
    # 完全重复
    if len(set(recent)) == 1:
        return True
    # 交替重复 (A→B→A→B)
    if window >= 4 and recent[0] == recent[2] and recent[1] == recent[3]:
        return True
    return False
```

---

<a id="s09"></a>

## 09 · Guardrails: Agent 安全防护

> Agent 拥有工具调用能力意味着它可以产生真实的副作用（删除文件、发送邮件、修改数据库）。
> **没有 Guardrails 的 Agent 不能上生产。**

### 三层防护体系

```
输入层 (Input Guard)
  ├── Prompt 注入检测 (Prompt Injection Detection)
  ├── 输入长度/格式校验
  └── 敏感信息脱敏 (PII Masking)
      │
工具层 (Tool Guard)
  ├── 工具白名单 (allowedTools)
  ├── 参数校验 (Schema Validation)
  ├── 破坏性操作确认 (Human Approval)
  └── 调用频率限制 (Rate Limiting)
      │
输出层 (Output Guard)
  ├── 内容审核 (Content Moderation)
  ├── 敏感信息过滤
  └── 幻觉检测 (Grounding Check)
```

```python
"""三层 Guardrails 实现"""
import re

class AgentGuardrails:
    # ---- 输入层 ----
    def check_input(self, user_input: str) -> str:
        # 1. Prompt 注入检测
        injection_patterns = [
            r"ignore.*previous.*instructions",
            r"system\s*prompt",
            r"你是.*不要.*遵守",
        ]
        for pattern in injection_patterns:
            if re.search(pattern, user_input, re.IGNORECASE):
                raise ValueError("检测到潜在的 Prompt 注入攻击")

        # 2. PII 脱敏
        user_input = re.sub(r'\b\d{11}\b', '[PHONE]', user_input)  # 手机号
        user_input = re.sub(r'\b\d{18}\b', '[ID_CARD]', user_input)  # 身份证
        return user_input

    # ---- 工具层 ----
    def check_tool_call(self, tool_name: str, args: dict) -> bool:
        DESTRUCTIVE_TOOLS = {"delete_file", "drop_table", "send_email"}
        if tool_name in DESTRUCTIVE_TOOLS:
            print(f"⚠️ 危险操作: {tool_name}({args})")
            confirm = input("确认执行? [y/N]: ")
            return confirm.lower() == 'y'
        return True

    # ---- 输出层 ----
    def check_output(self, output: str) -> str:
        # 敏感信息过滤
        output = re.sub(r'(?:api[_-]?key|token|password)\s*[:=]\s*\S+',
                       '[REDACTED]', output, flags=re.IGNORECASE)
        return output
```

> **工具推荐**:
> - **NeMo Guardrails** (NVIDIA): 用 Colang 定义对话流规则，支持 topic 限制和 jailbreak 检测
> - **Guardrails AI**: Python DSL 定义输出校验规则，自动修正不合规输出
> - **LLM Guard**: 开源输入/输出安全扫描器，检测 prompt 注入、PII、有害内容

---

<a id="s10"></a>

## 10 · 三大模式速查表

```
┌──────────────┬────────────────┬──────────────────┬─────────────────┐
│              │    ReAct       │ Plan-and-Execute │   Reflection    │
├──────────────┼────────────────┼──────────────────┼─────────────────┤
│ 核心思想     │ 边想边做        │ 先规划再执行      │ 生成后改进       │
│ 类比         │ 即兴演讲        │ 写提纲后演讲      │ 演讲后复盘       │
│ 循环类型     │ Think-Act-Obs  │ Plan-Exec-Replan │ Gen-Critic-Rev  │
│ 适合任务     │ 简单工具任务    │ 多步骤复杂任务    │ 创作/代码生成    │
│ 步骤数       │ 1-10           │ 3-20             │ 2-6轮           │
│ 成本         │ 低-中          │ 中               │ 中-高           │
└──────────────┴────────────────┴──────────────────┴─────────────────┘
```

**决策流程:**

```
新任务 → 需要工具? ─No─→ 直接 LLM
                    │Yes
              步骤 >= 5? ─No─→ ReAct
                    │Yes
              Plan-and-Execute
                    │
          质量要求高? ─Yes─→ + Reflection
```

---

<a id="s11"></a>

## 11 · 系列总结

```
25.01: ReAct (反应式)        25.02: Plan-Exec (规划式)
  while+LLM+Tools              Planner+Executor+Replanner
  Think→Act→Observe             Plan→Execute→Replan
  适合: 简单工具任务             适合: 复杂多步任务
       │                            │
       └─────────┐    ┌─────────────┘
                 ▼    ▼
25.03: Reflection (改进式)   25.04: 高级+生产
  Generate→Critique→Revise     模式组合/LATS/Context Engineering
  Reflexion(带记忆)             长时运行 Harness/预算/缓存/监控
  适合: 高质量输出               适合: 生产环境
```

> **五条黄金原则**:
> 1. 永远设置 `max_steps`
> 2. 永远设置 Token 预算
> 3. 永远记录 Trace
> 4. 永远有降级策略
> 5. 从简单模式开始，按需升级

---

<a id="s12"></a>

## 12 · Anthropic 模式完整映射

```
本系列与 Anthropic "Building Effective Agents" 的对应关系:

┌────────────────────────────────────────────────────────────────┐
│         Anthropic 模式          │    本系列覆盖位置             │
├─────────────────────────────────┼────────────────────────────────┤
│ Augmented LLM (增强型 LLM)     │ 25.01 §1 基础积木              │
│ Prompt Chaining (提示链)       │ 25.02 §1.1                     │
│ Routing (路由)                 │ 25.02 §1.2                     │
│ Parallelization (并行化)       │ 25.02 §7 (Sectioning/Voting)  │
│ Orchestrator-Workers           │ 25.02 Plan-and-Execute        │
│ Evaluator-Optimizer            │ 25.03 Reflection              │
│ Autonomous Agent (自主循环)    │ 25.01 ReAct 循环              │
│ Context Engineering            │ 25.04 §5 (本节)               │
│ Long-Running Harness           │ 25.04 §6 (本节)               │
└─────────────────────────────────┴────────────────────────────────┘
```

---

[← 上一篇 · Reflection 与自我修正](Day03-Reflection与自我修正循环.md) · [本单元目录](../../CATALOG.md#unit-25) · [选择下一条路线 →](../../README.md)
