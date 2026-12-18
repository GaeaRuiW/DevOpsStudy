# Agent 与函数调用

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [24 Agent 工具与协作](../../CATALOG.md#unit-24) · 第 01 课

> **学习目标**　模型给出调用参数后，谁负责校验、执行并回传结果？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 什么是 Agent?](#s01)
- [02 · Function Calling 详解](#s02)
- [03 · Structured Output 与 Pydantic](#s03)
- [04 · 工具定义最佳实践](#s04)
- [05 · 完整多工具 Agent 实战](#s05)
- [06 · 并行工具调用 (Parallel Tool Calls)](#s06)
- [07 · Chain vs Agent 演进对比](#s07)
- [08 · 错误处理与安全](#s08)

</details>

<a id="s01"></a>

## 01 · 什么是 Agent?

> **一句话定义**: Agent = LLM + 工具 + 循环

传统的 LLM 调用是 **单轮请求-响应** 模式 —— 用户提问, 模型回答, 结束。
Agent 则是让 LLM **自主决策** 是否需要调用外部工具, 并根据工具返回的结果
继续推理, 直到任务完成。

```
传统 LLM 调用:
  用户 ──> LLM ──> 回答 (一次结束)

Agent 调用:
  用户 ──> LLM ──> 需要工具? ──Yes──> 调用工具 ──> 拿到结果 ──> LLM 继续推理 ──> ...
                       │
                       No
                       │
                       v
                     直接回答
```

### Agent 的三大组件

```
┌─────────────────────────────────────────────────────┐
│                     Agent                           │
│                                                     │
│   ┌─────────────┐  ┌──────────────┐  ┌───────────┐ │
│   │  Perception  │  │  Reasoning   │  │  Action   │ │
│   │  (感知层)    │  │  (推理层)    │  │  (行动层) │ │
│   │             │  │              │  │           │ │
│   │ - 用户输入  │  │ - LLM 决策   │  │ - 调工具  │ │
│   │ - 工具结果  │  │ - 规划拆解   │  │ - API调用 │ │
│   │ - 环境反馈  │  │ - 反思纠错   │  │ - 代码执行│ │
│   └─────────────┘  └──────────────┘  └───────────┘ │
│                                                     │
└─────────────────────────────────────────────────────┘
```

| 组件 | 职责 | 典型实现 |
|------|------|----------|
| **Perception** (感知) | 接收并解析外部信息 | 用户消息, 工具返回值, 文件内容 |
| **Reasoning** (推理) | 分析信息, 决定下一步 | LLM 推理, CoT, ReAct |
| **Action** (行动) | 执行具体操作 | Function Calling, Code Interpreter |

### Agent Loop 伪代码

```python
def agent_loop(user_query: str, tools: list, max_turns: int = 10):
    """Agent 主循环 — 最核心的执行框架"""
    messages = [
        {"role": "system", "content": "你是一个有用的助手，可以调用工具。"},
        {"role": "user", "content": user_query},
    ]

    for turn in range(max_turns):
        # ---- Step 1: 调用 LLM ----
        response = openai.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            tools=tools,            # 告诉 LLM 有哪些工具可用
        )
        msg = response.choices[0].message

        # ---- Step 2: 判断是否需要调用工具 ----
        if msg.tool_calls is None:
            # LLM 认为不需要工具, 直接返回最终回答
            return msg.content

        # ---- Step 3: 执行工具调用 ----
        messages.append(msg)  # 把 assistant 消息(含 tool_calls)加入上下文

        for tool_call in msg.tool_calls:
            func_name = tool_call.function.name
            func_args = json.loads(tool_call.function.arguments)

            # 分发到对应的工具函数
            result = dispatch_tool(func_name, func_args)

            # 把工具结果追加到消息列表
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": json.dumps(result, ensure_ascii=False),
            })

        # 回到循环顶部, LLM 会看到工具结果并继续推理

    return "达到最大轮次, 任务未完成。"
```

> **核心理解**: Agent 的本质就是一个 **while 循环**, LLM 在循环中不断地
> "思考 -> 行动 -> 观察", 直到它认为可以给出最终答案。

---

<a id="s02"></a>

## 02 · Function Calling 详解

### 什么是 Function Calling?

Function Calling 是 OpenAI 在 2023 年 6 月推出的能力, 让 LLM 能够:
1. **识别** 用户意图需要调用哪个函数
2. **生成** 符合 JSON Schema 的结构化参数
3. 由开发者 **执行** 函数并将结果返回给 LLM

> **注意**: LLM 本身 **不执行** 函数, 它只是生成调用指令。
> 真正的执行由你的代码完成。

### Function Calling 七步流程

```
┌──────────────────────────────────────────────────────────────┐
│              Function Calling 完整流程 (7 步)                │
│                                                              │
│  Step 1: 开发者定义工具 (tools)                              │
│     │                                                        │
│     v                                                        │
│  Step 2: 用户发送消息 + tools 一起发给 LLM                   │
│     │                                                        │
│     v                                                        │
│  Step 3: LLM 分析意图, 决定是否调用工具                      │
│     │                                                        │
│     ├─── 不需要工具 ──> 直接返回 content (流程结束)          │
│     │                                                        │
│     v                                                        │
│  Step 4: LLM 返回 tool_calls (函数名 + 参数 JSON)           │
│     │                                                        │
│     v                                                        │
│  Step 5: 开发者代码执行对应函数, 得到结果                    │
│     │                                                        │
│     v                                                        │
│  Step 6: 把工具执行结果以 role="tool" 追加到 messages        │
│     │                                                        │
│     v                                                        │
│  Step 7: 再次调用 LLM, 模型整合结果生成最终回答              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 代码示例: get_weather

```python
import openai
import json

# ---- Step 1: 定义工具 ----
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的当前天气信息",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名称, 如 '北京', 'Shanghai'"
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "温度单位, 默认摄氏度"
                    }
                },
                "required": ["city"]
            }
        }
    }
]

# ---- 工具实现 ----
def get_weather(city: str, unit: str = "celsius") -> dict:
    """模拟天气 API (实际项目中调用真实 API)"""
    mock_data = {
        "北京": {"temp": 22, "condition": "晴", "humidity": 45},
        "上海": {"temp": 26, "condition": "多云", "humidity": 72},
        "广州": {"temp": 31, "condition": "雷阵雨", "humidity": 85},
    }
    weather = mock_data.get(city, {"temp": 20, "condition": "未知", "humidity": 50})
    if unit == "fahrenheit":
        weather["temp"] = weather["temp"] * 9 / 5 + 32
    weather["city"] = city
    weather["unit"] = unit
    return weather

# ---- Step 2 & 3: 发送请求 ----
client = openai.OpenAI()
messages = [
    {"role": "user", "content": "北京今天天气怎么样?"}
]

response = client.chat.completions.create(
    model="gpt-4o",
    messages=messages,
    tools=tools,
)

msg = response.choices[0].message
print(f"finish_reason: {response.choices[0].finish_reason}")
# 输出: finish_reason: tool_calls

# ---- Step 4: 解析 tool_calls ----
if msg.tool_calls:
    tool_call = msg.tool_calls[0]
    print(f"函数名: {tool_call.function.name}")
    print(f"参数: {tool_call.function.arguments}")
    # 输出: 函数名: get_weather
    # 输出: 参数: {"city": "北京"}

    # ---- Step 5: 执行函数 ----
    args = json.loads(tool_call.function.arguments)
    result = get_weather(**args)

    # ---- Step 6: 追加工具结果 ----
    messages.append(msg)  # assistant 消息
    messages.append({
        "role": "tool",
        "tool_call_id": tool_call.id,
        "content": json.dumps(result, ensure_ascii=False),
    })

    # ---- Step 7: 二次调用 ----
    final_response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        tools=tools,
    )
    print(final_response.choices[0].message.content)
    # 输出: 北京今天天气晴朗, 气温 22°C, 湿度 45%。
```

### Anthropic Tool Use API 对比

> **为什么要学**: Claude 是生产级 Agent 的重要模型选择。Anthropic 的 Tool Use API 与 OpenAI 结构差异很大，
> 不了解这些差异是开发者踩坑的高频原因。

| 维度 | OpenAI | Anthropic (Claude) |
|------|--------|-------------------|
| 工具定义 | `tools[].function.parameters` | `tools[].input_schema` |
| 工具调用位置 | response 独立 `tool_calls` 字段 | response `content` 块中 `type: "tool_use"` |
| 结果返回 | `role: "tool"` + `tool_call_id` | `role: "user"` + `tool_result` content block |
| System Prompt | `messages[0].role = "system"` | 顶层 `system` 参数 |
| 缓存优化 | 无 | `cache_control` 提示缓存（省 90% 成本） |
| Thinking | 不支持 | `thinking` 参数支持扩展思维 |

```python
"""OpenAI vs Anthropic Tool Use 代码对比"""

# ---- OpenAI 方式 ----
response = openai_client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "北京天气如何?"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "get_weather",
            "parameters": {"type": "object", "properties": {"city": {"type": "string"}}}
        }
    }]
)
# 工具调用在: response.choices[0].message.tool_calls[0]
# 结果返回: {"role": "tool", "tool_call_id": "xxx", "content": "晴, 28°C"}

# ---- Anthropic 方式 ----
response = anthropic_client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system="你是一个天气助手",  # system 是顶层参数!
    messages=[{"role": "user", "content": "北京天气如何?"}],
    tools=[{
        "name": "get_weather",
        "description": "查询城市天气",
        "input_schema": {  # 注意: 不是 parameters!
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"]
        }
    }]
)
# 工具调用在: response.content 中 type="tool_use" 的块
tool_use_block = next(b for b in response.content if b.type == "tool_use")
# tool_use_block.name = "get_weather", tool_use_block.input = {"city": "北京"}

# 结果返回: role="user" + tool_result content block
result_message = {
    "role": "user",
    "content": [{
        "type": "tool_result",
        "tool_use_id": tool_use_block.id,
        "content": "晴, 28°C"
    }]
}
```

> **实战经验**:
> - OpenAI 的 `tool_calls` 是一个独立字段；Anthropic 的工具调用和文字回复**混在同一个 content 数组里**
> - Anthropic 要求工具结果放在 `role: "user"` 消息中（不是 `role: "tool"`），这是最常见的移植错误

---

<a id="s03"></a>

## 03 · Structured Output 与 Pydantic

> 除了 Function Calling, OpenAI 还支持 **Structured Output** ——
> 强制 LLM 输出符合指定 JSON Schema 的结构化数据。

### 使用 Pydantic 定义输出格式

```python
from pydantic import BaseModel
from typing import Optional

class WeatherResponse(BaseModel):
    city: str
    temperature: float
    condition: str
    humidity: int
    suggestion: Optional[str] = None

# 使用 response_format 参数
response = client.beta.chat.completions.parse(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "请根据用户问题返回结构化天气信息"},
        {"role": "user", "content": "上海天气如何?"},
    ],
    response_format=WeatherResponse,
)

weather = response.choices[0].message.parsed
print(f"城市: {weather.city}")
print(f"温度: {weather.temperature}°C")
print(f"天气: {weather.condition}")
```

### Structured Output vs Function Calling

| 对比维度 | Structured Output | Function Calling |
|----------|-------------------|------------------|
| 目的 | 控制输出格式 | 调用外部工具 |
| 使用场景 | 信息提取, 分类 | 查天气, 查数据库 |
| 参数位置 | `response_format` | `tools` |
| 执行方 | 无需执行 | 开发者执行函数 |
| strict 模式 | 支持 | 支持 (2024新增) |

---

<a id="s04"></a>

## 04 · 工具定义最佳实践

### 好的工具定义

```python
# 好的工具定义: 清晰、具体、有约束
{
    "type": "function",
    "function": {
        "name": "search_products",
        "description": "在商品数据库中搜索商品。支持按名称、类别、价格范围搜索。"
                       "返回匹配的商品列表, 每次最多返回 20 条。",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "搜索关键词, 如 '无线耳机' 或 'iPhone 15'"
                },
                "category": {
                    "type": "string",
                    "enum": ["电子产品", "服装", "食品", "图书", "家居"],
                    "description": "商品类别, 用于过滤结果"
                },
                "min_price": {
                    "type": "number",
                    "description": "最低价格 (元), 必须 >= 0"
                },
                "max_price": {
                    "type": "number",
                    "description": "最高价格 (元), 必须 > min_price"
                },
                "sort_by": {
                    "type": "string",
                    "enum": ["price_asc", "price_desc", "rating", "newest"],
                    "description": "排序方式, 默认按相关性排序"
                }
            },
            "required": ["query"]
        }
    }
}
```

### 工具定义原则

```
┌─────────────────────────────────────────────────────────┐
│            工具定义六大原则                              │
│                                                         │
│  1. 名称要语义化    search_products > sp > func1        │
│  2. description 要详细  包含用途、限制、返回值说明       │
│  3. 参数要有 description                                │
│  4. 用 enum 约束枚举值  减少 LLM 幻觉                  │
│  5. 明确 required 字段  区分必填和选填                  │
│  6. 控制工具数量    建议 < 20 个, 超过则分组            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Anthropic 工具设计进阶 (2025)

> **来源**: Anthropic, *"Writing Effective Tools for AI Agents"* (2025)

#### 命名空间 (Namespacing)

```
❌ 不好的工具集:
  - search        (搜什么? 文件? 网页? 数据库?)
  - get_data      (什么数据?)
  - update        (更新什么?)

✅ 好的工具集 (命名空间清晰):
  - file_search, file_read, file_write
  - db_query, db_insert, db_update
  - web_search, web_fetch
```

> 工具命名应形成清晰的功能域，减少模型的选择歧义。
> 如果人类工程师都无法确定该用哪个工具，AI Agent 更不可能选对。

#### Token 高效的工具响应

```python
# ❌ 工具返回冗余信息（浪费 token）
def search_files_bad(query: str) -> str:
    results = search(query)
    return json.dumps(results, indent=2, ensure_ascii=False)  # 大量 JSON 缩进

# ✅ 工具返回精简信息
def search_files_good(query: str) -> str:
    results = search(query)
    # 只返回关键字段，去掉无用元数据
    return "\n".join(f"[{r['path']}] {r['snippet']}" for r in results[:5])
```

> **Anthropic 指导**: 工具返回值的 token 数直接影响成本和性能。
> 返回"刚好够 Agent 做决策"的信息量，不要返回完整的原始数据。

#### 工具数量管理: Tool Search 模式

```python
"""当工具超过 20 个时，不要全部加载到 system prompt"""

# ❌ 把 50 个工具全部注入 → 模型选择困难，prompt 膨胀
tools = [tool_1, tool_2, ..., tool_50]

# ✅ Tool Search 模式: 先搜索相关工具，再动态加载
@tool
def tool_search(query: str) -> str:
    """搜索可用工具。只在需要执行操作但不确定用哪个工具时调用。"""
    all_tools = load_tool_registry()
    relevant = [t for t in all_tools if query.lower() in t["description"].lower()]
    return "\n".join(f"- {t['name']}: {t['description']}" for t in relevant[:5])

# Agent 先调用 tool_search("文件操作") → 找到 file_read, file_write
# 然后系统动态将这些工具加入可用列表
```

> **Claude Agent SDK 实践**: Claude Agent SDK 内置 `ToolSearch` 工具，
> 在工具集很大时自动按需发现和加载工具，而不是预加载所有工具。

---

<a id="s05"></a>

## 05 · 完整多工具 Agent 实战

```python
"""
完整的多工具天气 Agent
支持: 查天气、查空气质量、获取穿衣建议
"""
import openai
import json
from typing import Callable

# ============================================================
# 工具函数实现
# ============================================================

def get_weather(city: str, unit: str = "celsius") -> dict:
    """获取天气信息"""
    data = {
        "北京": {"temp": 5, "condition": "晴", "humidity": 30, "wind": "北风3级"},
        "上海": {"temp": 12, "condition": "阴", "humidity": 65, "wind": "东风2级"},
        "深圳": {"temp": 22, "condition": "多云", "humidity": 70, "wind": "南风1级"},
    }
    result = data.get(city, {"temp": 15, "condition": "未知", "humidity": 50, "wind": "微风"})
    result["city"] = city
    return result


def get_air_quality(city: str) -> dict:
    """获取空气质量 (AQI)"""
    data = {
        "北京": {"aqi": 156, "level": "中度污染", "pm25": 120},
        "上海": {"aqi": 75, "level": "良", "pm25": 52},
        "深圳": {"aqi": 42, "level": "优", "pm25": 28},
    }
    result = data.get(city, {"aqi": 80, "level": "良", "pm25": 55})
    result["city"] = city
    return result


def get_clothing_advice(temperature: float, condition: str) -> dict:
    """根据温度和天气状况给出穿衣建议"""
    if temperature < 5:
        advice = "建议穿羽绒服、厚毛衣, 注意保暖"
    elif temperature < 15:
        advice = "建议穿外套、薄毛衣"
    elif temperature < 25:
        advice = "建议穿长袖衬衫、薄外套"
    else:
        advice = "建议穿短袖、短裤, 注意防晒"

    if "雨" in condition:
        advice += ", 记得带伞"

    return {"advice": advice, "temperature": temperature, "condition": condition}


# ============================================================
# 工具注册表 (名称 -> 函数 映射)
# ============================================================
TOOL_REGISTRY: dict[str, Callable] = {
    "get_weather": get_weather,
    "get_air_quality": get_air_quality,
    "get_clothing_advice": get_clothing_advice,
}

# ============================================================
# 工具定义 (发送给 OpenAI)
# ============================================================
TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的当前天气, 包含温度、天气状况、湿度、风力",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "城市名称"},
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "温度单位"
                    },
                },
                "required": ["city"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "get_air_quality",
            "description": "获取指定城市的空气质量指数 (AQI) 和 PM2.5 数据",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "城市名称"},
                },
                "required": ["city"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "get_clothing_advice",
            "description": "根据温度和天气状况生成穿衣建议, 需要先调用 get_weather 获取数据",
            "parameters": {
                "type": "object",
                "properties": {
                    "temperature": {"type": "number", "description": "当前温度(摄氏度)"},
                    "condition": {"type": "string", "description": "天气状况, 如 '晴'、'雨'"},
                },
                "required": ["temperature", "condition"],
            },
        },
    },
]


# ============================================================
# Agent 主循环
# ============================================================
def run_agent(user_input: str, max_turns: int = 10, verbose: bool = True):
    """运行 Agent 主循环"""
    client = openai.OpenAI()
    messages = [
        {
            "role": "system",
            "content": (
                "你是一个天气助手, 可以查询天气、空气质量, 并给出穿衣建议。"
                "当用户询问天气相关问题时, 请主动调用工具获取信息, "
                "然后综合所有数据给出完整回答。"
            ),
        },
        {"role": "user", "content": user_input},
    ]

    for turn in range(max_turns):
        if verbose:
            print(f"\n{'='*50}")
            print(f"Turn {turn + 1}")
            print(f"{'='*50}")

        response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            tools=TOOLS,
        )

        msg = response.choices[0].message
        finish_reason = response.choices[0].finish_reason

        if verbose:
            print(f"finish_reason: {finish_reason}")

        # 如果没有工具调用, 返回最终回答
        if msg.tool_calls is None:
            if verbose:
                print(f"最终回答: {msg.content}")
            return msg.content

        # 处理工具调用 (可能有多个并行调用)
        messages.append(msg)

        for tool_call in msg.tool_calls:
            func_name = tool_call.function.name
            func_args = json.loads(tool_call.function.arguments)

            if verbose:
                print(f"  调用工具: {func_name}({func_args})")

            # 查找并执行工具
            if func_name in TOOL_REGISTRY:
                result = TOOL_REGISTRY[func_name](**func_args)
            else:
                result = {"error": f"未知工具: {func_name}"}

            if verbose:
                print(f"  工具结果: {result}")

            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": json.dumps(result, ensure_ascii=False),
            })

    return "达到最大轮次限制"


# ============================================================
# 运行示例
# ============================================================
if __name__ == "__main__":
    # 测试 1: 简单天气查询
    answer = run_agent("北京天气怎么样?")

    # 测试 2: 复杂查询 (需要多个工具)
    answer = run_agent("我明天要去北京出差, 帮我看看天气和空气质量, 给点穿衣建议")

    # 测试 3: 多城市对比 (触发并行 tool_calls)
    answer = run_agent("对比一下北京和深圳的天气")
```

---

<a id="s06"></a>

## 06 · 并行工具调用 (Parallel Tool Calls)

> GPT-4o 等模型支持在一次响应中返回 **多个 tool_calls**,
> 即并行调用多个工具。

```
单次调用 (串行):
  LLM ──> tool_call: get_weather("北京")
  工具结果 ──> LLM
  LLM ──> tool_call: get_weather("上海")     # 第二轮才调用
  工具结果 ──> LLM
  LLM ──> 最终回答                           # 共 3 轮

并行调用:
  LLM ──> tool_calls: [get_weather("北京"), get_weather("上海")]
  两个工具结果 ──> LLM
  LLM ──> 最终回答                           # 共 2 轮, 更高效
```

```python
# 并行调用时, msg.tool_calls 是一个列表, 可能有多个元素
if msg.tool_calls:
    print(f"本轮并行调用了 {len(msg.tool_calls)} 个工具:")
    for tc in msg.tool_calls:
        print(f"  - {tc.function.name}({tc.function.arguments})")

    # 每个 tool_call 都要返回结果, 且 tool_call_id 要对应
    for tc in msg.tool_calls:
        result = execute_tool(tc.function.name, tc.function.arguments)
        messages.append({
            "role": "tool",
            "tool_call_id": tc.id,          # 必须对应!
            "content": json.dumps(result),
        })
```

> **关键**: 每个 `tool_call` 都有唯一的 `id`, 返回结果时必须通过
> `tool_call_id` 一一对应, 否则 API 会报错。

---

<a id="s07"></a>

## 07 · Chain vs Agent 演进对比

```
┌──────────────────────────────────────────────────────────────┐
│                   LLM 应用演进路线                           │
│                                                              │
│  Level 0: 单次调用                                          │
│  ┌──────┐    ┌─────┐    ┌──────┐                            │
│  │ User │───>│ LLM │───>│Answer│                            │
│  └──────┘    └─────┘    └──────┘                            │
│                                                              │
│  Level 1: Chain (链式调用, 固定流程)                         │
│  ┌──────┐   ┌─────┐   ┌─────┐   ┌─────┐   ┌──────┐        │
│  │ User │──>│LLM 1│──>│Tool │──>│LLM 2│──>│Answer│        │
│  └──────┘   └─────┘   └─────┘   └─────┘   └──────┘        │
│  流程固定, 开发者预定义每一步                                │
│                                                              │
│  Level 2: Agent (自主决策, 动态流程)                         │
│  ┌──────┐   ┌─────────────────────────────┐   ┌──────┐     │
│  │ User │──>│  LLM (循环决策)             │──>│Answer│     │
│  └──────┘   │   ├─> Tool A ─> 结果        │   └──────┘     │
│             │   ├─> Tool B ─> 结果        │                 │
│             │   └─> 继续推理或结束        │                 │
│             └─────────────────────────────┘                 │
│  流程动态, LLM 自主决定调用顺序和次数                        │
│                                                              │
│  Level 3: Multi-Agent (多智能体协作)                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                     │
│  │ Agent A │<>│ Agent B │<>│ Agent C │                     │
│  │ (规划)  │  │ (执行)  │  │ (验证)  │                     │
│  └─────────┘  └─────────┘  └─────────┘                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

| 维度 | Chain | Agent |
|------|-------|-------|
| 流程控制 | 开发者预定义 | LLM 自主决策 |
| 灵活性 | 低, 固定流程 | 高, 动态适应 |
| 可预测性 | 高 | 低 (可能有意外行为) |
| 调试难度 | 容易 | 较难 |
| 适用场景 | 简单固定任务 | 复杂开放任务 |
| Token 消耗 | 可预估 | 不确定 (循环次数不定) |
| 典型框架 | LangChain LCEL | LangGraph, AutoGen |

---

<a id="s08"></a>

## 08 · 错误处理与安全

```python
def safe_dispatch_tool(func_name: str, func_args: dict) -> str:
    """安全的工具分发函数"""

    # 1. 白名单检查
    if func_name not in TOOL_REGISTRY:
        return json.dumps({"error": f"不允许调用工具: {func_name}"})

    # 2. 参数校验 (防止注入)
    try:
        # 用 Pydantic 或自定义逻辑校验参数
        validated_args = validate_args(func_name, func_args)
    except ValueError as e:
        return json.dumps({"error": f"参数校验失败: {str(e)}"})

    # 3. 执行并捕获异常
    try:
        result = TOOL_REGISTRY[func_name](**validated_args)
        return json.dumps(result, ensure_ascii=False)
    except Exception as e:
        # 不要把内部错误详情暴露给 LLM
        return json.dumps({"error": "工具执行失败, 请稍后重试"})

    # 4. 结果大小限制
    result_str = json.dumps(result, ensure_ascii=False)
    if len(result_str) > 10000:
        # 截断或摘要
        result_str = result_str[:10000] + "... (结果已截断)"
    return result_str
```

> **安全原则**:
> - 工具函数必须有 **白名单** 机制
> - LLM 生成的参数 **不可信**, 必须校验
> - 工具执行要有 **超时** 和 **重试** 机制
> - 敏感操作 (删除、支付) 需要 **人工确认**

---

[← 上一篇 · Agentic RAG 与评估体系](../RAG开发/Day07-Agentic-RAG与RAG评估体系.md) · [本单元目录](../../CATALOG.md#unit-24) · [下一篇 · MCP 协议与服务端开发 →](Day02-MCP协议详解与Server开发.md)
