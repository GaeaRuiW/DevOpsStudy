# GitOps 与 Argo CD 同步

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [10 持续集成与交付](../../CATALOG.md#unit-10) · 第 03 课

> **学习目标**　当集群状态偏离仓库声明时，控制器怎样发现并修正？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · Push vs Pull 部署模型](#s01)
- [02 · ArgoCD 核心架构](#s02)
- [03 · Application CRD 核心字段](#s03)
- [04 · 配置防漂移 Self-Heal —— 为什么这很重要？](#s04)
- [05 · ApplicationSet 批量管理](#s05)
- [06 · Sync Waves & Hooks —— 部署顺序编排](#s06)
- [07 · 密钥管理——Git 里不能存明文密码](#s07)
- [08 · 多集群管理](#s08)
- [09 · 回滚策略](#s09)
- [10 · 知识地图](#s10)

</details>

> **思考题**　Push 和 Pull 部署模式的核心区别是什么？ArgoCD 的 Diff 引擎如何检测配置漂移？selfHeal 和 prune 是怎么工作的？ApplicationSet 怎么管理 100 个微服务？Sync Wave 如何编排部署顺序？Git 里的密钥怎么管理？
>
> **延伸阅读**　CI 阶段如何产出镜像和制品——详见 [DAG流水线与质量门禁](DAG流水线与质量门禁.md)。ArgoCD 底层依赖 Helm 渲染——回顾 [扩展模式与配置管理](../kubernetes/扩展模式与配置管理.md)。部署到集群后的发布策略参考 [发布策略与资源管理](../kubernetes/发布策略与资源管理.md)。RBAC 和安全管控详见 [安全与可观测性](../kubernetes/安全与可观测性.md)。

---

<a id="s01"></a>

## 01 · Push vs Pull 部署模型

### Push 模式——CI 直接推送到集群

传统 CI/CD 流水线中，CI 跑完构建后直接执行 `kubectl apply` 或 `helm upgrade` 把新版本推送到 K8s 集群。

**问题**：CI 系统（Jenkins / GitHub Actions）必须持有集群的 kubeconfig 凭证。凭证存在 CI 环境中——一旦 CI 被攻破，攻击者直接拿到集群控制权。

### Pull 模式——集群内部主动拉取

ArgoCD 运行在 K8s 集群**内部**，持续监听 Git 仓库。当 Git 中的 YAML 发生变更，ArgoCD 自动将变更同步到集群。集群凭证**永远不离开集群**。

```mermaid
sequenceDiagram
    participant DEV as 开发者
    participant GIT as Git 仓库
    participant CI as CI Pipeline
    participant REG as 镜像仓库
    participant ARGO as ArgoCD（集群内）
    participant K8S as K8s APIServer

    Note over DEV,REG: ===== Push 模式 =====
    DEV ->> CI: git push 代码
    CI ->> REG: 构建 & 推送镜像
    CI ->> K8S: kubectl apply（CI 持有凭证 ⚠️）

    Note over DEV,K8S: ===== Pull 模式（GitOps）=====
    DEV ->> GIT: git push 配置变更
    CI ->> REG: 构建 & 推送镜像
    CI ->> GIT: 更新 Git 中的镜像 Tag
    ARGO ->> GIT: 定时轮询（3min）/ Webhook
    ARGO ->> ARGO: Diff：Git 期望状态 vs 集群实际状态
    ARGO ->> K8S: kubectl apply（凭证不离开集群 ✅）
```

| 维度 | Push 模式 | Pull 模式（GitOps） |
|------|----------|-------------------|
| **凭证位置** | CI 环境中（泄露风险高） | 集群内部（凭证不外泄） |
| **审计能力** | 谁跑了 CI？日志分散 | **Git commit = 部署记录**，天然审计 |
| **配置漂移** | 有人 `kubectl edit` 改了线上？无人知道 | ArgoCD 实时检测，自动修复 |
| **回滚** | 需要重新跑 CI 或 `helm rollback` | `git revert` → ArgoCD 自动同步 |
| **单一真相源** | 不确定（CI 变量？Helm values？线上手改？） | **Git 是唯一真相源（Single Source of Truth）** |

> **一句话**：Push 是 CI 主动推，Pull 是 CD 被动拉——**谁持有集群凭证**是关键区别。GitOps 的核心不是工具，而是"Git 是唯一真相源"的理念。

---

<a id="s02"></a>

## 02 · ArgoCD 核心架构

```mermaid
graph TB
    subgraph EXTERNAL ["外部"]
        GIT["Git 仓库<br/>（Chart + Kustomize + 纯 YAML）"]
        USER["用户<br/>（Web UI / CLI / API）"]
    end

    subgraph ARGOCD ["ArgoCD（集群内）"]
        API_SRV["API Server<br/>Web UI + gRPC/REST 入口<br/>鉴权 & RBAC"]
        REPO["Repo Server<br/>Git clone → Helm/Kustomize 渲染<br/>→ 生成 desired state manifests"]
        CTRL["Application Controller<br/>核心！Diff 引擎<br/>对比 desired vs live state<br/>触发 Sync"]
        REDIS["Redis<br/>缓存 Git repo<br/>和渲染结果"]
        APPSET["ApplicationSet Controller<br/>批量生成 Application"]
        DEX["Dex<br/>SSO 集成<br/>（OIDC / LDAP / GitHub）"]
    end

    subgraph K8S ["K8s 集群"]
        APISERVER["APIServer"]
        RESOURCES["Deployment / Service / ConfigMap ..."]
    end

    USER --> API_SRV
    API_SRV --> DEX
    GIT --> REPO
    REPO --> REDIS
    CTRL -->|"获取 desired state"| REPO
    CTRL -->|"获取 live state"| APISERVER
    CTRL -->|"Diff → Sync"| APISERVER
    APISERVER --> RESOURCES
    APPSET -->|"生成 Application CR"| CTRL

    style CTRL fill:#d5f5e3,stroke:#27ae60
    style REPO fill:#d6eaf8,stroke:#2980b9
    style APPSET fill:#fdebd0,stroke:#e67e22
```

| 组件 | 职责 | 关键细节 |
|------|------|---------|
| **API Server** | 用户入口（UI / CLI） | 鉴权走 Dex SSO，RBAC 通过 AppProject 控制 |
| **Repo Server** | 渲染 manifest | `git clone` → 识别类型（Helm/Kustomize/纯 YAML）→ 渲染成原始 K8s 资源 |
| **Application Controller** | **核心引擎** | 持续对比 desired（Git）vs live（集群），产生 Diff，触发 Sync |
| **Redis** | 缓存层 | 缓存 Git repo 内容和渲染结果，避免重复 clone 和渲染 |
| **ApplicationSet Controller** | 批量管理 | 通过 Generator 模板自动生成大量 Application CR |
| **Dex** | SSO 集成 | 支持 OIDC / LDAP / GitHub / SAML，统一身份认证 |

> **一句话**：ArgoCD 的灵魂是 Application Controller 的 **Diff 引擎**——它每 3 分钟比对"Git 说世界应该长什么样"和"集群实际长什么样"，有差异就标记 OutOfSync。

---

<a id="s03"></a>

## 03 · Application CRD 核心字段

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-prod
  namespace: argocd                       # Application CR 必须在 argocd namespace
spec:
  project: production                     # AppProject——RBAC 边界

  source:
    repoURL: https://github.com/myorg/k8s-manifests.git
    path: apps/myapp/overlays/prod        # Git 仓库中的目录路径
    targetRevision: main                  # 分支 / Tag / commit SHA

    # 如果是 Helm Chart：
    # helm:
    #   valueFiles: ["values-prod.yaml"]
    #   parameters:
    #     - name: image.tag
    #       value: "v1.2.3-a1b2c3d"

  destination:
    server: https://kubernetes.default.svc  # 目标集群（多集群场景用远程地址）
    namespace: myapp-prod                   # 目标 Namespace

  syncPolicy:
    automated:                              # 自动同步（不需人工点 Sync）
      selfHeal: true                        # 防漂移：线上被手动改了 → 自动覆盖回 Git 状态
      prune: true                           # 自动清理：Git 中删除的资源 → 集群中也删除
    syncOptions:
      - CreateNamespace=true                # Namespace 不存在时自动创建
      - PrunePropagationPolicy=foreground   # 删除时等待子资源清理完毕
    retry:
      limit: 3                              # Sync 失败重试 3 次
      backoff:
        duration: 5s
        maxDuration: 3m
```

| 字段 | 作用 | 关键点 |
|------|------|----------|
| `source.repoURL + path` | 指向 Git 仓库中的配置目录 | 一个 Application 对应一个目录（微服务级） |
| `destination.server` | 目标集群地址 | 多集群管理：每个集群一个地址 |
| `syncPolicy.automated` | 自动同步开关 | 生产环境慎用——建议先 manual review |
| `selfHeal: true` | **防漂移** | 有人 `kubectl edit` → 3 秒内恢复 |
| `prune: true` | **自动清理** | Git 中删了资源 → 集群中也删 |

---

<a id="s04"></a>

## 04 · 配置防漂移 Self-Heal —— 为什么这很重要？

### 配置漂移是生产事故的头号杀手

```
场景：凌晨 3 点，SRE 紧急 kubectl edit deployment myapp --replicas=10 缓解故障
     → 第二天没人记得改过
     → 下次 CI/CD 部署把 replicas 覆盖回 3
     → 流量洪峰 → 服务崩溃
```

配置漂移 = **集群实际状态与 Git 声明不一致**。手动修改不经 Git 审计，无法追溯、无法复现、无法回滚。

### Self-Heal 工作流

```mermaid
sequenceDiagram
    participant OPS as SRE（手动操作）
    participant K8S as K8s APIServer
    participant ARGO as ArgoCD Controller
    participant GIT as Git 仓库

    OPS ->> K8S: kubectl edit deploy myapp<br/>replicas: 3 → 10
    Note over K8S: 集群状态变更
    ARGO ->> K8S: 定时获取 live state
    ARGO ->> GIT: 获取 desired state（replicas: 3）
    ARGO ->> ARGO: Diff 检测：replicas 10 ≠ 3<br/>→ OutOfSync！
    ARGO ->> K8S: selfHeal=true<br/>自动 apply replicas: 3
    Note over K8S: 集群恢复到 Git 状态 ✅
    Note over OPS: 正确做法：git commit 修改 → ArgoCD 自动同步
```

> **一句话**：Self-Heal 的价值不是"阻止人改线上"，而是确保**一切变更都必须走 Git**——Git commit = 审计记录 = 可回滚 = 可追溯。

### Prune：Git 删除 = 集群删除

当你从 Git 仓库中删除一个 Service YAML 文件：
- `prune: false`（默认）→ 集群中的 Service **不会被删除**，成为"僵尸资源"
- `prune: true` → ArgoCD 检测到 Git 中没有这个资源 → 自动从集群中删除

---

<a id="s05"></a>

## 05 · ApplicationSet 批量管理

某系统有 100 个微服务，手写 100 个 Application CR？不现实。ApplicationSet 通过 **Generator** 自动批量生成。

### 三种核心 Generator

| Generator | 原理 | 适用场景 |
|-----------|------|---------|
| **Git Generator** | 扫描 Git 仓库目录结构，每个子目录 → 一个 Application | 单仓库 100 个微服务 |
| **Cluster Generator** | 遍历 ArgoCD 注册的所有集群，每个集群 → 一个 Application | 同一应用部署到多集群 |
| **Matrix Generator** | Git × Cluster 笛卡尔积 | N 个应用 × M 个集群 = N×M 个 Application |

### Git Generator 示例（管理 100 个微服务）

假设 Git 仓库结构如下：

```
k8s-manifests/
├── apps/
│   ├── user-service/        # 每个目录 = 一个微服务
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── order-service/
│   ├── payment-service/
│   ├── ai-inference/
│   └── ... （共 100 个目录）
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: all-microservices
  namespace: argocd
spec:
  generators:
    - git:
        repoURL: https://github.com/myorg/k8s-manifests.git
        revision: main
        directories:
          - path: apps/*                    # 匹配 apps/ 下所有子目录
          - path: apps/experimental-*       # 排除实验性项目
            exclude: true
  template:
    metadata:
      name: '{{path.basename}}'             # 目录名 = Application 名
    spec:
      project: default
      source:
        repoURL: https://github.com/myorg/k8s-manifests.git
        path: '{{path}}'                    # 自动填充目录路径
        targetRevision: main
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{path.basename}}'      # 目录名 = Namespace
      syncPolicy:
        automated:
          selfHeal: true
          prune: true
        syncOptions:
          - CreateNamespace=true
```

> **效果**：新增微服务只需在 `apps/` 下创建新目录，push 到 Git → ApplicationSet 自动发现 → 自动创建 Application → 自动部署到集群。零人工干预。

---

<a id="s06"></a>

## 06 · Sync Waves & Hooks —— 部署顺序编排

K8s 资源之间有依赖顺序：Namespace 必须先于 Deployment 创建，DB Migration 必须先于应用启动。ArgoCD 通过 **Sync Wave** annotation 控制顺序。

### Sync Wave 编排

```yaml
# wave 0：基础设施（最先部署）
apiVersion: v1
kind: Namespace
metadata:
  name: myapp-prod
  annotations:
    argocd.argoproj.io/sync-wave: "0"
---
# wave 1：配置（依赖 Namespace）
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
  namespace: myapp-prod
  annotations:
    argocd.argoproj.io/sync-wave: "1"
---
# wave 2：数据库迁移 Job（依赖配置）
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  namespace: myapp-prod
  annotations:
    argocd.argoproj.io/sync-wave: "2"
    argocd.argoproj.io/hook: PreSync       # PreSync Hook：在主资源同步前执行
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
        - name: migrate
          image: myapp/migrate:v1.2.3
          command: ["python", "manage.py", "migrate"]
      restartPolicy: Never
---
# wave 3：应用 Deployment（依赖 DB 迁移完成）
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: myapp-prod
  annotations:
    argocd.argoproj.io/sync-wave: "3"
spec:
  replicas: 5
  # ... 完整 Deployment spec
---
# wave 4：Canary 冒烟测试（应用部署后执行）
apiVersion: batch/v1
kind: Job
metadata:
  name: smoke-test
  annotations:
    argocd.argoproj.io/sync-wave: "4"
    argocd.argoproj.io/hook: PostSync      # PostSync Hook：在主资源同步后执行
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
        - name: test
          image: curlimages/curl
          command: ["curl", "-f", "http://myapp:8080/healthz"]
      restartPolicy: Never
```

### Hook 类型

| Hook | 执行时机 | 典型用途 |
|------|---------|---------|
| **PreSync** | Sync 开始前 | DB Migration、备份、Schema 变更 |
| **Sync** | 与主资源同时 | 特殊初始化任务 |
| **PostSync** | Sync 完成后 | 冒烟测试、通知、缓存预热 |
| **SyncFail** | Sync 失败时 | 告警通知、自动回滚触发 |

> **一句话**：Sync Wave = 资源部署的优先级队列；Hook = 在部署生命周期的关键节点插入 Job。两者配合实现复杂的有序部署。

---

<a id="s07"></a>

## 07 · 密钥管理——Git 里不能存明文密码

GitOps 的核心是"一切存 Git"，但数据库密码、API Token 这些敏感信息不能明文 commit。三种主流方案：

| 维度 | Sealed Secrets | External Secrets Operator | Vault CSI Driver |
|------|---------------|--------------------------|-----------------|
| **原理** | 用公钥加密 Secret YAML → commit 到 Git → 集群内 Controller 用私钥解密 | 在集群内创建 ExternalSecret CR → Operator 从 Vault/AWS SM 拉取 → 生成 K8s Secret | Vault Agent 直接将密钥 mount 为 Pod 内文件 |
| **Git 中存什么** | 加密后的 SealedSecret YAML | ExternalSecret CR（不含密钥值） | SecretProviderClass CR |
| **密钥来源** | 本地加密后 commit | HashiCorp Vault / AWS SM / GCP SM | HashiCorp Vault |
| **轮转** | 需重新加密 + commit | Operator 定时同步，自动轮转 | Agent 自动刷新 |
| **复杂度** | 低（只需 kubeseal CLI） | 中（需部署 Operator + 配置 SecretStore） | 高（需部署 Vault + CSI Driver） |
| **适用场景** | 小团队、简单场景 | **大多数生产环境（推荐）** | 已有 Vault 基础设施 |

> **一句话**：小团队用 Sealed Secrets 快速上手；企业级用 External Secrets Operator 对接 Vault/AWS SM，实现密钥集中管理和自动轮转。

---

<a id="s08"></a>

## 08 · 多集群管理

### ArgoCD 注册多集群

```bash
# 注册远程集群到 ArgoCD
argocd cluster add staging-cluster --name staging
argocd cluster add prod-cluster --name production
```

### AppProject 限制部署边界

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: team-ai
  namespace: argocd
spec:
  description: AI 团队的项目边界
  sourceRepos:
    - "https://github.com/myorg/ai-manifests.git"   # 只能用这个仓库
  destinations:
    - server: https://prod-cluster                    # 只能部署到 prod 集群
      namespace: "ai-*"                               # 只能部署到 ai- 开头的 namespace
    - server: https://staging-cluster
      namespace: "*"                                   # staging 可以部署到任意 namespace
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace                                  # 允许创建 Namespace
  namespaceResourceBlacklist:
    - group: ""
      kind: LimitRange                                 # 禁止修改 LimitRange（平台团队管）
```

### ApplicationSet + Cluster Generator = 一份代码多集群部署

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: myapp-multi-cluster
spec:
  generators:
    - clusters:
        selector:
          matchLabels:
            env: production                 # 匹配所有标记为 production 的集群
  template:
    metadata:
      name: 'myapp-{{name}}'               # name = 集群名
    spec:
      source:
        repoURL: https://github.com/myorg/k8s-manifests.git
        path: apps/myapp
        targetRevision: main
      destination:
        server: '{{server}}'               # 自动填充集群地址
        namespace: myapp
```

> **一句话**：AppProject 是 ArgoCD 的 [RBAC](../kubernetes/安全与可观测性.md) 边界——控制"谁能把什么仓库的代码部署到哪个集群的哪个 Namespace"。

---

<a id="s09"></a>

## 09 · 回滚策略

| 回滚方式 | 操作 | 优缺点 |
|---------|------|--------|
| **git revert** | `git revert <commit>` → ArgoCD 自动 Sync | ✅ 最佳实践：回滚也是 Git 记录，可审计 |
| **ArgoCD UI History** | 在 UI 中选择历史版本 → Rollback | ✅ 应急快速 ❌ 不会更新 Git，下次 Sync 会覆盖回去 |
| **Helm Release History** | `helm rollback release-name N` | ❌ GitOps 模式下不推荐（绕过 Git 真相源） |

> **核心原则**：GitOps 场景下，回滚 = `git revert`。ArgoCD UI 的 Rollback 只用于紧急场景，之后必须补上 `git revert` 保持 Git 和集群一致。

```mermaid
graph LR
    subgraph ROLLBACK ["GitOps 回滚流程"]
        GR["git revert<br/>回退到上一版本"] -->|"push"| GIT["Git 仓库<br/>新 commit 记录"]
        GIT -->|"ArgoCD 检测变更"| ARGO["ArgoCD<br/>Diff → Sync"]
        ARGO -->|"apply 旧版本"| K8S["K8s 集群<br/>恢复到上一版本 ✅"]
    end

    style GR fill:#d6eaf8,stroke:#2980b9
    style K8S fill:#d5f5e3,stroke:#27ae60
```

---

<a id="s10"></a>

## 10 · 知识地图

| 本文主题 | 关联知识 | 关联笔记 | 关系 |
|---------|---------|---------|------|
| Push vs Pull 模型 | CI 流水线产出制品 | [DAG流水线与质量门禁](DAG流水线与质量门禁.md) | CI 产出镜像 → CD Pull 模式部署 |
| ArgoCD Helm 渲染 | Helm 模板引擎、values 覆盖 | [扩展模式与配置管理](../kubernetes/扩展模式与配置管理.md) | ArgoCD 内置 Helm 渲染，helm template 生成 manifest |
| Application Controller | K8s List-Watch、控制循环 | [控制循环与调度](../kubernetes/控制循环与调度.md) | ArgoCD Controller 本质是自定义控制循环 |
| Diff 引擎 | APIServer 资源对比 | [Kube-APIServer 与 etcd](../kubernetes/Kube-APIServer%20与%20etcd.md) | Diff 对比 Git manifest 与 etcd 中的 live 资源 |
| selfHeal / prune | 配置漂移检测 | [安全与可观测性](../kubernetes/安全与可观测性.md) | 防漂移是安全运维的核心要求 |
| Sync Wave | 部署顺序依赖 | [发布策略与资源管理](../kubernetes/发布策略与资源管理.md) | 滚动更新、Canary 等策略的前置编排 |
| 密钥管理 | Vault / Sealed Secrets | [安全与可观测性](../kubernetes/安全与可观测性.md) | Secret 安全加固方案 |
| 多集群管理 | 集群注册、RBAC 边界 | [Ingress 与 CNI](../kubernetes/Ingress%20与%20CNI.md) | 多集群网络与流量入口 |
| 回滚策略 | git revert + 自动同步 | [发布策略与资源管理](../kubernetes/发布策略与资源管理.md) | 回滚是发布策略的逆操作 |
| ApplicationSet | 批量管理微服务 | [大模型推理平台](../系统设计/大模型推理平台.md) | AI 推理多模型批量部署 |

---

[← 上一篇 · DevSecOps 与软件供应链安全](DevSecOps供应链安全.md) · [本单元目录](../../CATALOG.md#unit-10) · [下一篇 · Argo Rollouts 与渐进式交付 →](渐进式交付.md)
