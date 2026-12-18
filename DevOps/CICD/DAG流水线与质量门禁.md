# DAG 流水线与质量门禁

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [10 持续集成与交付](../../CATALOG.md#unit-10) · 第 01 课

> **学习目标**　哪些构建步骤可以并行，哪些检查必须阻断发布？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 传统串行 CI 的瓶颈——为什么需要 DAG？](#s01)
- [02 · DAG 编排原理](#s02)
- [03 · Tekton 架构深度](#s03)
- [04 · Argo Workflows 架构深度](#s04)
- [05 · Tekton vs Argo Workflows 选型对比](#s05)
- [06 · 质量门禁三件套](#s06)
- [07 · GitHub Actions 实战](#s07)
- [08 · 构建加速](#s08)
- [09 · 制品管理——Harbor 与镜像晋级流程](#s09)
- [10 · 知识地图](#s10)

</details>

> **思考题**　传统 Jenkins 串行 Pipeline 为什么慢？DAG 编排的核心优势是什么？Tekton 和 Argo Workflows 怎么选？质量门禁（Lint / 单测 / SonarQube）如何集成到流水线？GitHub Actions 的 matrix build 怎么用？镜像 Tag 策略怎么设计？
>
> **延伸阅读**　CI 产出的镜像如何安全发布到集群？——详见 [GitOps与ArgoCD深度](GitOps与ArgoCD深度.md)。构建阶段的 multi-stage 和镜像分层回顾 [Docker 镜像与容器生命周期](../容器/Docker%20镜像与容器生命周期.md)。流水线触发的部署策略参考 [发布策略与资源管理](../kubernetes/发布策略与资源管理.md)。

---

<a id="s01"></a>

## 01 · 传统串行 CI 的瓶颈——为什么需要 DAG？

一个典型的 Jenkins 串行 Pipeline 长这样：

```
build（2min）→ lint（1min）→ unit-test（3min）→ scan（2min）→ push（1min）→ deploy（1min）
总耗时：10 分钟
```

问题在于：**lint 和 unit-test 之间没有依赖关系，却被迫串行等待**。实测表明，一条 10 分钟的串行 Pipeline 中，约 30% 的时间在做无意义的等待。

| 瓶颈 | 具体表现 | 影响 |
|------|---------|------|
| **无效等待** | lint 不依赖 build 产物，却要等 build 完成 | 浪费 1-3 分钟 |
| **资源浪费** | Jenkins 单 Agent 串行执行，其他 Agent 空闲 | 集群利用率低 |
| **反馈慢** | 开发者提交 PR 后等 10 分钟才知道结果 | 开发效率下降 |
| **扩展性差** | 新增步骤只能线性追加，无法表达复杂依赖 | Pipeline 越来越长 |

> **一句话**：串行 Pipeline 的根本问题是**把"顺序无关的任务"强行排队**——DAG 编排就是把这些无依赖的任务"摊开"并行跑。

---

<a id="s02"></a>

## 02 · DAG 编排原理

DAG（Directed Acyclic Graph，有向无环图）：任务是节点，依赖关系是边。**没有入边的节点可以立即并行执行**。

```mermaid
graph LR
    subgraph PARALLEL_1 ["第一波：无依赖，立即并行"]
        LINT["lint<br/>（30s）"]
        UT["unit-test<br/>（2min）"]
    end

    subgraph SEQ ["第二波：依赖第一波完成"]
        BUILD["docker build<br/>（2min）"]
    end

    subgraph PARALLEL_2 ["第三波：依赖 build 完成"]
        SCAN["image scan<br/>（1min）"]
        IT["integration-test<br/>（2min）"]
    end

    subgraph FINAL ["第四波：全部通过 → push → deploy"]
        PUSH["push to Harbor"]
        DEP["deploy to dev"]
    end

    LINT --> BUILD
    UT --> BUILD
    BUILD --> SCAN
    BUILD --> IT
    SCAN --> PUSH
    IT --> PUSH
    PUSH --> DEP

    style PARALLEL_1 fill:#d6eaf8,stroke:#2980b9
    style PARALLEL_2 fill:#d5f5e3,stroke:#27ae60
    style FINAL fill:#fdebd0,stroke:#e67e22
```

| 编排方式 | 总耗时（上例） | 节省 |
|---------|-------------|------|
| 串行 Pipeline | 10 分钟 | — |
| DAG 编排 | ~5.5 分钟 | **45%** |

> **一句话**：DAG 编排的本质是**拓扑排序 + 最大并行度**——关键路径决定总耗时，非关键路径免费并行。

---

<a id="s03"></a>

## 03 · Tekton 架构深度

Tekton 是 Kubernetes 原生的 CI/CD 框架，所有概念都映射为 K8s CRD。

### 四层模型：Step → Task → Pipeline → PipelineRun

| 层级 | K8s 映射 | 说明 | 类比 |
|------|---------|------|------|
| **Step** | Container | 一个容器内执行一条命令 | Shell 脚本中的一行 |
| **Task** | Pod | 一组 Step 按顺序执行，共享工作目录 | 一个 Job |
| **Pipeline** | CRD | 多个 Task 的 DAG 编排 | Makefile |
| **PipelineRun** | CRD 实例 | Pipeline 的一次执行记录 | `make` 的一次运行 |

> **核心设计**：每个 Task 是独立 Pod——天然获得 K8s 的**资源隔离**（CPU/MEM limits）和**可调度性**（Node 亲和、容忍）。Task 失败不影响其他 Task 的 Pod。

### TaskRun 如何利用 K8s Pod Lifecycle

```mermaid
sequenceDiagram
    participant PR as PipelineRun Controller
    participant API as APIServer
    participant SCH as Scheduler
    participant KL as Kubelet

    PR ->> API: 1. 创建 TaskRun CR → 生成 Pod
    API ->> SCH: 2. Pod 进入调度队列
    SCH ->> KL: 3. 绑定到 Node
    KL ->> KL: 4. 按顺序执行 Step 容器<br/>（Init Container 机制）
    KL -->> API: 5. Pod Succeeded / Failed
    API -->> PR: 6. 更新 TaskRun 状态<br/>触发下游 Task
```

### Workspace 共享机制

| Workspace 类型 | 底层实现 | 适用场景 |
|---------------|---------|---------|
| **PVC** | PersistentVolumeClaim | 跨 Task 共享源码和构建产物（推荐） |
| **emptyDir** | Pod 内临时卷 | 同一 Task 内多 Step 共享 |
| **ConfigMap / Secret** | K8s 原生资源 | 注入配置文件、凭证 |

### 完整 Pipeline YAML 示例

```yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: ci-dag-pipeline
spec:
  workspaces:
    - name: shared-workspace
    - name: docker-credentials
  params:
    - name: repo-url
    - name: revision
    - name: image-name
  tasks:
    - name: git-clone
      taskRef: { name: git-clone }           # Tekton Hub 官方 Task
      workspaces:
        - { name: output, workspace: shared-workspace }
      params:
        - { name: url, value: "$(params.repo-url)" }
        - { name: revision, value: "$(params.revision)" }

    # ---- 第一波：lint 和 unit-test 并行 ----
    - name: lint
      taskRef: { name: golangci-lint }
      runAfter: ["git-clone"]
      workspaces:
        - { name: source, workspace: shared-workspace }

    - name: unit-test
      taskRef: { name: golang-test }
      runAfter: ["git-clone"]                # 与 lint 并行！
      workspaces:
        - { name: source, workspace: shared-workspace }
      params:
        - { name: coverage-threshold, value: "80" }

    # ---- 第二波：lint + test 都通过后 build ----
    - name: build-push
      taskRef: { name: kaniko }              # 无 Docker daemon 构建
      runAfter: ["lint", "unit-test"]        # DAG 依赖：两者都完成
      workspaces:
        - { name: source, workspace: shared-workspace }
        - { name: dockerconfig, workspace: docker-credentials }
      params:
        - { name: IMAGE, value: "$(params.image-name):$(params.revision)" }

    # ---- 第三波：scan + integration-test 并行 ----
    - name: image-scan
      taskRef: { name: trivy-scanner }
      runAfter: ["build-push"]
      params:
        - { name: IMAGE, value: "$(params.image-name):$(params.revision)" }

    - name: integration-test
      taskRef: { name: integration-test }
      runAfter: ["build-push"]               # 与 image-scan 并行！
      workspaces:
        - { name: source, workspace: shared-workspace }
```

### Tekton Triggers —— 从 Git Push 到自动触发

```mermaid
graph LR
    GIT["GitHub<br/>git push / PR"] -->|"Webhook POST"| EL["EventListener<br/>（K8s Service）"]
    EL -->|"匹配规则"| TB["TriggerBinding<br/>提取 repo-url / revision"]
    TB --> TT["TriggerTemplate<br/>填充 PipelineRun 模板"]
    TT -->|"自动创建"| PR["PipelineRun<br/>（CI 开始执行）"]

    style EL fill:#d6eaf8,stroke:#2980b9
    style PR fill:#d5f5e3,stroke:#27ae60
```

---

<a id="s04"></a>

## 04 · Argo Workflows 架构深度

Argo Workflows 是通用 K8s 工作流引擎，不仅用于 CI/CD，还广泛用于数据处理、[ML Pipeline](../系统设计/千卡AI训练集群调度.md)。

### 核心概念

| 概念 | 说明 |
|------|------|
| **Workflow CRD** | 一次工作流执行的完整定义（模板 + 参数 + 入口） |
| **DAG Template** | 用 `dependencies` 字段声明任务依赖——天然 DAG |
| **Steps Template** | 用嵌套列表声明步骤——同一层级并行，不同层级串行 |
| **Artifact** | 任务间传递文件（通过 S3/MinIO/GCS） |

### DAG Workflow YAML 示例（核心部分）

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: ci-dag-
spec:
  entrypoint: ci-pipeline
  templates:
    - name: ci-pipeline
      dag:
        tasks:
          - name: lint
            template: run-lint
          - name: unit-test
            template: run-test
          - name: build
            dependencies: [lint, unit-test]       # DAG 依赖
            template: run-build
          - name: scan
            dependencies: [build]
            template: run-scan
            when: "{{workflow.parameters.branch}} != 'hotfix'"  # 条件分支
          - name: push
            dependencies: [scan]
            template: run-push

    - name: run-lint
      container:
        image: golangci/golangci-lint:latest
        command: [golangci-lint, run, ./...]
      retryStrategy: { limit: 2 }                # 失败重试 2 次
      activeDeadlineSeconds: 300                  # 超时 5 分钟

    - name: run-test
      container:
        image: golang:1.22
        command: [go, test, -coverprofile=coverage.out, ./...]
      outputs:
        artifacts:
          - name: coverage-report
            path: /workspace/coverage.out
            s3: { key: "{{workflow.name}}/coverage.out" }  # 上传到 S3/MinIO

    - name: run-build
      container:
        image: gcr.io/kaniko-project/executor:latest
        args: ["--dockerfile=Dockerfile", "--destination={{workflow.parameters.image}}:{{workflow.uid}}"]
```

### 条件分支、重试与超时

| 机制 | 配置 | 适用场景 |
|------|------|---------|
| **when 表达式** | `when: "{{steps.scan.outputs.result}} == passed"` | 条件跳过（如 hotfix 跳过慢测试） |
| **retryStrategy** | `limit: 3, retryPolicy: Always` | 网络抖动导致的 flaky test |
| **activeDeadlineSeconds** | 超时自动失败 | 防止 hang 住的任务占用资源 |
| **continueOn** | `continueOn: {failed: true}` | 非关键步骤失败不阻塞后续 |

---

<a id="s05"></a>

## 05 · Tekton vs Argo Workflows 选型对比

| 维度 | Tekton | Argo Workflows |
|------|--------|---------------|
| **定位** | CI/CD 专用引擎 | 通用工作流引擎（CI/CD + 数据 + ML） |
| **调度模型** | 每个 Task = 独立 Pod | 每个 Step 可以是 Pod 或 Sidecar |
| **Artifact 传递** | Workspace（PVC 共享卷） | S3 / MinIO / GCS（对象存储） |
| **DAG 表达** | `runAfter` 字段 | `dependencies` 字段 |
| **UI** | Tekton Dashboard（功能较弱） | Argo UI（美观、支持实时日志） |
| **社区生态** | Tekton Hub 标准化 Task | Argo 生态更大（CD / Events / Rollouts） |
| **学习曲线** | 较陡（四层模型） | 中等（一个 CRD 搞定） |
| **适用场景** | 纯 CI/CD、严格资源隔离 | CI/CD + ML Pipeline + 数据处理 |

> **一句话选型**：只做 CI/CD → Tekton（K8s 原生、Task 资源隔离好）；需要 ML Pipeline / 数据处理 / 通用 DAG → Argo Workflows（灵活性更高）。

---

<a id="s06"></a>

## 06 · 质量门禁三件套

质量门禁的核心理念：**问题发现得越早，修复成本越低**。Lint 在秒级拦截，单测在分钟级拦截，SonarQube 在 PR 级拦截。

### Lint —— 第一道防线（秒级反馈）

| 语言/场景 | Lint 工具 | 拦截什么 |
|----------|----------|---------|
| Go | `golangci-lint` | 代码风格、未使用变量、潜在 bug |
| JS/TS | `ESLint` + `Prettier` | 代码风格、类型问题 |
| Python | `ruff` / `flake8` | PEP 8 风格、import 顺序 |
| Dockerfile | `hadolint` | 不安全基础镜像、缺少 `--no-cache` |
| YAML/Helm | `yamllint` + `helm lint` | YAML 格式、[Helm](../kubernetes/扩展模式与配置管理.md) 模板语法 |

### 单元测试 —— 第二道防线（分钟级反馈）

```yaml
# Tekton Task：Go 单元测试 + 覆盖率阈值
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: golang-test
spec:
  params:
    - name: coverage-threshold
      default: "80"
  workspaces:
    - name: source
  steps:
    - name: test
      image: golang:1.22
      workingDir: $(workspaces.source.path)
      script: |
        go test -coverprofile=coverage.out ./...
        COVERAGE=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | tr -d '%')
        echo "Coverage: ${COVERAGE}%"
        if (( $(echo "$COVERAGE < $(params.coverage-threshold)" | bc -l) )); then
          echo "覆盖率 ${COVERAGE}% 低于阈值 $(params.coverage-threshold)%"; exit 1
        fi
```

### SonarQube —— 第三道防线（PR 级深度分析）

SonarQube 做的不是格式检查，而是**静态应用安全测试（SAST）**和**代码质量深度分析**：

| 维度 | 检测内容 | 举例 |
|------|---------|------|
| **Bug** | 逻辑错误、空指针、资源未关闭 | `f, _ := os.Open(...)` 忘记 `defer f.Close()` |
| **Code Smell** | 代码异味——可工作但难维护 | 函数超过 200 行、圈复杂度 > 15 |
| **Security Vulnerability** | 安全漏洞 | SQL 注入、硬编码密码、不安全的反序列化 |
| **Technical Debt** | 技术债估算 | "修复这些问题预计需要 3.5 人天" |
| **Quality Gate** | 综合门禁（多指标联合判定） | 新代码覆盖率 ≥ 80% AND 新 Bug = 0 AND 新漏洞 = 0 |

> **一句话**：SonarQube 的 Quality Gate 是 CI 的**最后一道闸门**——不达标就不允许合入主分支。

---

<a id="s07"></a>

## 07 · GitHub Actions 实战

### 完整 `.github/workflows/ci.yml` 示例

```yaml
name: CI Pipeline
on:
  push: { branches: [main, develop] }
  pull_request: { branches: [main] }

env:
  REGISTRY: harbor.example.com
  IMAGE_NAME: myorg/myapp

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.22', cache: true }
      - uses: golangci/golangci-lint-action@v4

  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        go-version: ['1.21', '1.22']          # matrix build：多版本并行
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '${{ matrix.go-version }}', cache: true }
      - run: go test -coverprofile=coverage.out -race ./...
      - run: |
          COV=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | tr -d '%')
          [ $(echo "$COV >= 80" | bc) -eq 1 ] || exit 1
      - uses: actions/upload-artifact@v4
        with: { name: 'coverage-${{ matrix.go-version }}', path: coverage.out }

  build-push:
    needs: [lint, test]                        # DAG 依赖！
    runs-on: ubuntu-latest
    permissions: { id-token: write, contents: read }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ secrets.HARBOR_USER }}
          password: ${{ secrets.HARBOR_PASSWORD }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  scan:
    needs: [build-push]
    runs-on: ubuntu-latest
    steps:
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          severity: CRITICAL,HIGH
          exit-code: 1

  sonarqube:
    needs: [test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/download-artifact@v4
        with: { name: coverage-1.22 }
      - uses: SonarSource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
      - uses: SonarSource/sonarqube-quality-gate-action@master
        env: { SONAR_TOKEN: '${{ secrets.SONAR_TOKEN }}' }
```

### GitHub Actions 关键特性

| 特性 | 作用 | 为什么重要 |
|------|------|----------|
| **matrix build** | 多维度并行测试（Go 版本、OS） | 一次 PR 覆盖所有兼容性 |
| **cache action** | 缓存 node_modules / Go modules | 跳过重复下载，节省 2-5 分钟 |
| **`needs` 关键字** | 声明 job 间依赖，构成 DAG | lint+test 并行 → build → scan |
| **OIDC 联合身份** | 无需长期密钥，临时 Token 访问云资源 | 安全最佳实践（参考 [安全与可观测性](../kubernetes/安全与可观测性.md)） |
| **Artifacts** | job 间传递文件（覆盖率报告等） | 跨 job 共享产物 |

---

<a id="s08"></a>

## 08 · 构建加速

| 加速手段 | 原理 | 效果 |
|---------|------|------|
| **BuildKit 并行构建** | Dockerfile 无依赖指令并行执行 | 构建减少 30-50% |
| **`--mount=type=cache`** | 缓存 `/go/pkg/mod` 等下载目录 | 跳过重复下载 |
| **multi-stage build** | 构建阶段用完即丢，最终仅含运行时 | 体积减少 50-90%（回顾 [Docker 镜像与容器生命周期](../容器/Docker%20镜像与容器生命周期.md)） |
| **Kaniko** | 无需 Docker daemon，Pod 内构建 | K8s 环境安全构建 |
| **GHA Cache** | `cache-from: type=gha` | 增量构建秒级完成 |

```dockerfile
# 高效 Dockerfile 示例（multi-stage + cache mount）
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -o /app/server

FROM gcr.io/distroless/static-debian12
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```

---

<a id="s09"></a>

## 09 · 制品管理——Harbor 与镜像晋级流程

### Harbor 核心组件

| 组件 | 作用 |
|------|------|
| **Core** | API 入口、项目管理、用户认证 |
| **Registry** | Docker Distribution（实际存储镜像层） |
| **Trivy Adapter** | 镜像漏洞扫描（集成到 push 后自动触发） |
| **Notary** | 镜像签名（Content Trust，参考 [安全与可观测性](../kubernetes/安全与可观测性.md)） |
| **Replication** | 跨仓库镜像复制（dev Harbor → prod Harbor） |

### 镜像 Tag 策略

| 策略 | 格式 | 适用场景 | 优缺点 |
|------|------|---------|--------|
| **git-sha** | `myapp:a1b2c3d` | CI 自动打标 | ✅ 唯一可追溯 ❌ 不可读 |
| **semver** | `myapp:v1.2.3` | 正式发布 | ✅ 语义清晰 ❌ 需手动维护 |
| **branch-latest** | `myapp:main-latest` | 开发环境 | ✅ 方便 ❌ 不可回滚 |
| **推荐组合** | `myapp:v1.2.3-a1b2c3d` | 生产环境 | ✅ 语义 + 可追溯 |

> **反模式警告**：生产环境**绝不使用 `latest` 标签**——无法回滚、无法审计、多人推送互相覆盖。

### 制品晋级流程（Promote，不是 Rebuild）

```mermaid
graph LR
    CI["CI 构建<br/>myapp:git-sha"] -->|"推送"| DEV["Dev Harbor<br/>自动部署到 dev"]
    DEV -->|"测试通过<br/>同一镜像 promote"| STG["Staging Harbor<br/>部署到 staging"]
    STG -->|"人工审批<br/>同一镜像 promote"| PROD["Prod Harbor<br/>部署到 prod"]

    style DEV fill:#d6eaf8,stroke:#2980b9
    style STG fill:#fdebd0,stroke:#e67e22
    style PROD fill:#d5f5e3,stroke:#27ae60
```

> **一句话**：晋级是**同一镜像在不同环境间流转**（`crane copy` / Harbor Replication），而不是重新构建。重新 build = 不同时间拉到的依赖可能不同 = 无法保证"测试通过的就是上线的"。

---

<a id="s10"></a>

## 10 · 知识地图

| 本文主题 | 关联知识 | 关联笔记 | 关系 |
|---------|---------|---------|------|
| DAG 编排 | 容器隔离、Pod 生命周期 | [Docker 镜像与容器生命周期](../容器/Docker%20镜像与容器生命周期.md) | Task Pod 依赖容器运行时 |
| Tekton Triggers | Webhook、Ingress 暴露 | [Ingress 与 CNI](../kubernetes/Ingress%20与%20CNI.md) | EventListener 需要 Ingress 入口 |
| 质量门禁 | SAST、镜像扫描 | [安全与可观测性](../kubernetes/安全与可观测性.md) | 安全左移到 CI 阶段 |
| 制品晋级 | GitOps、ArgoCD Sync | [扩展模式与配置管理](../kubernetes/扩展模式与配置管理.md) | ArgoCD 监听 Git 中镜像版本变更 |
| 构建加速 | multi-stage、BuildKit | [Docker 镜像与容器生命周期](../容器/Docker%20镜像与容器生命周期.md) | 镜像分层与缓存原理 |
| 发布部署 | Canary、Rolling Update | [发布策略与资源管理](../kubernetes/发布策略与资源管理.md) | CI 产出制品 → CD 策略发布 |
| Pipeline 监控 | Prometheus Metrics | [安全与可观测性](../kubernetes/安全与可观测性.md) | Pipeline 耗时、成功率指标采集 |
| 限流保护 | CI 并发控制 | [限流算法](../../开发/分布式系统/限流算法.md) | 防止 CI 并发过高打爆集群 |
| ML 工作流 | 训练 Pipeline 编排 | [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md) | Argo Workflows 编排分布式训练 |

---

[← 上一篇 · Kubernetes 生产排障手册](../kubernetes/Kubernetes生产排障Runbook.md) · [本单元目录](../../CATALOG.md#unit-10) · [下一篇 · DevSecOps 与软件供应链安全 →](DevSecOps供应链安全.md)
