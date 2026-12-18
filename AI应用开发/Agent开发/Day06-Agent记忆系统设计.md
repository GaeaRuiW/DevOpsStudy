# Agent 短期与长期记忆

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [24 Agent 工具与协作](../../CATALOG.md#unit-24) · 第 06 课

> **学习目标**　如何区分会话状态与需要跨会话保留的信息？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么 Agent 需要记忆](#s01)
- [02 · 人类记忆 → Agent 记忆映射](#s02)
- [03 · 记忆分类详解](#s03)
- [04 · 记忆实现方案](#s04)
- [05 · 前沿研究进展](#s05)
- [06 · LangGraph 记忆实现](#s06)
- [07 · 完整记忆架构](#s07)
- [08 · 方案对比](#s08)
- [09 · 动手练习](#s09)

</details>

<a id="s01"></a>

## 01 · 为什么 Agent 需要记忆

> **核心痛点**: 没有记忆的 Agent 每次对话都"失忆"，无法积累经验或记住用户偏好。

```
没有记忆:  用户: 我叫张三  →  Agent: 你好张三！
          用户: 我叫什么？ →  Agent: 抱歉我不知道  ← 完全失忆！
有记忆:    用户: 我叫张三  →  Agent: 你好张三！[已记住]
          用户: 我叫什么？ →  Agent: 你叫张三     ← 记忆生效！
```

| 问题 | 没有记忆 | 有记忆 |
|------|----------|--------|
| 个性化 | 每次重复问同样问题 | 记住用户偏好 |
| 连续性 | 上下文断裂 | 跨会话连贯 |
| 学习能力 | 反复犯同样错误 | 从历史中改进 |

---

<a id="s02"></a>

## 02 · 人类记忆 → Agent 记忆映射

```
人类记忆                          Agent 记忆
┌──────────────┐                ┌──────────────────┐
│ 感觉记忆(<1秒)│  ───映射──►   │ 原始输入缓冲      │
├──────────────┤                ├──────────────────┤
│ 短期/工作记忆  │  ───映射──►   │ Context Window   │
│ (7±2项, 30秒) │                │ (4K-128K tokens) │
├──────────────┤                ├──────────────────┤
│ 长期记忆      │  ───映射──►   │ 持久化存储        │
│ ├─情景记忆    │                │ ├─对话历史(向量库) │
│ ├─语义记忆    │                │ ├─知识图谱        │
│ └─程序记忆    │                │ └─策略/SOP库      │
└──────────────┘                └──────────────────┘
```

---

<a id="s03"></a>

## 03 · 记忆分类详解

### 感觉记忆

> 用户当前输入的原始数据，仅用于当前步骤，通过函数参数传递。

### 短期/工作记忆（Context Window）

> LLM 当前"能看到"的全部信息，有固定大小限制。

```
Context Window (128K):
  System Prompt     [████] 2K
  对话历史          [████████████] 10K
  工具调用结果       [██████] 5K
  检索到的文档       [████████] 8K
  已用: 25K / 128K
  问题: 超过窗口时早期信息被丢弃
```

### 长期记忆

- **情景记忆(Episodic)**: 具体交互事件 — "用户1月15日问了K8s部署问题"
- **语义记忆(Semantic)**: 结构化知识事实 — "用户是后端开发者，主要用Python"
- **程序记忆(Procedural)**: 执行步骤和策略 — "部署流程：测试→构建→推送→更新K8s"

---

<a id="s04"></a>

## 04 · 记忆实现方案

### 方案一：截断/摘要记忆

> **思路**: 对话历史超限时，对早期内容摘要压缩。

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, AIMessage

class SummaryMemory:
    def __init__(self, max_messages=20, summary_threshold=15):
        self.messages, self.summary = [], ""
        self.max_messages = max_messages
        self.summary_threshold = summary_threshold
        self.llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

    def add_message(self, role: str, content: str):
        msg = HumanMessage(content=content) if role == "user" else AIMessage(content=content)
        self.messages.append(msg)
        if len(self.messages) > self.summary_threshold:
            self._compress()

    def _compress(self):
        old, recent = self.messages[:-5], self.messages[-5:]
        text = "\n".join(f"{'用户' if isinstance(m, HumanMessage) else '助手'}: {m.content}" for m in old)
        prompt = f"请压缩以下对话为简洁摘要，保留关键信息：\n之前摘要：{self.summary}\n对话：\n{text}"
        self.summary = self.llm.invoke([HumanMessage(content=prompt)]).content
        self.messages = recent

    def get_context(self) -> list:
        from langchain_core.messages import SystemMessage
        ctx = []
        if self.summary:
            ctx.append(SystemMessage(content=f"之前对话摘要：\n{self.summary}"))
        ctx.extend(self.messages)
        return ctx
```

### 方案二：向量存储记忆（RAG-based）

> **思路**: 对话历史存入向量数据库，根据当前问题检索相关历史。

```python
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import FAISS
from langchain_core.documents import Document
from datetime import datetime

class VectorMemory:
    def __init__(self):
        self.embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
        self.vectorstore = None
        self.memories: list[Document] = []

    def add_memory(self, content: str, metadata: dict = None):
        meta = {**(metadata or {}), "timestamp": datetime.now().isoformat()}
        self.memories.append(Document(page_content=content, metadata=meta))
        self.vectorstore = FAISS.from_documents(self.memories, self.embeddings)

    def recall(self, query: str, top_k: int = 5) -> list[str]:
        if not self.vectorstore:
            return []
        return [doc.page_content for doc in self.vectorstore.similarity_search(query, k=top_k)]

    def add_conversation(self, user_msg: str, agent_msg: str):
        self.add_memory(f"用户说：{user_msg}\n助手回答：{agent_msg}", {"type": "conversation"})

    def add_fact(self, fact: str):
        self.add_memory(fact, {"type": "fact"})

# 使用
vmem = VectorMemory()
vmem.add_fact("用户张三是Python开发者，在团队甲工作")
vmem.add_fact("用户偏好使用FastAPI框架")
relevant = vmem.recall("FastAPI的部署方式")  # → ["用户偏好使用FastAPI框架", ...]
```

### 方案三：知识图谱记忆

> **思路**: 用图结构存储实体关系，支持精确关系查询和推理。

```python
from collections import defaultdict
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage
import json

class KnowledgeGraphMemory:
    def __init__(self):
        self.graph: dict[str, dict[str, list[str]]] = defaultdict(lambda: defaultdict(list))
        self.llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

    def extract_and_store(self, text: str):
        prompt = f"""从以下文本提取知识三元组，JSON数组格式返回：
文本：{text}
格式：[{{"subject": "...", "relation": "...", "object": "..."}}]"""
        response = self.llm.invoke([HumanMessage(content=prompt)])
        try:
            for t in json.loads(response.content):
                self.graph[t["subject"]][t["relation"]].append(t["object"])
        except (json.JSONDecodeError, KeyError):
            pass

    def query(self, subject: str, relation: str = None) -> dict:
        if subject not in self.graph: return {}
        return {relation: self.graph[subject].get(relation, [])} if relation else dict(self.graph[subject])

    def get_related_knowledge(self, entity: str) -> str:
        lines = []
        if entity in self.graph:
            for rel, objs in self.graph[entity].items():
                lines.extend(f"{entity} --{rel}--> {o}" for o in objs)
        for subj, rels in self.graph.items():
            for rel, objs in rels.items():
                if entity in objs:
                    lines.append(f"{subj} --{rel}--> {entity}")
        return "\n".join(lines)

# 使用
kg = KnowledgeGraphMemory()
kg.extract_and_store("张三是Python开发者，在团队甲后端团队工作")
print(kg.query("张三"))  # {"职业": ["Python开发者"], "工作单位": ["团队甲"]}
```

### 方案四：Mem0 生产级记忆

> **Mem0**: 专为 AI Agent 设计的生产级记忆层，自动管理记忆增删改查。

```python
from mem0 import Memory

config = {
    "llm": {"provider": "openai", "config": {"model": "gpt-4o-mini"}},
    "embedder": {"provider": "openai", "config": {"model": "text-embedding-3-small"}},
    "vector_store": {"provider": "chroma",
                     "config": {"collection_name": "agent_memory", "path": "./mem0_data"}}
}
mem = Memory.from_config(config)

mem.add("我是张三，在团队甲做后端开发", user_id="zhangsan")
mem.add("我最近在学习K8s和微服务架构", user_id="zhangsan")

results = mem.search("K8s部署问题", user_id="zhangsan")
for r in results:
    print(f"  记忆: {r['memory']}  (相关度: {r['score']:.2f})")

# Mem0 自动处理去重/更新：下面会更新"工作单位"而非追加
mem.add("我已从团队甲转岗，现在在团队乙工作", user_id="zhangsan")
```

### 方案五：Anthropic Memory Tool (2025)

> **来源**: Anthropic 平台工具，随 Claude Sonnet 4.5 发布

Anthropic 的 Memory Tool 是 **Client-Side** 实现的持久化记忆工具:

```python
"""Anthropic Memory Tool: 文件系统级持久化"""

# Memory Tool 工具定义 (Client 实现)
memory_tools = [
    {
        "name": "memory_create",
        "description": "创建一个新的记忆文件来保存重要信息",
        "input_schema": {
            "type": "object",
            "properties": {
                "path": {"type": "string", "description": "记忆文件路径"},
                "content": {"type": "string", "description": "要保存的内容"}
            },
            "required": ["path", "content"]
        }
    },
    {
        "name": "memory_read",
        "description": "读取之前保存的记忆文件",
        "input_schema": {
            "type": "object",
            "properties": {"path": {"type": "string"}},
            "required": ["path"]
        }
    },
    {
        "name": "memory_update",
        "description": "更新已存在的记忆文件",
        "input_schema": {
            "type": "object",
            "properties": {
                "path": {"type": "string", "description": "记忆文件路径"},
                "content": {"type": "string", "description": "更新后的内容"}
            },
            "required": ["path", "content"]
        }
    }
]

# 存储由开发者管理，通常存放在:
# ~/.claude/memory/ (本地) 或 S3/数据库 (生产环境)
```

> **与 Mem0 的区别**:
> - Mem0: 自动提取记忆、向量化存储、智能检索
> - Anthropic Memory Tool: 文件级操作、Agent 主动决定读写、开发者控制存储
> - 两者可以结合: 用 Memory Tool 保存结构化笔记，用 Mem0 保存隐式偏好

### 方案六：Zep 时序知识图谱记忆

> **Zep**: 企业级记忆框架，核心特点是自动提取实体关系并附带**时序信息**，适合需要追踪用户长期变化的场景。

```python
"""Zep: 企业级记忆框架"""
from zep_cloud.client import Zep

zep = Zep(api_key="z_...")

# 添加对话记忆 (Zep 自动提取实体和关系)
await zep.memory.add(
    session_id="session_123",
    messages=[
        {"role": "user", "content": "我叫张三，在团队乙做后端开发"},
        {"role": "assistant", "content": "你好张三！后端开发用什么技术栈？"},
        {"role": "user", "content": "主要用 Java 和 Go，最近在学 Rust"}
    ]
)

# 检索记忆 (自动关联时序信息)
memory = await zep.memory.get(session_id="session_123")
# → 提取的实体: 张三(人物), 团队乙(组织), Java/Go/Rust(技术)
# → 时序关系: 张三 在[现在] 团队乙工作, 张三 正在学习[最近] Rust
```

| 维度 | Mem0 | Zep | Anthropic Memory Tool |
|------|------|-----|----------------------|
| 类型 | 自动记忆提取 | 时序知识图谱 | 文件级主动读写 |
| 实体提取 | ✅ | ✅ (更强, 含时序) | ❌ (需手动) |
| 存储 | 向量 + 图 | 图 (时序) | 文件系统 |
| 部署 | 开源/云 | 云 + 开源 | Client-side |
| 适用 | 通用 Agent | 长期用户关系 | 任务级笔记 |

---

<a id="s05"></a>

## 05 · 前沿研究进展

### A-Mem（NeurIPS 2025）— Zettelkasten 卡片盒

> 每个记忆是"笔记卡片"，含内容、标签、链接。新记忆自动与现有记忆建立关联，支持自组织演化。

```
新信息 → [感知模块] → 激活相关 → [记忆网络]
                                  Note1 ←→ Note2
                                    ↕        ↕
                                  Note3 ←→ Note4
```

### AgeMem（ACL 2026）— 遗忘曲线

> 记忆有时效性和"年龄"属性。长期未访问的记忆衰减，频繁访问的得到强化，防止无限膨胀。

### MIRIX — 6种记忆类型

| 类型 | 作用 | 示例 |
|------|------|------|
| Instant | 当前步骤上下文 | 工具调用参数 |
| Episodic | 事件记录 | "用户昨天问了部署问题" |
| Semantic | 事实知识 | "PostgreSQL默认端口5432" |
| Procedural | 操作流程 | "CI/CD流水线步骤" |
| Emotional | 情感标注 | "用户对上次回答不满意" |
| Prospective | 未来计划 | "明天需要跟进部署结果" |

### CraniMem — 门控多阶段

```
输入 → [感觉门控] → 短期记忆 → [巩固门控] → 长期记忆
                         ↑                       │
                         └──── [检索门控] ────────┘
```

---

<a id="s06"></a>

## 06 · LangGraph 记忆实现

### Checkpointer：会话状态持久化

> **Checkpointer**: 保存 Graph 运行状态，实现单次会话内的记忆和断点恢复。

```python
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage
from typing import Annotated, TypedDict
from langgraph.graph.message import add_messages

class ChatState(TypedDict):
    messages: Annotated[list, add_messages]

llm = ChatOpenAI(model="gpt-4o-mini")

def chat_node(state: ChatState) -> dict:
    return {"messages": [llm.invoke(state["messages"])]}

graph_builder = StateGraph(ChatState)
graph_builder.add_node("chat", chat_node)
graph_builder.add_edge(START, "chat")
graph_builder.add_edge("chat", END)

checkpointer = MemorySaver()
graph = graph_builder.compile(checkpointer=checkpointer)

# 同一 thread_id = 同一会话 = 记忆连续
config1 = {"configurable": {"thread_id": "session-001"}}
graph.invoke({"messages": [HumanMessage(content="我叫张三，是Python开发者")]}, config=config1)
result = graph.invoke({"messages": [HumanMessage(content="我叫什么名字？")]}, config=config1)
print(result["messages"][-1].content)  # "你叫张三"

# 不同 thread_id = 不同会话 = 独立记忆
config2 = {"configurable": {"thread_id": "session-002"}}
result2 = graph.invoke({"messages": [HumanMessage(content="我叫什么？")]}, config=config2)
print(result2["messages"][-1].content)  # "我不知道你叫什么"
```

### Store：跨会话长期记忆

> **Store**: LangGraph 持久化键值存储，跨会话保存和检索信息。

```python
from langgraph.store.memory import InMemoryStore
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
from typing import Annotated, TypedDict
from langgraph.graph.message import add_messages
import json

class ChatState(TypedDict):
    messages: Annotated[list, add_messages]
    user_id: str

llm = ChatOpenAI(model="gpt-4o-mini")
memory_store = InMemoryStore()

def chat_with_memory(state: ChatState, store) -> dict:
    user_id = state["user_id"]
    # 检索长期记忆
    memories = store.search(namespace=("user_memories", user_id))
    memory_text = "\n".join(f"- {item.key}: {item.value['content']}" for item in memories) \
                  if memories else "暂无历史记忆"

    system_msg = SystemMessage(content=f"你是有记忆的AI助手。用户记忆：\n{memory_text}")
    response = llm.invoke([system_msg] + state["messages"])

    # 提取新记忆
    last_msg = next((m.content for m in reversed(state["messages"]) if isinstance(m, HumanMessage)), "")
    if last_msg:
        extract_prompt = f"从用户消息提取关键事实(JSON数组[{{key,value}}])：{last_msg}"
        extraction = llm.invoke([HumanMessage(content=extract_prompt)])
        try:
            for fact in json.loads(extraction.content):
                store.put(namespace=("user_memories", user_id),
                          key=fact["key"], value={"content": fact["value"]})
        except (json.JSONDecodeError, KeyError):
            pass
    return {"messages": [response]}

graph_builder = StateGraph(ChatState)
graph_builder.add_node("chat", chat_with_memory)
graph_builder.add_edge(START, "chat")
graph_builder.add_edge("chat", END)

graph = graph_builder.compile(checkpointer=MemorySaver(), store=memory_store)

# 会话1: 记录昵称
graph.invoke({"messages": [HumanMessage(content="我叫张三，最喜欢FastAPI")],
              "user_id": "user_001"}, config={"configurable": {"thread_id": "t1"}})

# 会话2(新session！): 跨会话记忆仍有效
result = graph.invoke({"messages": [HumanMessage(content="你记得我喜欢什么框架吗？")],
                       "user_id": "user_001"}, config={"configurable": {"thread_id": "t2"}})
print(result["messages"][-1].content)  # "你喜欢FastAPI！" ← 跨会话记忆
```

---

<a id="s07"></a>

## 07 · 完整记忆架构

```
┌──────────────────────────────────────────────────────┐
│              Agent 记忆系统完整架构                    │
├──────────────────────────────────────────────────────┤
│ 用户输入 ─► [感觉记忆] ─► 当前处理                    │
│                              │                       │
│              ┌───────────────▼──────────────┐        │
│              │     短期/工作记忆              │        │
│              │     (Context Window)          │        │
│              │  System + 对话历史 + 检索记忆  │ ◄─检索 │
│              └───────────────┬──────────────┘        │
│                         [巩固/提取]                   │
│              ┌───────┬───────┼───────┐               │
│              ▼       ▼       ▼       ▼               │
│         ┌────────┐┌──────┐┌──────┐                   │
│         │情景记忆││语义  ││程序  │                    │
│         │(向量库)││(图谱)││(SOP) │                    │
│         └────────┘└──────┘└──────┘                   │
│              └───────┴───────┘                       │
│              持久化: PostgreSQL/Redis + 向量索引       │
└──────────────────────────────────────────────────────┘
```

---

<a id="s08"></a>

## 08 · 方案对比

| 维度 | 截断/摘要 | 向量存储 | 知识图谱 | Mem0 | Zep | Anthropic Memory Tool |
|------|-----------|----------|----------|------|-----|----------------------|
| 实现复杂度 | 低 | 中 | 高 | 低 | 低 | 低 |
| 精确查询 | 差 | 中 | 优秀 | 中 | 优秀 | 优秀（文件级） |
| 语义搜索 | 不支持 | 优秀 | 中 | 优秀 | 优秀 | 不支持 |
| 关系推理 | 不支持 | 不支持 | 优秀 | 部分 | 优秀（含时序） | 不支持 |
| 适用场景 | 简单对话 | 通用检索 | 复杂关系 | 生产快速落地 | 长期用户关系 | 任务级笔记 |

---

<a id="s09"></a>

## 09 · 动手练习

### 练习1: 带遗忘曲线的记忆系统

扩展 VectorMemory，为每条记忆添加访问次数和最后访问时间，实现基于艾宾浩斯遗忘曲线的衰减机制。

### 练习2: LangGraph Store 长期记忆

用 `InMemoryStore` 实现跨会话记住用户偏好的客服 Agent，记住姓名、常用产品、历史问题。

### 练习3: 混合记忆架构

结合向量存储+知识图谱实现混合记忆系统，查询时同时检索两种存储并合并结果。

---

[← 上一篇 · A2A 协议与跨框架协作](Day05-A2A协议与跨框架协作.md) · [本单元目录](../../CATALOG.md#unit-24) · [下一篇 · 上下文管理与 Agent 部署 →](Day07-上下文工程与Agent生产部署.md)
