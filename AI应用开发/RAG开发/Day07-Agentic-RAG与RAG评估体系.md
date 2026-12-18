# Agentic RAG 与评估体系

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [23 RAG 检索与评估](../../CATALOG.md#unit-23) · 第 07 课

> **学习目标**　如何区分检索遗漏、证据不相关和回答失真？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · Agentic RAG —— Agent 驱动的检索](#s01)
- [02 · 多源路由 (Multi-source Routing)](#s02)
- [03 · 迭代检索 (Iterative Retrieval)](#s03)
- [04 · RAG 评估框架: RAGAS](#s04)
- [05 · 其他评估方法](#s05)
- [06 · 多模态 RAG 概览](#s06)
- [07 · RAG 生产环境 Checklist](#s07)
- [08 · RAG 检索与评估知识地图](#s08)
- [09 · 知识地图总结](#s09)

</details>

<a id="s01"></a>

## 01 · Agentic RAG —— Agent 驱动的检索

### 从固定管道到智能决策

```
=== 传统 RAG (固定管道) ===

  Query → 检索 → 排序 → 生成 → Answer
           ↑
        总是执行，无论是否需要

问题:
  - 简单问题也检索 → 浪费资源
  - 一次检索不够 → 无法迭代
  - 只有一个数据源 → 无法跨源
  - 检索结果差 → 不会自我修正


=== Agentic RAG (智能决策) ===

                    ┌──────────────┐
                    │   Agent      │
                    │  (控制中心)   │
                    │              │
                    │  决策能力:    │
                    │  - 何时检索   │
                    │  - 去哪检索   │
                    │  - 如何检索   │
                    │  - 是否重试   │
                    │  - 何时停止   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ 知识库A   │ │ 知识库B   │ │ Web搜索   │
        │ (技术文档) │ │ (FAQ库)   │ │ (实时信息) │
        └──────────┘ └──────────┘ └──────────┘
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────▼───────┐
                    │ 合并 + 推理   │
                    │ 自我验证     │
                    │ 生成回答     │
                    └──────────────┘
```

### Agentic RAG 的核心能力

| 能力 | 传统RAG | Agentic RAG |
|------|--------|-------------|
| 检索决策 | 总是检索 | Agent 判断是否需要 |
| 数据源 | 固定单一源 | 动态选择多个源 |
| 检索次数 | 固定一次 | 按需迭代多次 |
| 查询优化 | 无或固定 | Agent 动态改写 |
| 结果验证 | 无 | 自我验证 + 重试 |
| 工具调用 | 不支持 | 可调用计算/API等工具 |
| 推理深度 | 浅层 | 多步推理 |

---

<a id="s02"></a>

## 02 · 多源路由 (Multi-source Routing)

```python
"""Agentic RAG: 多源路由 Agent"""

from openai import OpenAI
import json

client = OpenAI()

# ---- 定义可用的知识源 ----
KNOWLEDGE_SOURCES = {
    "tech_docs": {
        "description": "技术文档库，包含API文档、架构设计、技术规范",
        "retriever": None,  # 实际填入检索器实例
    },
    "faq_db": {
        "description": "FAQ知识库，包含常见问题和标准回答",
        "retriever": None,
    },
    "web_search": {
        "description": "Web搜索，获取最新信息和实时数据",
        "retriever": None,
    },
    "code_repo": {
        "description": "代码仓库，包含源代码和代码文档",
        "retriever": None,
    },
}

def route_query(query: str) -> list[str]:
    """Agent 决定使用哪些知识源"""
    source_descriptions = "\n".join([
        f"- {name}: {info['description']}"
        for name, info in KNOWLEDGE_SOURCES.items()
    ])

    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": (
                "你是一个查询路由专家。根据用户问题，选择最合适的知识源。"
                "可以选择1-3个知识源。返回JSON格式: {\"sources\": [\"source1\", ...]}\n\n"
                f"可用知识源:\n{source_descriptions}"
            )},
            {"role": "user", "content": query}
        ],
        temperature=0.0,
        response_format={"type": "json_object"}
    )
    result = json.loads(response.choices[0].message.content)
    return result["sources"]


def agentic_retrieve(query: str) -> dict:
    """多源路由检索"""
    # 步骤1: 路由决策
    selected_sources = route_query(query)
    print(f"选择的知识源: {selected_sources}")

    # 步骤2: 从选定的源检索
    all_results = {}
    for source_name in selected_sources:
        source = KNOWLEDGE_SOURCES.get(source_name)
        if source and source["retriever"]:
            results = source["retriever"].search(query, top_k=5)
            all_results[source_name] = results

    # 步骤3: 合并结果
    return all_results

# 使用示例
# "如何配置Nginx反向代理？" → 路由到 tech_docs
# "最近GPT-5有什么消息？"   → 路由到 web_search
# "login接口报500错误"     → 路由到 tech_docs + code_repo
```

---

<a id="s03"></a>

## 03 · 迭代检索 (Iterative Retrieval)

```python
"""Agentic RAG: 迭代检索 —— 第一次不够就再来"""

class IterativeRetrievalAgent:
    def __init__(self, retriever, max_iterations: int = 3):
        self.retriever = retriever
        self.max_iterations = max_iterations

    def query(self, user_query: str) -> dict:
        """迭代检索直到信息充分"""
        accumulated_docs = []
        current_query = user_query

        for iteration in range(self.max_iterations):
            # 检索 + 累积文档
            new_docs = self.retriever.search(current_query, top_k=5)
            accumulated_docs.extend(new_docs)

            # 生成草稿回答
            context = "\n\n".join([d["text"] for d in accumulated_docs[:10]])
            draft = self._llm_call(f"参考资料:\n{context}", user_query)

            # Agent 判断信息是否充分
            assessment = self._assess_completeness(user_query, draft)
            if assessment["sufficient"]:
                return {"answer": draft, "iterations": iteration + 1}

            # 信息不足 → 用后续查询继续检索
            current_query = assessment["follow_up_query"]

        return {"answer": draft, "iterations": self.max_iterations}

    def _assess_completeness(self, query: str, answer: str) -> dict:
        """评估回答是否完整，返回 {sufficient, missing, follow_up_query}"""
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role": "system", "content":
                '评估回答是否充分。返回JSON: {"sufficient":true/false,"missing":"...","follow_up_query":"..."}'},
                {"role": "user", "content": f"问题: {query}\n\n回答: {answer}"}],
            temperature=0.0, response_format={"type": "json_object"})
        return json.loads(resp.choices[0].message.content)

    def _llm_call(self, system: str, user: str) -> str:
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role":"system","content":system},{"role":"user","content":user}])
        return resp.choices[0].message.content
```

```
迭代检索流程示例:

问题: "对比 React 和 Vue 在 SSR、状态管理和生态系统方面的差异"

迭代1: 搜索 "React Vue SSR对比"
  → 找到 SSR 相关文档
  → 评估: 缺少状态管理和生态系统信息
  → 生成后续查询

迭代2: 搜索 "React Vue 状态管理 Redux Vuex Pinia"
  → 找到状态管理文档
  → 评估: 还缺少生态系统对比
  → 生成后续查询

迭代3: 搜索 "React Vue 生态系统 组件库 工具链"
  → 找到生态系统文档
  → 评估: 信息充分 ✓
  → 输出完整对比回答
```

### LangGraph 实现：Tool-Use Agent

Agentic RAG 的核心能力是 Agent 通过**工具调用（Tool Use）**自主决定检索策略。下面用 LangGraph 实现一个带多工具的 RAG Agent：

```python
"""LangGraph Agentic RAG: Tool-Use Agent"""
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

# ---- 工具定义 ----
@tool
def vector_search(query: str) -> str:
    """从内部知识库检索文档片段"""
    # 实际项目中连接向量数据库
    docs = vectorstore.similarity_search(query, k=5)
    return "\n\n".join([d.page_content for d in docs])

@tool
def sql_query(question: str) -> str:
    """查询结构化业务数据（用户数、营收等）"""
    # 将自然语言转为 SQL
    sql = llm.invoke(f"将以下问题转为SQL: {question}").content
    return db.execute(sql)

@tool
def web_search(query: str) -> str:
    """搜索互联网获取最新信息"""
    from tavily import TavilyClient
    results = TavilyClient().search(query, max_results=3)
    return "\n".join([r["content"] for r in results["results"]])

# ---- 状态与图 ----
class State(TypedDict):
    messages: Annotated[list, add_messages]

tools = [vector_search, sql_query, web_search]
llm = ChatOpenAI(model="gpt-4o").bind_tools(tools)

def agent(state: State):
    return {"messages": [llm.invoke(state["messages"])]}

graph = StateGraph(State)
graph.add_node("agent", agent)
graph.add_node("tools", ToolNode(tools))
graph.add_edge(START, "agent")
graph.add_conditional_edges("agent", tools_condition)
graph.add_edge("tools", "agent")
app = graph.compile()
```

LangGraph Agent 执行流程：

```
User Query
    │
    ▼
┌─────────┐     tool_calls?     ┌───────────┐
│  Agent   │ ──── Yes ────────→ │   Tools   │
│  (LLM)  │ ◄────────────────── │  Execute  │
└────┬────┘                     └───────────┘
     │ No (end_turn)
     ▼
  Final Answer
```

Agent 根据用户问题**自主选择**调用哪些工具，工具执行结果返回给 Agent 继续推理，直到不再需要工具调用为止。

**传统 RAG vs Agentic RAG 对比：**

| 特性 | 传统 RAG | Agentic RAG |
|------|---------|-------------|
| 检索方式 | 固定流程 | Agent 自主决定 |
| 工具使用 | 仅向量检索 | 多工具（检索+SQL+API+搜索） |
| 迭代能力 | 单次检索 | 多轮迭代直到满意 |
| 错误恢复 | 无 | 自动换工具或改写查询 |

---

<a id="s04"></a>

## 04 · RAG 评估框架: RAGAS

### 为什么需要系统化评估

```
没有评估 = 盲目优化

常见问题:
  "我换了一个更好的 Embedding 模型，RAG 效果变好了吗？"
  "我加了 Reranking，值得增加的延迟吗？"
  "我的 Chunk Size 设对了吗？"

没有量化指标，这些问题都无法回答!
```

### RAGAS 四大核心指标

```
                    ┌────────────────────┐
                    │    RAG 评估维度     │
                    └─────────┬──────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │ 检索质量  │   │ 生成质量  │   │ 端到端   │
        │          │   │          │   │          │
        │ Context  │   │ Faithful-│   │ Answer   │
        │ Precision│   │ ness     │   │ Correct- │
        │          │   │          │   │ ness     │
        │ Context  │   │ Answer   │   │          │
        │ Recall   │   │ Relevancy│   │          │
        └──────────┘   └──────────┘   └──────────┘
```

#### (1) Faithfulness (忠实度)

> 生成的回答是否忠实于检索到的上下文？是否有编造内容？

```
计算方法:
  1. 将回答拆分为多个独立声明 (claims)
  2. 对每个声明，判断是否被上下文支持
  3. Faithfulness = 被支持的声明数 / 总声明数

示例:
  上下文: "Python由Guido创建，1991年发布"
  回答: "Python由Guido创建，1991年发布，是最流行的语言"
                                          ↑ 上下文未提及

  声明1: "Python由Guido创建" → 支持 ✓
  声明2: "1991年发布"        → 支持 ✓
  声明3: "最流行的语言"      → 不支持 ✗

  Faithfulness = 2/3 = 0.667
```

#### (2) Answer Relevancy (回答相关性)

> 生成的回答是否与用户问题相关？

```
计算方法:
  1. 从回答反向生成N个可能的问题
  2. 计算这些生成问题与原始问题的语义相似度
  3. Answer Relevancy = 平均相似度

示例:
  原始问题: "Python的主要特点是什么？"
  回答: "Python是解释型语言，具有动态类型和自动内存管理"

  反向生成的问题:
    Q1: "Python有哪些特点？" → 相似度 0.95
    Q2: "什么语言有动态类型？" → 相似度 0.60
    Q3: "Python的语言特性？" → 相似度 0.90

  Answer Relevancy = (0.95 + 0.60 + 0.90) / 3 = 0.817
```

#### (3) Context Precision (上下文精确率)

> 检索到的文档中，有多少是真正相关的？

```
计算方法:
  对检索到的每个文档判断是否与问题相关
  考虑排序: 相关文档排在前面得分更高

  Context Precision = Σ(precision@k × rel_k) / 相关文档总数

示例:
  检索结果 (按顺序):
    Doc1: 相关 ✓   precision@1 = 1/1 = 1.0
    Doc2: 不相关 ✗
    Doc3: 相关 ✓   precision@3 = 2/3 = 0.667
    Doc4: 不相关 ✗
    Doc5: 相关 ✓   precision@5 = 3/5 = 0.6

  Context Precision = (1.0 + 0.667 + 0.6) / 3 = 0.756
```

#### (4) Context Recall (上下文召回率)

> 所有相关的信息是否都被检索到了？

```
计算方法:
  1. 将标准答案拆分为多个要点
  2. 判断每个要点是否能在检索的上下文中找到
  3. Context Recall = 被覆盖的要点数 / 总要点数

示例:
  标准答案要点:
    ① Python是解释型语言     → 上下文中有 ✓
    ② 支持多种编程范式       → 上下文中有 ✓
    ③ 拥有丰富的第三方库     → 上下文中没有 ✗

  Context Recall = 2/3 = 0.667
```

### RAGAS 代码实现

```python
"""使用 RAGAS 库进行 RAG 评估"""

from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall,
)
from datasets import Dataset

# ---- 准备评估数据集 (每条需要: question, answer, contexts, ground_truth) ----
eval_data = {
    "question": ["什么是RAG？", "如何优化RAG的检索质量？"],
    "answer": ["RAG是检索增强生成，通过检索外部知识增强LLM回答。",
               "可以通过Reranking、Query变换、混合检索等方法优化。"],
    "contexts": [["RAG是一种结合检索和生成的技术...", "RAG从知识库检索文档增强LLM..."],
                 ["Reranking通过Cross-encoder精排...", "Query变换包括HyDE等技术..."]],
    "ground_truth": ["RAG是检索增强生成技术，利用外部知识库回答问题。",
                     "优化方法包括重排序、查询重写、HyDE、混合检索等。"],
}

dataset = Dataset.from_dict(eval_data)

# ---- 执行评估 ----
results = evaluate(dataset=dataset,
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall])
print(results)
# {'faithfulness': 0.85, 'answer_relevancy': 0.92, 'context_precision': 0.78, 'context_recall': 0.73}

df = results.to_pandas()
print(df[["question", "faithfulness", "answer_relevancy", "context_precision", "context_recall"]])
```

---

<a id="s05"></a>

## 05 · 其他评估方法

### LLM-as-Judge

```python
"""用 LLM 作为评判者评估 RAG 回答质量"""

def llm_judge(question: str, answer: str, context: str) -> dict:
    """LLM 从准确性/完整性/忠实度/简洁性四维度评分(1-5)"""
    resp = client.chat.completions.create(model="gpt-4o",
        messages=[{"role": "system", "content":
            '你是RAG评估专家。从准确性/完整性/忠实度/简洁性评分(1-5)。'
            '返回JSON: {"accuracy":N,"completeness":N,"faithfulness":N,"conciseness":N,"reasoning":"..."}'},
            {"role": "user", "content":
                f"问题:{question}\n上下文:{context}\n回答:{answer}"}],
        temperature=0.0, response_format={"type": "json_object"})
    return json.loads(resp.choices[0].message.content)
```

### 评估方法对比

| 方法 | 优点 | 缺点 | 适用场景 |
|------|------|------|---------|
| RAGAS | 自动化，可复现 | 需要ground truth | 系统开发迭代 |
| LLM-as-Judge | 灵活，不需标注 | 成本高，有偏差 | 快速原型评估 |
| 人工评估 | 最可靠 | 慢，贵，不可扩展 | 上线前质量把关 |
| A/B测试 | 真实用户反馈 | 需要流量 | 生产环境优化 |

### 评估框架对比: RAGAS vs TruLens vs DeepEval

| 维度 | RAGAS | TruLens | DeepEval |
|------|-------|---------|---------|
| 核心指标 | Faithfulness, Relevancy, Precision, Recall | Groundedness, Relevance, Harmfulness | G-Eval, Faithfulness, Hallucination |
| 底层原理 | LLM + NLI 模型 | 反馈函数链 (Feedback Functions) | 基于 G-Eval 论文 (LLM 评估) |
| 集成 | LangChain, LlamaIndex | LangChain, LlamaIndex, 自定义 | LangChain, 自定义, Pytest 风格 |
| 开源 | ✅ MIT | ✅ MIT | ✅ Apache 2.0 |
| 仪表盘 | 需自建 | ✅ TruLens Dashboard | ✅ Confident AI 平台 |
| CI/CD 集成 | 需自定义 | 可以 | ✅ 原生 Pytest 集成 |
| 独特优势 | 学术标准、指标最全 | 反馈函数灵活、实时监控 | Pytest 风格、CI 友好 |

```python
"""DeepEval: Pytest 风格的 RAG 评测"""
# pip install deepeval

from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import FaithfulnessMetric, AnswerRelevancyMetric

test_case = LLMTestCase(
    input="MCP 协议的三大原语是什么？",
    actual_output="MCP 的三大原语是 Resources、Tools 和 Prompts。",
    retrieval_context=["MCP 协议定义了三种核心原语: Resources 提供数据..."]
)

# 像写单元测试一样写 RAG 评测
faithfulness = FaithfulnessMetric(threshold=0.7)
relevancy = AnswerRelevancyMetric(threshold=0.7)

assert_test(test_case, [faithfulness, relevancy])
# 通过 → PASSED | 失败 → FAILED with score
```

> **选择建议**:
> - 学术研究/对标论文 → **RAGAS**（指标最标准）
> - 生产监控/实时告警 → **TruLens**（Dashboard 最完善）
> - CI/CD 自动化测试 → **DeepEval**（Pytest 原生集成）

---

<a id="s06"></a>

## 06 · 多模态 RAG 概览

```
多模态 RAG 架构:

  PDF/网页 → 文本 + 图片 + 表格
              │       │       │
              ▼       ▼       ▼
           BGE-M3   CLIP   Table解析
              │       │       │
              └───────┼───────┘
                      ▼
             多模态向量数据库 → 多模态LLM (GPT-4o) 生成回答
```

```python
# 多模态嵌入示例: 用 Jina-CLIP 将文本和图片映射到同一向量空间
from transformers import AutoModel
model = AutoModel.from_pretrained("jinaai/jina-clip-v2", trust_remote_code=True)

text_emb = model.encode_text(["RAG系统架构图"])       # 文本向量
image_emb = model.encode_image(["arch_diagram.png"])  # 图片向量
# 同一空间 → 文本查询可以检索图片，图片查询可以检索文本
```

---

<a id="s07"></a>

## 07 · RAG 生产环境 Checklist

| 阶段 | Checklist 项目 |
|------|---------------|
| **索引** | 文档预处理、分块策略、Embedding选型、向量DB容量规划、增量更新 |
| **检索** | 混合检索(BM25+Dense)、Reranking选型、Top-K调优、查询变换 |
| **生成** | Prompt模板设计、幻觉防护(引用来源)、回答格式规范、流式输出 |
| **评估** | 评估集(>=100条)、RAGAS自动评估、人工评估流程、基线A/B对比 |
| **监控** | 延迟(P50/P95/P99)、召回率监控、用户反馈、异常告警、成本监控 |

---

<a id="s08"></a>

## 08 · RAG 检索与评估知识地图

```
RAG 开发全系列知识地图 (23.01 - 23.07)
│
├── 23.01: RAG 基础 Pipeline (索引→检索→生成)
├── 23.02: 文档处理与向量化 (分块/Embedding/向量DB)
├── 23.03: 混合检索 (BM25 + Dense + RRF融合)
├── 23.04: Reranking (Cross-encoder/ColBERT/Query变换)
├── 23.05: 自纠正RAG (Self-RAG/CRAG/Adaptive RAG)
├── 23.06: GraphRAG (知识图谱/多跳推理/全局摘要)
└── 23.07: Agentic RAG + 评估体系 ← 本讲
```

---

<a id="s09"></a>

## 09 · 知识地图总结

```
23.07 知识地图
│
├── Agentic RAG
│   ├── Agent作为控制中心，动态决策
│   ├── 多源路由: 不同问题 → 不同知识源
│   ├── 迭代检索: 不够就再来
│   └── 与传统RAG的核心区别
│
├── RAG 评估体系
│   ├── RAGAS 四大指标
│   │   ├── Faithfulness (忠实度)
│   │   ├── Answer Relevancy (回答相关性)
│   │   ├── Context Precision (上下文精确率)
│   │   └── Context Recall (上下文召回率)
│   ├── LLM-as-Judge
│   └── 人工评估 + A/B测试
│
├── 多模态 RAG
│   ├── 图片+表格+文本处理
│   ├── 多模态嵌入 (CLIP)
│   └── 多模态LLM生成
│
└── 生产实践
    ├── 上线Checklist (索引/检索/生成/评估/监控)
    └── 全系列知识串联 (23.01–23.07)
```

---

> **系列总结**: 从 23.01 的基础 RAG Pipeline 到 23.07 的 Agentic RAG 和系统化评估，我们完整学习了 RAG 开发的核心技术栈。在实际项目中，建议从简单的标准 RAG 开始，通过评估指标发现瓶颈，再逐步引入 Reranking、Query 变换、自纠正、GraphRAG 等高级技术。记住：**没有评估的优化是盲目的，没有业务场景的技术是空洞的**。

---

[← 上一篇 · GraphRAG 与多跳检索](Day06-GraphRAG知识图谱增强.md) · [本单元目录](../../CATALOG.md#unit-23) · [下一篇 · Agent 与函数调用 →](../Agent开发/Day01-Agent基础与Function-Calling.md)
