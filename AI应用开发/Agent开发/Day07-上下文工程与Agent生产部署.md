# 上下文管理与 Agent 部署

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [24 Agent 工具与协作](../../CATALOG.md#unit-24) · 第 07 课

> **学习目标**　上下文预算有限时，如何决定保留、压缩或检索哪些信息？

<details>
<summary>本篇目录 · 7 节</summary>

- [01 · 从 Prompt Engineering 到 Context Engineering](#s01)
- [02 · 六大核心技术](#s02)
- [03 · RSIE-P 质量评估框架](#s03)
- [04 · 生产最佳实践](#s04)
- [05 · Agent 工程成熟度金字塔](#s05)
- [06 · 生产部署架构](#s06)
- [07 · 动手练习](#s07)

</details>

<a id="s01"></a>

## 01 · 从 Prompt Engineering 到 Context Engineering

### 演进路径

> **三个时代的演进**: 从"写好提示词"到"工程化管理上下文"再到"理解用户意图"。

```
2023: Prompt Engineering（提示词工程）
  → 关注: 如何写好一段提示词 | 粒度: 单次调用 | 核心: 措辞、格式、Few-shot

2024-2025: Context Engineering（上下文工程）
  → 关注: 如何构建LLM需要的完整信息环境 | 粒度: 系统级 | 核心: 检索、压缩、布局、记忆

未来: Intent Engineering（意图工程）
  → 关注: 准确理解和满足用户真实意图 | 粒度: 用户目标级 | 核心: 意图识别、自主规划
```

### Karpathy 的定义

> **Andrej Karpathy**: "Context Engineering is the art and science of filling the context window with just the right information for the next step."
>
> 在恰当的时机，将恰当的信息，以恰当的格式，填入上下文窗口，让 LLM 做出最优决策。

```
❌ 错误: System Prompt + 全部对话历史 + 所有文档 → 塞满窗口
✓ 正确: 精心选择、压缩、组织信息 → 高效利用每个token

类比: Prompt Engineering = 写菜谱 | Context Engineering = 建设整个厨房
```

---

<a id="s02"></a>

## 02 · 六大核心技术

### 写入时索引（Write-time Indexing）

> 数据写入时就做好索引和预处理，而非查询时临时处理。

```python
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import FAISS
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_core.documents import Document

class WriteTimeIndexer:
    def __init__(self):
        self.embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
        self.splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
        self.vectorstore, self.docs = None, []

    def index_document(self, content: str, metadata: dict):
        chunks = self.splitter.split_text(content)
        for i, chunk in enumerate(chunks):
            self.docs.append(Document(page_content=chunk,
                metadata={**metadata, "chunk_index": i, "total_chunks": len(chunks)}))
        self.vectorstore = FAISS.from_documents(self.docs, self.embeddings)

    def retrieve(self, query: str, top_k: int = 5) -> list[Document]:
        if not self.vectorstore: return []
        return self.vectorstore.similarity_search(query, k=top_k)
```

### 读取时检索（Read-time Retrieval）

> LLM 需要信息时，实时检索最相关的内容。

```python
class SmartRetriever:
    def __init__(self, indexer: WriteTimeIndexer):
        self.indexer = indexer

    def multi_query_retrieve(self, query: str, top_k: int = 5) -> list[str]:
        """多查询检索：改写查询为多个变体，扩大召回"""
        from langchain_openai import ChatOpenAI
        from langchain_core.messages import HumanMessage
        llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.7)
        response = llm.invoke([HumanMessage(content=f"将以下查询改写为3个版本，换行分隔：\n{query}")])
        queries = [query] + response.content.strip().split("\n")
        all_results, seen = [], set()
        for q in queries:
            for doc in self.indexer.retrieve(q.strip(), top_k=top_k):
                if doc.page_content not in seen:
                    seen.add(doc.page_content)
                    all_results.append(doc.page_content)
        return all_results[:top_k]
```

### 上下文压缩（Context Compression）

> 在有限的 Context Window 中装更多有效信息。

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

class ContextCompressor:
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

    def compress_document(self, document: str, query: str, max_tokens: int = 200) -> str:
        prompt = f"针对查询'{query}'，从文档中提取最相关信息，压缩到{max_tokens}字以内：\n{document}"
        return self.llm.invoke([HumanMessage(content=prompt)]).content

    def compress_conversation(self, messages: list[dict], keep_recent: int = 3) -> str:
        if len(messages) <= keep_recent:
            return "\n".join(f"{m['role']}: {m['content']}" for m in messages)
        old, recent = messages[:-keep_recent], messages[-keep_recent:]
        text = "\n".join(f"{m['role']}: {m['content']}" for m in old)
        summary = self.llm.invoke([HumanMessage(content=f"用3-5句话总结对话要点：\n{text}")]).content
        recent_text = "\n".join(f"{m['role']}: {m['content']}" for m in recent)
        return f"[摘要] {summary}\n\n[最近对话]\n{recent_text}"
```

### 分层布局（Hierarchical Layout）

> 上下文窗口中的信息要有清晰层次结构。

```
┌──────────────────────────────────────────┐
│ Layer 1: System Identity (系统身份)       │ ← 最高优先级
│ Layer 2: Rules & Constraints (规则约束)   │
│ Layer 3: Retrieved Context (检索上下文)   │
│ Layer 4: Memory (用户记忆)               │
│ Layer 5: Conversation (对话历史摘要)      │
│ Layer 6: Current Query (当前查询)         │ ← 最新信息
└──────────────────────────────────────────┘
```

### 记忆管理（Memory Management）

> 参考 24.06 完整设计。核心：短期用 Context Window，长期用向量库+知识图谱，通过检索桥接。

### 动态适配（Dynamic Adaptation）

> 根据任务类型和复杂度，动态调整上下文构建策略。

```python
class DynamicContextBuilder:
    def __init__(self):
        self.compressor = ContextCompressor()

    def build_context(self, query: str, docs: list[str], history: list[dict]) -> str:
        complexity = self._estimate_complexity(query)
        if complexity == "simple":
            ctx_docs, ctx_hist = docs[:2], history[-2:]
        elif complexity == "medium":
            ctx_docs, ctx_hist = docs[:4], history[-4:]
        else:
            ctx_docs, ctx_hist = docs[:8], history
        parts = []
        if ctx_docs: parts.append("## 参考资料\n" + "\n---\n".join(ctx_docs))
        if ctx_hist: parts.append(f"## 对话历史\n{self.compressor.compress_conversation(ctx_hist)}")
        parts.append(f"## 当前问题\n{query}")
        return "\n\n".join(parts)

    def _estimate_complexity(self, query: str) -> str:
        if len(query) < 20: return "simple"
        if any(kw in query for kw in ["对比", "分析", "设计", "架构"]): return "complex"
        return "medium"
```

---

<a id="s03"></a>

## 03 · RSIE-P 质量评估框架

| 维度 | 英文 | 含义 | 反面案例 |
|------|------|------|----------|
| **相关性** | Relevance | 信息与当前任务直接相关 | 塞入无关背景介绍 |
| **充分性** | Sufficiency | 信息足够完成任务 | 缺少关键参数或约束 |
| **隔离性** | Isolation | 不同来源信息互不干扰 | 多个文档内容混淆 |
| **经济性** | Economy | 用最少token传递最多信息 | 冗长重复内容 |
| **溯源性** | Provenance | 信息来源可追踪 | 无法验证数据可靠性 |

```
✗ 差的上下文: "团队成立于2020年...负责人是甲...用户问：如何配置HPA？" → 大量无关信息
✓ 好的上下文: "[K8s文档] HPA配置需指定metrics... [用户环境] K8s 1.28, CPU 60%
              用户问：如何配置HPA？" → 高相关、信息充分、来源清晰
```

---

### Anthropic 上下文工程进阶策略 (2025.9)

> **来源**: Anthropic, *"Effective Context Engineering for AI Agents"* (2025.9.29)
> **核心观点**: "给定 LLM 受限于有限的注意力预算，好的 Context Engineering 意味着找到最小的高信号 token 集合，
> 最大化期望输出的可能性。"

#### Anthropic 四大策略维度

```
上下文工程的四个操作维度:

┌───────────────────────────────────────────────────────┐
│                   上下文窗口                            │
│                                                       │
│  ┌─────────┐   Write    ┌────────────────────────┐    │
│  │ Agent   │ ─────────→ │ 外部存储               │    │
│  │ 运行时  │ ◄───────── │ (Scratchpad/Memory/Git)│    │
│  │         │   Select   └────────────────────────┘    │
│  │         │                                         │
│  │         │ ──Compress──→ 摘要旧内容                 │
│  │         │                                         │
│  │         │ ──Isolate───→ 子Agent(独立上下文)        │
│  └─────────┘                                         │
└───────────────────────────────────────────────────────┘
```

##### Scratchpad / Memory Tool 模式

Anthropic 的 Research Agent 在运行时将计划写入 Memory 文件持久化:

```python
"""Anthropic Memory Tool 模式 (Client-Side)"""

# Memory Tool 是 client-side 的工具，存储由开发者管理
memory_tools = [
    {
        "name": "memory_write",
        "description": "将重要信息写入持久化存储，跨 session 保留",
        "parameters": {"key": "str", "value": "str"}
    },
    {
        "name": "memory_read",
        "description": "读取之前保存的信息",
        "parameters": {"key": "str"}
    }
]

# Agent 自主决定何时写入/读取记忆
# 例如: 研究任务开始时保存计划，避免上下文窗口超过200K tokens时丢失
```

##### Auto-Compaction vs Context Reset

```
两种上下文管理方式的对比:

Auto-Compaction (自动压缩):
  ├── 机制: 摘要对话历史中的旧内容，同一 Agent 继续运行
  ├── 优点: 保持对话连续性
  ├── 缺点: 上下文焦虑(Context Anxiety)可能残留
  └── 适用: 中等长度任务 (<100 轮)

Context Reset (上下文重置):
  ├── 机制: 完全清空上下文，启动全新 Agent，通过交接文档传递状态
  ├── 优点: 干净的上下文，无焦虑
  ├── 缺点: 交接文档必须足够完整
  └── 适用: 长时运行任务 (>100 轮)

Anthropic 发现: Claude Sonnet 4.5 的上下文焦虑严重到
单靠 Compaction 不足以支撑长时任务，Context Reset 效果更好。
```

##### Just-In-Time Context (即时上下文)

```python
"""Just-In-Time Context: 不预加载，按需拉取"""

# 传统方式: 预加载所有可能相关的上下文 (RAG)
# Just-In-Time: 只存储轻量标识符，需要时再拉取

class JITContextAgent:
    def __init__(self):
        self.file_registry = {}  # 只存路径，不存内容
        self.query_templates = {}  # 只存查询模板

    def add_knowledge_source(self, name: str, path: str):
        """注册知识源（只存路径）"""
        self.file_registry[name] = path  # 轻量!

    def retrieve_on_demand(self, source_name: str):
        """Agent 调用工具时才读取实际内容"""
        path = self.file_registry[source_name]
        with open(path) as f:
            return f.read()  # 按需加载

# 优势: 上下文窗口保持精简，只有真正需要的信息才进入
```

> **从 Prompt Engineering 到 Context Engineering 的转变**:
> - Prompt Engineering: 优化**一次性指令** (system prompt)
> - Context Engineering: 在 Agent 的**整个生命周期**中持续策展上下文
> - 随着 Agent 从单轮走向长时运行，Context Engineering 成为决定性能的关键因素

---

<a id="s04"></a>

## 04 · 生产最佳实践

### 可观测性（Observability）

> **生产第一要素**: 看不到的系统无法调试和优化。

```python
# 方案1: LangSmith（一行配置）
import os
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-key"

# 方案2: OpenTelemetry 自定义追踪
from opentelemetry import trace
tracer = trace.get_tracer("agent-service")

class ObservableAgent:
    def process(self, query: str) -> str:
        with tracer.start_as_current_span("agent.process") as span:
            span.set_attribute("query", query)
            with tracer.start_as_current_span("agent.retrieve"):
                docs = self._retrieve(query)
            with tracer.start_as_current_span("agent.llm_call") as llm_span:
                result = self._call_llm(query, docs)
                llm_span.set_attribute("tokens", result.get("tokens", 0))
            return result["content"]
```

#### Langfuse: 开源 LLM 观测平台

```python
"""Langfuse: 开源替代 LangSmith"""
# pip install langfuse

from langfuse import Langfuse
from langfuse.decorators import observe, langfuse_context

langfuse = Langfuse()  # 自动读取环境变量 LANGFUSE_PUBLIC_KEY, LANGFUSE_SECRET_KEY

@observe()  # 自动追踪函数调用
def rag_pipeline(query: str) -> str:
    # 检索 (自动记录延迟和结果)
    docs = retrieve(query)
    langfuse_context.update_current_observation(
        metadata={"retrieved_docs": len(docs)}
    )
    # 生成
    answer = generate(query, docs)
    return answer

# 也支持 LangChain 集成
from langfuse.callback import CallbackHandler
handler = CallbackHandler()
chain.invoke({"query": "..."}, config={"callbacks": [handler]})
```

| 维度 | LangSmith | Langfuse |
|------|-----------|---------|
| 开源 | ❌ 商业 | ✅ MIT |
| 自托管 | ❌ | ✅ Docker 一键部署 |
| 定价 | 按 trace 量 | 免费 (自托管) |
| LangChain 集成 | ✅ 原生 | ✅ Callback |
| 评估 | ✅ Evaluator | ✅ Score + 标注 |
| 适合 | LangChain 重度用户 | 需要自托管/数据主权 |

### 错误处理与重试

```python
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type
from openai import RateLimitError, APITimeoutError
import logging
logger = logging.getLogger(__name__)

@retry(stop=stop_after_attempt(3),
       wait=wait_exponential(multiplier=1, min=2, max=30),
       retry=retry_if_exception_type((RateLimitError, APITimeoutError)))
def call_llm_with_retry(client, messages, model="gpt-4o-mini"):
    return client.chat.completions.create(model=model, messages=messages)

def safe_tool_execution(tool_func, *args, **kwargs):
    try:
        return {"success": True, "result": tool_func(*args, **kwargs)}
    except TimeoutError:
        return {"success": False, "error": "执行超时"}
    except Exception as e:
        logger.error(f"工具 {tool_func.__name__} 异常: {e}")
        return {"success": False, "error": str(e)}
```

### 成本控制

```python
import tiktoken

class TokenBudgetManager:
    def __init__(self, max_per_request=10000, max_daily=100000):
        self.max_per_request = max_per_request
        self.max_daily = max_daily
        self.user_usage: dict[str, int] = {}
        self.encoder = tiktoken.encoding_for_model("gpt-4o-mini")

    def count_tokens(self, text: str) -> int:
        return len(self.encoder.encode(text))

    def check_budget(self, user_id: str, estimated_tokens: int) -> bool:
        usage = self.user_usage.get(user_id, 0)
        return (usage + estimated_tokens <= self.max_daily and
                estimated_tokens <= self.max_per_request)

    def record_usage(self, user_id: str, tokens: int):
        self.user_usage[user_id] = self.user_usage.get(user_id, 0) + tokens

    def select_model(self, complexity: str) -> str:
        """简单任务用mini($0.15/1M)，复杂任务用大模型($2.50/1M)"""
        return "gpt-4o" if complexity in ("complex", "creative") else "gpt-4o-mini"
```

### Human-in-the-Loop（人机协作）

> **关键决策需要人类审批**: 不能让 Agent 完全自主执行高风险操作。

```python
from langgraph.graph import StateGraph, START, END
from langgraph.types import interrupt
from langgraph.checkpoint.memory import MemorySaver
from typing import Annotated, TypedDict
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[list, add_messages]
    pending_action: str
    approved: bool

def analyze_node(state: AgentState) -> dict:
    last_msg = state["messages"][-1].content
    high_risk = any(kw in last_msg for kw in ["删除", "drop", "rm -rf", "格式化"])
    return {"pending_action": last_msg if high_risk else "", "approved": not high_risk}

def human_review_node(state: AgentState) -> dict:
    approval = interrupt({"question": f"批准高风险操作？\n操作: {state['pending_action']}",
                          "options": ["approve", "deny"]})
    return {"approved": approval == "approve"}

def execute_node(state: AgentState) -> dict:
    msg = "操作已执行完成。" if state["approved"] else "操作已被拒绝。"
    return {"messages": [{"role": "assistant", "content": msg}]}

def route(state: AgentState) -> str:
    return "human_review" if state["pending_action"] and not state["approved"] else "execute"

graph = StateGraph(AgentState)
graph.add_node("analyze", analyze_node)
graph.add_node("human_review", human_review_node)
graph.add_node("execute", execute_node)
graph.add_edge(START, "analyze")
graph.add_conditional_edges("analyze", route, {"human_review": "human_review", "execute": "execute"})
graph.add_edge("human_review", "execute")
graph.add_edge("execute", END)
app = graph.compile(checkpointer=MemorySaver())
```

### Guardrails（安全护栏）

> **三层防护**: 输入验证 → 工具调用验证 → 输出过滤。

```python
import re

class AgentGuardrails:
    @staticmethod
    def validate_input(user_input: str) -> tuple[bool, str]:
        """第一层：输入验证"""
        for pattern in [r"ignore\s+(previous|above)\s+instructions", r"you\s+are\s+now", r"<\s*script\s*>"]:
            if re.search(pattern, user_input, re.IGNORECASE):
                return False, "检测到潜在注入攻击"
        if re.search(r'\b\d{17}[\dXx]\b', user_input):
            return False, "请勿发送身份证号等敏感信息"
        if len(user_input) > 10000:
            return False, "输入过长"
        return True, "通过"

    @staticmethod
    def validate_tool_call(tool_name: str, args: dict) -> tuple[bool, str]:
        """第二层：工具调用验证"""
        if tool_name in {"delete_database", "format_disk", "exec_shell"}:
            return False, f"工具 {tool_name} 已被禁用"
        for k, v in args.items():
            if isinstance(v, str) and (".." in v or v.startswith("/")):
                return False, f"参数 {k} 包含不安全路径"
        return True, "通过"

    @staticmethod
    def filter_output(output: str) -> str:
        """第三层：输出过滤"""
        output = re.sub(r'(sk-|api[_-]?key[=:]\s*)[A-Za-z0-9]{20,}', r'\1***REDACTED***', output)
        output = re.sub(r'(?:10|172\.(?:1[6-9]|2\d|3[01])|192\.168)\.\d{1,3}\.\d{1,3}',
                        '***INTERNAL_IP***', output)
        return output
```

---

<a id="s05"></a>

## 05 · Agent 工程成熟度金字塔

```
                  ▲
                 / \        L4: 自主优化
                / L4 \      - 自动A/B测试、自适应策略、持续学习
               /──────\
              /   L3   \    L3: 可观测可控
             /          \   - 全链路追踪、成本监控、Human-in-the-Loop
            /────────────\
           /     L2       \  L2: 鲁棒可靠
          /                \ - 错误重试、优雅降级、安全护栏
         /──────────────────\
        /        L1          \ L1: 功能可用
       /                      \- 基本对话、工具调用、简单RAG
      /────────────────────────\
```

| 层级 | 名称 | 关键能力 | 投入重点 |
|------|------|----------|----------|
| L1 | 功能可用 | 对话、工具调用、RAG | 核心逻辑 |
| L2 | 鲁棒可靠 | 重试、降级、护栏、测试 | 异常处理 |
| L3 | 可观测可控 | 追踪、监控、HITL、预算 | 运维体系 |
| L4 | 自主优化 | A/B测试、自适应、持续学习 | 数据闭环 |

---

<a id="s06"></a>

## 06 · 生产部署架构

```
┌───────────────────────────────────────────────────┐
│                 生产环境部署架构                    │
├───────────────────────────────────────────────────┤
│ 用户请求 → [API Gateway] → [输入护栏]             │
│                               │                   │
│                         ┌─────▼─────┐ → LangSmith │
│                         │Agent服务   │   /OTel追踪 │
│                         │(FastAPI)  │             │
│                         └─┬───┬───┬─┘             │
│                ┌──────────┘   │   └─────┐         │
│                ▼              ▼         ▼         │
│          ┌─────────┐   ┌─────────┐ ┌────────┐    │
│          │ LLM API │   │ 向量DB  │ │ MCP工具│    │
│          └────┬────┘   └─────────┘ └────────┘    │
│          ┌────▼────┐                              │
│          │Token预算 │ ← 成本控制                   │
│          └─────────┘                              │
│  ┌───────┐  ┌──────────┐  ┌────────┐             │
│  │Redis  │  │PostgreSQL│  │消息队列│              │
│  │(缓存) │  │(长期记忆) │  │(异步)  │              │
│  └───────┘  └──────────┘  └────────┘             │
└───────────────────────────────────────────────────┘
```

### Claude Agent SDK 生产部署

> **Claude Agent SDK** (2025) 是 Anthropic 发布的 Agent 框架，将 Claude Code 的 Agent Loop 和工具集以 Python/TypeScript SDK 形式提供。

```python
"""Claude Agent SDK: 最小化 Agent"""
from claude_agent_sdk import query

# 基本使用 — 内置工具自动可用 (Read, Write, Edit, Bash, Grep, Glob...)
result = query(
    prompt="读取 src/main.py，找到所有 TODO 注释并修复它们",
    allowed_tools=["Read", "Edit", "Grep", "Glob", "Bash"],
    max_turns=30
)
print(result.result)  # Agent 执行完成后的最终回复
```

```
Claude Agent SDK 核心特性:

┌─────────────────────────────────────────────────┐
│  Claude Agent SDK                                │
│                                                  │
│  内置工具: Read, Write, Edit, Bash, Grep, Glob,  │
│          WebSearch, WebFetch, Agent (子Agent)     │
│                                                  │
│  权限控制: allowedTools / disallowedTools         │
│           permission_mode (auto/ask/deny)        │
│                                                  │
│  上下文管理: 自动 Compaction (长任务不超窗口)      │
│                                                  │
│  Hook 系统: PreToolUse, PostToolUse, Stop 等      │
│                                                  │
│  子Agent: 支持并行执行、独立上下文隔离              │
│                                                  │
│  MCP 集成: 原生支持 MCP Server 连接               │
└─────────────────────────────────────────────────┘
```

| 维度 | LangGraph | Claude Agent SDK |
|------|-----------|-----------------|
| 定位 | 通用图状态机 | Claude 原生 Agent |
| 工具 | 需自定义 | 内置 (文件/Shell/搜索) |
| 模型 | 任意 LLM | 仅 Claude |
| 扩展 | 代码级 (Node/Edge) | Hook + MCP |
| 部署 | LangGraph Platform | Docker/K8s/子进程 |
| 适合 | 多模型、复杂 Workflow | Claude 生态、快速原型 |

---

<a id="s07"></a>

## 07 · 动手练习

### 练习1: 完整上下文构建管道

构建 ContextPipeline 类，依次执行：检索文档 → 压缩文档 → 加载记忆 → 分层组装上下文。

### 练习2: 成本控制中间件

为 FastAPI Agent 服务添加成本控制中间件：每用户每日 token 限额，超限返回友好提示。

### 练习3: 完整安全护栏

实现三层护栏系统（输入检测 / 工具验证 / 输出过滤），编写测试用例验证有效性。

---

[← 上一篇 · Agent 短期与长期记忆](Day06-Agent记忆系统设计.md) · [本单元目录](../../CATALOG.md#unit-24) · [下一篇 · ReAct 推理与行动循环 →](../Agentic-Loop/Day01-Agent-Loop基础与ReAct模式.md)
