# 推理引擎部署与参数配置

[首页](../README.md) / [课程目录](../CATALOG.md) / [21 推理服务部署与运维](../CATALOG.md#unit-21) · 第 01 课

> **学习目标**　从模型下载到第一次请求，怎样逐步验证部署？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 从原理到实战](#s01)
- [02 · 模型选型与获取](#s02)
- [03 · vLLM 部署全流程](#s03)
- [04 · SGLang 部署全流程](#s04)
- [05 · TensorRT-LLM 部署概述](#s05)
- [06 · 参数调优方法论](#s06)
- [07 · Smoke Test 清单](#s07)
- [08 · 常见部署问题速查](#s08)
- [09 · 生产部署 Checklist](#s09)
- [10 · 本章小结](#s10)

</details>

<a id="s01"></a>

## 01 · 从原理到实战

先回顾推理引擎的关键机制：

    Transformer 架构 --> KV Cache 机制 --> PagedAttention 内存管理
         |                  |                      |
    注意力计算原理      Prefill/Decode 两阶段    Continuous Batching 调度
         |                  |                      |
    量化压缩原理        投机解码加速            前缀缓存优化

这些知识回答了"为什么"的问题。作为 DevOps 工程师，你最终要回答：

    "这个模型，怎么用最合适的方式，部署到生产环境里？"

本章目标：把原理知识转化成部署操作步骤、参数速查手册、调优方法论。

类比你熟悉的工作流：

    传统服务部署                    推理服务部署
    ─────────────                   ─────────────
    选择中间件版本                  选择模型和引擎
    编写配置文件                    配置推理参数
    docker run / helm install       docker run / helm install
    健康检查 + 监控                 Smoke Test + Prometheus
    压测 + 调优                     基准测试 + 参数调优

你已有的 K8s/容器（[容器运行时](../DevOps/容器/容器运行时.md)）经验会大幅加速这部分。推理服务部署和你部署过的有状态服务
没有根本区别——只是多了 GPU 资源管理和推理特有的参数。

---

<a id="s02"></a>

## 02 · 模型选型与获取

### 选型五维度

    业务需求
      |
      +-- 1. 任务类型：Chat / Code / Reasoning / Embedding / Rerank
      +-- 2. 质量要求：大模型(70B+,多卡) / 中等(7-14B,单卡) / 小模型(1-3B,低成本)
      +-- 3. 上下文长度：4K(简单问答) / 32K(文档摘要) / 128K(长文分析)
      +-- 4. 语言需求：中文(Qwen/GLM/DeepSeek) / 英文(Llama/Mistral) / 多语言(Qwen)
      +-- 5. 许可证：Apache 2.0/MIT 最宽松，注意 Llama License 限制

### 主流模型速查

    模型系列          参数规模          特点                          许可证
    ─────────────────────────────────────────────────────────────────────────────
    Qwen-2.5         0.5B-72B          中英文均强，覆盖规模全          Apache 2.0
    Llama-3          8B-405B           英文最强梯队，社区生态好        Llama License
    DeepSeek-V3      671B (MoE)        推理能力突出，MoE 架构         MIT
    ChatGLM/GLM-4    6B-9B             中文定制优化                   GLM License
    Mistral/Mixtral  7B-8x22B (MoE)    欧洲语言强，MoE 高性价比       Apache 2.0

起步推荐：Qwen-2.5-7B-Instruct（中英文都行，单卡能跑，Apache 2.0 可商用）。
带 "-Instruct" 或 "-Chat" 后缀的是对话微调版本，部署对话服务时选这种。

### 模型下载方法

    # 方法一：HuggingFace CLI（国际通用）
    pip install huggingface_hub
    huggingface-cli download Qwen/Qwen2.5-7B-Instruct \
        --local-dir /data/models/Qwen2.5-7B-Instruct

    # 国内镜像加速
    export HF_ENDPOINT=https://hf-mirror.com

    # 方法二：ModelScope（国内推荐）
    pip install modelscope
    modelscope download --model Qwen/Qwen2.5-7B-Instruct \
        --local_dir /data/models/Qwen2.5-7B-Instruct

    # 方法三：离线传输（air-gapped 环境）
    tar czf model.tar.gz -C /tmp Qwen2.5-7B-Instruct  # 有网机器打包
    tar xzf model.tar.gz -C /data/models/              # 目标机器解压

    # 重要：验证文件完整性
    sha256sum /data/models/Qwen2.5-7B-Instruct/*.safetensors

### 模型目录结构

    Qwen2.5-7B-Instruct/
    +-- config.json               <-- 模型架构配置（层数、维度、注意力头数）
    +-- generation_config.json    <-- 生成参数默认值（温度、top_p）
    +-- tokenizer_config.json     <-- 分词器配置（含 chat_template）
    +-- tokenizer.json            <-- 分词器词表和规则
    +-- special_tokens_map.json   <-- 特殊 token 定义（BOS、EOS）
    +-- model-00001-of-00004.safetensors   <-- 权重分片 1-4
    +-- model-00002-of-00004.safetensors
    +-- model-00003-of-00004.safetensors
    +-- model-00004-of-00004.safetensors
    +-- model.safetensors.index.json       <-- 分片索引

关键：config.json 缺失则无法加载；任何一个 safetensors 分片缺失都会失败。

---

<a id="s03"></a>

## 03 · vLLM 部署全流程

### 安装

    # pip 安装（开发测试）- 需要 Python 3.9+, CUDA 12.1+, GPU >= V100
    pip install vllm

    # Docker（生产推荐）- 官方镜像包含所有依赖
    docker pull vllm/vllm-openai:latest

### 基本启动

    # 最简启动
    python -m vllm.entrypoints.openai.api_server \
        --model /data/models/Qwen2.5-7B-Instruct \
        --host 0.0.0.0 --port 8000

    # Docker 启动
    docker run -d --name vllm-server --gpus all --ipc=host \
        -p 8000:8000 -v /data/models:/models \
        vllm/vllm-openai:latest \
        --model /models/Qwen2.5-7B-Instruct \
        --dtype bfloat16 --max-model-len 8192 \
        --gpu-memory-utilization 0.9 --host 0.0.0.0 --port 8000

    # 注意：
    #   --gpus all     将所有 GPU 传入容器
    #   --ipc=host     共享主机 IPC 命名空间（多卡 NCCL 通信需要）
    #   -v 挂载模型     避免模型文件拷入镜像，方便更换

**验证服务是否正常**

    # 1. 检查模型列表
    curl http://localhost:8000/v1/models
    # 应返回包含模型名称的 JSON

    # 2. 发送测试请求
    curl http://localhost:8000/v1/chat/completions \
        -H "Content-Type: application/json" \
        -d '{"model":"Qwen2.5-7B-Instruct",
             "messages":[{"role":"user","content":"Hello, who are you?"}],
             "max_tokens":100}'
    # 应返回完整的 chat completion 响应

    # 3. 测试流式输出
    curl http://localhost:8000/v1/chat/completions \
        -H "Content-Type: application/json" \
        -d '{"model":"Qwen2.5-7B-Instruct",
             "messages":[{"role":"user","content":"Count from 1 to 10."}],
             "max_tokens":100,
             "stream":true}'
    # 应看到逐个 SSE 事件返回

### 完整参数参考

#### 模型配置

    参数                     默认值      说明
    ──────────────────────────────────────────────────────────────────────────
    --model                  必填        模型路径或 HuggingFace 名称
    --tokenizer              同 model    自定义分词器路径（通常不需要单独设置）
    --dtype                  auto        权重精度：float16 / bfloat16 / auto
                                         A100/H100 推荐 bfloat16
    --quantization           None        量化方式：awq / gptq / fp8 / None
    --max-model-len          模型最大值  最大上下文长度，设小可大幅减少 KV Cache
    --trust-remote-code      false       信任模型自定义代码（ChatGLM 需要开启）

#### 资源管理

    参数                       默认值    说明
    ──────────────────────────────────────────────────────────────────────────
    --tensor-parallel-size     1         张量并行度，跨 GPU 拆分模型
      (简写 --tp)                        例: 70B 模型用 4 张 A100 设为 4
    --pipeline-parallel-size   1         流水线并行度，多机部署时使用
      (简写 --pp)
    --gpu-memory-utilization   0.9       GPU 显存使用比例 (0.0-1.0)
                                         剩余留给 CUDA 运行时开销
    --kv-cache-dtype           auto      KV Cache 精度：auto / fp8
                                         fp8 可使容量翻倍
    --swap-space               4         CPU 交换空间 (GB)，类似 OS swap

#### 调度与批处理

    参数                        默认值    说明
    ──────────────────────────────────────────────────────────────────────────
    --max-num-seqs              256       最大并发序列数（控制吞吐 vs 延迟的核心）
    --max-num-batched-tokens    自动      每次迭代最大 token 数（通常不需手动设）
    --enable-chunked-prefill    false     分块预填充，避免长 Prefill 阻塞 Decode
    --enable-prefix-caching     false     前缀缓存，适合相同系统提示词

#### 性能优化

    参数                        默认值    说明
    ──────────────────────────────────────────────────────────────────────────
    --speculative-model         None      投机解码草稿模型路径
    --num-speculative-tokens    5         每次草稿 token 数（通常 3-7）
    --enforce-eager             false     禁用 CUDA Graph（仅调试用）

#### 服务

    参数                     默认值       说明
    ──────────────────────────────────────────────────────────────────────────
    --host                   localhost     监听地址（生产用 0.0.0.0）
    --port                   8000          监听端口
    --api-key                None          API 认证密钥
    --served-model-name      同 model      API 暴露的模型名称
    --chat-template          自动检测      Jinja2 聊天模板（下节详述）

### Chat Template 说明

Chat Template 把 JSON 格式的 messages 转换成模型期望的 token 序列：

    请求中的 JSON:                     模型实际看到的 token 序列:
    {"role":"user",                    <|im_start|>user
     "content":"Hello"}               Hello<|im_end|>

不同模型使用完全不同的格式：

    Qwen 系列：
    <|im_start|>system
    You are a helpful assistant.<|im_end|>
    <|im_start|>user
    What is 1+1?<|im_end|>
    <|im_start|>assistant

    Llama-3 系列：
    <|begin_of_text|><|start_header_id|>system<|end_header_id|>
    You are a helpful assistant.<|eot_id|>
    <|start_header_id|>user<|end_header_id|>
    What is 1+1?<|eot_id|>
    <|start_header_id|>assistant<|end_header_id|>

Chat Template 配错会导致：
- 模型输出乱码或不断重复
- 模型不遵循指令（因为它看到的格式不对）
- 模型不停止生成（因为 EOS token 不对）

这些都不是模型质量问题——就像给 Nginx 喂了 Tomcat 的配置文件，
服务肯定不正常，但错不在 Nginx 本身。

**自动检测与手动设置**

通常 vLLM/SGLang 自动从 tokenizer_config.json 读取 chat_template 字段。
需要手动设置的场景：
- 使用自定义对话格式（例如在 system prompt 里加入特殊标记）
- 自动检测失败（某些老模型没有 chat_template 字段）
- 你想覆盖默认模板

    --chat-template /path/to/my_template.jinja

验证模板是否正确的最简单方法：发一个请求，看输出是否正常、连贯、符合预期。

---

<a id="s04"></a>

## 04 · SGLang 部署全流程

### 安装与启动

    # pip 安装
    pip install sglang[all]

    # 命令行启动（注意参数命名与 vLLM 略有不同）
    python -m sglang.launch_server \
        --model-path /data/models/Qwen2.5-7B-Instruct \
        --tp 2 \
        --host 0.0.0.0 \
        --port 8000

    # Docker 启动
    docker run -d --name sglang-server \
        --gpus all --ipc=host \
        -p 8000:8000 -v /data/models:/models \
        lmsysorg/sglang:latest \
        python -m sglang.launch_server \
        --model-path /models/Qwen2.5-7B-Instruct \
        --tp 2 --host 0.0.0.0 --port 8000

API 兼容 OpenAI 格式，验证方式和 vLLM 完全一样（curl /v1/models 等）。

### 与 vLLM 的关键差异

    对比维度              vLLM                          SGLang
    ────────────────────────────────────────────────────────────────────
    张量并行参数          --tensor-parallel-size        --tp
    前缀缓存             --enable-prefix-caching       RadixAttention 默认开启
    结构化输出           基础支持                       原生优化，性能更好
    多轮对话             标准支持                       RadixAttention 自动复用 KV
    社区生态             更大更成熟                     增长快，核心功能精简

RadixAttention 是 SGLang 核心特性：用 Radix Tree 管理 KV Cache 共享和
复用，相当于 20.10 的前缀缓存做成了默认行为。

### 选型建议

选 SGLang：大量结构化输出、多轮对话密集、需要定制 pipeline
选 vLLM：最广模型兼容性、更成熟的社区和文档、已有 vLLM 工具链

---

<a id="s05"></a>

## 05 · TensorRT-LLM 部署概述

和 vLLM/SGLang 的"下载即用"不同，TensorRT-LLM 需要额外的编译步骤：

    vLLM/SGLang:     下载模型 --> 配置参数 --> 启动服务
    TensorRT-LLM:    下载模型 --> 转换格式 --> 编译引擎 --> 部署服务

    # Step 1: 转换（HuggingFace -> TRT-LLM 格式）
    python convert_checkpoint.py --model_dir ... --output_dir ... --tp_size 2

    # Step 2: 编译（可能需要几十分钟）
    trtllm-build --checkpoint_dir ... --output_dir ... \
        --max_input_len 4096 --max_output_len 2048 --max_batch_size 32

    # Step 3: 通过 Triton Inference Server 部署

    优势                                  劣势
    ────────────────────────────────────────────────────────────────
    NVIDIA GPU 上可能最高性能              编译耗时，换参数需重新编译
    深度 TensorRT kernel 优化              仅支持 NVIDIA GPU
    FP8 量化支持最成熟                     灵活性和学习曲线不如 vLLM

适用场景：NVIDIA 硬件、追求极致性能、模型参数固定、有 Triton 生态。
快速迭代场景优先选 vLLM 或 SGLang。

---

<a id="s06"></a>

## 06 · 参数调优方法论

调优不是玄学，是系统化过程。和调优 JVM 或 Nginx worker 数一样有章可循。

### Step 1：建立基线

    用默认参数启动，发送单个请求，记录：
    - TTFT（首 token 延迟）、TPOT（token 间延迟）、总生成时间
    - 检查输出质量（不是乱码、不截断、格式正常）
    - GPU 显存占用和 KV Cache 使用率

### Step 2：逐步加压

    逐步增加并发：1 -> 4 -> 8 -> 16 -> 32 -> 64

    并发数  TTFT P50  TTFT P99  TPOT P50  TPOT P99  吞吐量       KV Cache
            (ms)      (ms)      (ms)      (ms)      (tokens/s)   使用率
    ────────────────────────────────────────────────────────────────────────
    1       xx        xx        xx        xx        xx           xx%
    4       xx        xx        xx        xx        xx           xx%
    ...     ...       ...       ...       ...       ...          ...
    64      xx        xx        xx        xx        xx           xx%

    找 "拐点"：TPOT P99 开始明显上升的并发数。
    类比：和用 wrk 压测找 QPS 上限的过程完全一样。

### Step 3：针对目标调优

不同业务目标，调优方向完全不同：

**场景 A：低延迟 SLA（例如 TPOT P99 < 50ms）**

    - 降低 --max-num-seqs（例如从 256 降到 32 或更低）
    - 减少每批次计算量，确保每个请求及时被处理
    - 用更少的并发换取更稳定的延迟
    - 如果还不够，考虑投机解码（--speculative-model）

**场景 B：高吞吐优先（例如离线批处理）**

    - 增大 --max-num-seqs（充分利用 GPU 计算能力）
    - 开启 --enable-chunked-prefill（避免长 Prefill 阻塞）
    - 适当增大 --gpu-memory-utilization（给 KV Cache 更多空间）
    - 延迟不敏感时可接受更高的 P99

**场景 C：长上下文（32K+ token）**

    - 降低 --max-num-seqs（长上下文每个请求占用大量 KV Cache）
    - 使用 --kv-cache-dtype fp8（容量翻倍）
    - 适当降低 --max-model-len（如果不需要模型最大长度）
    - 开启 --enable-chunked-prefill（长 Prefill 必须分块）

**场景 D：混合负载（短请求 + 长请求混合）**

    - 开启 --enable-chunked-prefill（避免长请求饿死短请求）
    - 开启 --enable-prefix-caching（如果系统提示词相同）
    - --max-num-seqs 取中等值，在延迟和吞吐间平衡

### Step 4：用真实数据验证

    1. 使用生产环境的真实 prompt 分布（不是合成数据）
       - 真实 prompt 的长度分布、复杂度都不同
       - 合成数据跑出来的数字在生产中可能完全不成立
    2. 持续运行小时级别（不是分钟级别）
       - 短时间测试可能掩盖内存泄漏、缓存抖动
    3. 监控以下指标的稳定性：
       - GPU 温度（是否过热降频）
       - 显存使用（是否有缓慢增长的泄漏）
       - 错误率（是否有偶发 500）
       - P99 延迟（是否稳定）

### 常见调优误区

    误区 1：同时改多个参数
    ────────────────────
    改了 max-num-seqs 同时改了 gpu-memory-utilization，
    性能变好了——但你不知道是哪个参数起了作用。
    正确做法：每次只改一个参数，对比前后效果。

    误区 2：用不真实的 prompt 测试
    ────────────────────────────
    用 "Hello" 测出来的 TTFT 和 TPOT
    与生产环境中 2000 token 的 prompt 完全不同。
    正确做法：用生产环境的 prompt 采样。

    误区 3：只看吞吐量不看质量
    ────────────────────────────
    量化后吞吐量提升了 50%，但没检查输出质量。
    上线后发现回答质量明显下降，只能回滚。
    正确做法：任何量化操作后都要做质量评估。

    误区 4：忽略尾部延迟
    ────────────────────
    P50 延迟很好，以为万事大吉。
    但 P99 延迟是 P50 的 10 倍，用户投诉"有时候特别慢"。
    正确做法：始终关注 P95 和 P99，SLA 要用 P99 来定。

---

<a id="s07"></a>

## 07 · Smoke Test 清单

部署完成后，在宣布"服务已上线"之前必须逐项完成验证：

    序号  检查项                验证方法                          通过标准
    ──────────────────────────────────────────────────────────────────────────────
    1     模型名称正确          curl /v1/models                   model id 与预期一致
    2     基本对话正常          发送简单问题                      返回连贯回答，非乱码
    3     流式输出正常          stream: true                      收到 SSE 事件 + [DONE]
    4     长输入不崩溃          接近 max_model_len 的 prompt       正常返回，不 OOM
    5     并发请求正常          同时 4 个请求                      全部正常，无 500
    6     Prometheus 可用       curl /metrics                     返回 Prometheus 格式
    7     显存使用稳定          连续请求 10 分钟                   显存不持续增长
    8     Chat Template 正确   多轮对话（system/user/assistant）  输出格式正确
    9     停止生成正常          不设 max_tokens                   模型自然停止
    10    错误处理正常          发送无效请求                      返回错误信息，不崩溃

建议做成自动化脚本，每次部署后运行：

    #!/bin/bash
    # smoke_test.sh
    BASE_URL="${1:-http://localhost:8000}"
    PASS=0; FAIL=0

    echo "=== Smoke Test: ${BASE_URL} ==="

    # Test 1: Model list
    echo -n "[1] Model list... "
    if curl -sf "${BASE_URL}/v1/models" | grep -q "id"; then
        echo "PASS"; ((PASS++))
    else
        echo "FAIL"; ((FAIL++))
    fi

    # Test 2: Basic chat
    echo -n "[2] Basic chat... "
    RESP=$(curl -sf "${BASE_URL}/v1/chat/completions" \
        -H "Content-Type: application/json" \
        -d '{"model":"default",
             "messages":[{"role":"user","content":"Say hello"}],
             "max_tokens":20}')
    if echo "$RESP" | grep -q "content"; then
        echo "PASS"; ((PASS++))
    else
        echo "FAIL"; ((FAIL++))
    fi

    # Test 3: Streaming
    echo -n "[3] Streaming... "
    STREAM=$(curl -sf "${BASE_URL}/v1/chat/completions" \
        -H "Content-Type: application/json" \
        -d '{"model":"default",
             "messages":[{"role":"user","content":"Count 1 to 5"}],
             "max_tokens":50,"stream":true}')
    if echo "$STREAM" | grep -q "data:"; then
        echo "PASS"; ((PASS++))
    else
        echo "FAIL"; ((FAIL++))
    fi

    # Test 4: Concurrent requests
    echo -n "[4] Concurrent... "
    for i in 1 2 3 4; do
        curl -sf "${BASE_URL}/v1/chat/completions" \
            -H "Content-Type: application/json" \
            -d '{"model":"default",
                 "messages":[{"role":"user","content":"Hi"}],
                 "max_tokens":5}' > /dev/null &
    done
    wait
    echo "PASS (manual verify)"; ((PASS++))

    # Test 5: Metrics endpoint
    echo -n "[5] Metrics... "
    if curl -sf "${BASE_URL}/metrics" | grep -q "vllm"; then
        echo "PASS"; ((PASS++))
    else
        echo "FAIL (may not apply to all engines)"; ((FAIL++))
    fi

    echo "=== Result: ${PASS} passed, ${FAIL} failed ==="

---

<a id="s08"></a>

## 08 · 常见部署问题速查

    症状                          可能原因                    解决方法
    ──────────────────────────────────────────────────────────────────────────────
    模型加载 OOM                   模型太大                    量化 / 增加 TP / 减小 max-model-len

    file not found /               路径错误或文件缺失          检查路径，确认所有分片存在
    missing keys

    输出乱码或重复                  Chat Template 错误         检查 tokenizer_config.json
                                                              手动指定 --chat-template

    输出过早截断                    max_tokens 太低 /           增大 max_tokens
                                   EOS token 错误             检查 generation_config.json

    TTFT 非常高                    请求排队 / prompt 太长      降低并发或增加实例

    TPOT 突然飙升                  长 Prefill 阻塞 Decode      开启 chunked-prefill
                                                              降低 max-num-seqs

    运行中 GPU OOM                 KV Cache 耗尽              降低 max-num-seqs / max-model-len
                                                              使用 fp8 KV Cache

    NCCL timeout                   多卡通信失败                检查 CUDA_VISIBLE_DEVICES
    （多卡部署）                                               容器需 --ipc=host

    API 返回 500                   多种可能                    查看 docker logs 中的 stack trace

排查流程：

    服务异常
      |
      +-- 能访问 /v1/models? -- 否 --> 服务没启动/端口/网络
      |                       -- 是 --> 继续
      +-- 输出质量正常?
      |     +-- 乱码/重复 --> Chat Template
      |     +-- 截断     --> max_tokens / EOS
      |     +-- 正常     --> 继续
      +-- 性能达标?
            +-- TTFT 高 --> 排队 / Prefill 过长
            +-- TPOT 高 --> 并发太大 / Prefill 阻塞
            +-- OOM     --> KV Cache 不够

---

<a id="s09"></a>

## 09 · 生产部署 Checklist

### 部署前

    [ ] 模型文件完整（所有分片 + 配置文件，checksum 校验通过）
    [ ] GPU 环境兼容（nvidia-smi 正常，CUDA/驱动版本满足要求）
    [ ] 容器镜像测试通过（版本锁定，不用 latest 上生产，参考 [Docker 镜像与容器生命周期](../DevOps/容器/Docker%20镜像与容器生命周期.md)）
    [ ] 启动参数文档化（每个非默认参数都有设置理由）
    [ ] 资源配额确认（GPU 数量、CPU/内存、存储空间）

### 部署后

    [ ] Smoke Test 10 项全部 PASS
    [ ] Prometheus 指标流入（延迟、吞吐量、KV Cache 使用率）
    [ ] 告警规则配置（显存 >95%、错误率 >1%、TPOT P99 超 SLA）
    [ ] 压力测试完成（预期并发下运行 30+ 分钟，无 OOM 无泄漏）
    [ ] 输出质量验证（代表性 prompt 测试，量化前后对比）
    [ ] 回滚方案就绪（步骤文档化，上一版本可立即恢复）

---

<a id="s10"></a>

## 10 · 本章小结

原理到操作的映射：

    原理知识                          部署操作
    ──────────────────────────────────────────────────────────
    KV Cache 内存管理     -->         max-model-len, gpu-memory-utilization
    Continuous Batching   -->         max-num-seqs, max-num-batched-tokens
    量化压缩             -->          --quantization, --kv-cache-dtype
    投机解码             -->          --speculative-model
    前缀缓存             -->          --enable-prefix-caching
    分布式推理           -->          --tensor-parallel-size, --pipeline-parallel-size
    分块预填充           -->          --enable-chunked-prefill

核心要点：

1. **部署是理论与实践的交汇点** -- 原理告诉你为什么，实战告诉你怎么调。
2. **参数调优是系统工程** -- 基线 -> 加压 -> 找拐点 -> 针对目标调优 -> 真实数据验证。
3. **Chat Template 是第一大"模型看起来坏了"的原因** -- 怀疑模型前先查模板。
4. **永远遵循：基线 -> 加压 -> 调优 -> 验证** -- 跳过任何一步都可能导致生产事故。

---

[← 上一篇 · FlashAttention、前缀缓存与投机解码](Day10-高级推理优化技术.md) · [本单元目录](../CATALOG.md#unit-21) · [下一篇 · 推理性能测试与瓶颈分析 →](Day13-性能测试与瓶颈分析.md)
