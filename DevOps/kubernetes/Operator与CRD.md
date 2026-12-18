# CRD 与 Operator 控制循环

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [09 Kubernetes 存储与集群运维](../../CATALOG.md#unit-09) · 第 07 课

> **学习目标**　怎样将自定义资源声明变成可重复执行的运维动作？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么需要 Operator？](#s01)
- [02 · CRD 与 CR 的关系](#s02)
- [03 · Informer 机制 —— Operator 的耳朵](#s03)
- [04 · Reconcile 循环深度剖析](#s04)
- [05 · Finalizer —— 优雅清理的钩子](#s05)
- [06 · 开发框架对比](#s06)
- [07 · 生产案例：AI 模型服务 Operator](#s07)
- [08 · Operator 与 K8s 生态映射](#s08)
- [09 · Operator 成熟度模型](#s09)

</details>

> **思考题**　CRD 和 CR 的关系是什么？Operator 的 Reconcile 循环到底在做什么？Informer 机制是怎么避免轮询 APIServer 的？怎么从零开发一个 Operator？
>
> **前置知识**：本文是 [扩展模式与配置管理](扩展模式与配置管理.md) CRD/Operator 章节的深度延伸，聚焦开发模型与内部机制。

---

<a id="s01"></a>

## 01 · 为什么需要 Operator？

K8s 内置控制器（Deployment、StatefulSet、DaemonSet）擅长管理**无状态应用**——保证副本数、滚动更新、健康检查。但面对**有状态应用**时，它们完全无能为力：

| 有状态场景 | 需要的领域知识 | 内置 Controller 能做的 |
|-----------|--------------|---------------------|
| etcd 集群 | 成员变更需 `member add`，快照备份，灾难恢复 | 只能保证 Pod 数量 |
| MySQL 主从 | 自动选主、配置 binlog 复制、故障切换、备份恢复 | 只能保证 Pod 数量 |
| Redis Cluster | Slot 分配、数据迁移、哨兵选举 | 只能保证 Pod 数量 |
| AI 训练任务 | Worker 分组、NCCL 拓扑、Ring AllReduce、断点续训 | 只能保证 Pod 数量 |
| Kafka 集群 | Partition 再平衡、Broker 上下线、Topic 管理 | 只能保证 Pod 数量 |

**Operator 的本质**就是把这些**人类 SRE 的运维经验编码成程序**，让 K8s 能自动处理 Day 2 运维：

```
Operator = CRD（定义资源语义） + Custom Controller（编码运维逻辑）
```

```mermaid
graph LR
    subgraph Operator Pattern
        CRD["CRD 定义<br/>（声明新资源类型）"]
        CTL["Custom Controller<br/>（编码运维逻辑）"]
        REC["Reconcile 循环<br/>（持续驱动期望状态）"]
    end

    CRD -->|"注册到 APIServer"| CTL
    CTL -->|"Watch CR 变化"| REC
    REC -->|"创建/更新/删除子资源"| K8S["K8s 集群资源"]

    style CRD fill:#d6eaf8,stroke:#2980b9
    style CTL fill:#d5f5e3,stroke:#27ae60
    style REC fill:#fdebd0,stroke:#e67e22
```

> **一句话总结**：Deployment Controller 是 K8s 内置的 Operator，管的是"无状态应用副本数"这个领域；你写的 Operator 管的是你自己业务领域的运维逻辑——本质上是同一种模式。

---

<a id="s02"></a>

## 02 · CRD 与 CR 的关系

| 概念 | 本质 | 面向对象类比 | 数据库类比 |
|------|------|------------|-----------|
| **CRD** (Custom Resource Definition) | 向 APIServer 注册一种新资源类型的**模板** | **类定义** (`class AIModel`) | **表结构** (`CREATE TABLE`) |
| **CR** (Custom Resource) | CRD 的一个**具体实例** | **对象** (`new AIModel(...)`) | **一行数据** (`INSERT INTO`) |

### CRD 示例：定义 AIModel 资源

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: aimodels.ml.example.com
spec:
  group: ml.example.com
  versions:
    - name: v1alpha1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["modelName", "replicas", "framework"]
              properties:
                modelName:
                  type: string
                  description: "模型名称（如 llama-3-8b）"
                replicas:
                  type: integer
                  minimum: 1
                  description: "推理服务副本数"
                gpuType:
                  type: string
                  enum: ["A100", "H100", "L40S"]
                  description: "GPU 型号"
                framework:
                  type: string
                  enum: ["vLLM", "TensorRT-LLM", "Triton"]
                  description: "推理框架"
            status:
              type: object
              properties:
                readyReplicas:
                  type: integer
                phase:
                  type: string
                  enum: ["Pending", "Running", "Failed", "Scaling"]
      subresources:
        status: {}          # 启用 status 子资源，Reconcile 可独立更新 status
      additionalPrinterColumns:
        - name: Model
          type: string
          jsonPath: .spec.modelName
        - name: Ready
          type: integer
          jsonPath: .status.readyReplicas
        - name: Phase
          type: string
          jsonPath: .status.phase
  scope: Namespaced
  names:
    plural: aimodels
    singular: aimodel
    kind: AIModel
    shortNames: ["aim"]
```

### CR 示例：创建一个 AIModel 实例

```yaml
apiVersion: ml.example.com/v1alpha1
kind: AIModel
metadata:
  name: llama3-prod
  namespace: ai-serving
spec:
  modelName: llama-3-8b
  replicas: 3
  gpuType: A100
  framework: vLLM
```

### CRD → CR 全流程

```mermaid
graph LR
    CRD["kubectl apply CRD YAML"]
    REG["APIServer 注册<br/>新 REST 端点<br/>/apis/ml.example.com/v1alpha1/aimodels"]
    CR["kubectl apply CR YAML<br/>(AIModel: llama3-prod)"]
    ETCD["CR 对象存入 etcd"]
    CTL["Controller Watch 到新 CR<br/>触发 Reconcile"]

    CRD --> REG --> CR --> ETCD --> CTL

    style CRD fill:#d6eaf8,stroke:#2980b9
    style ETCD fill:#fadbd8,stroke:#e74c3c
    style CTL fill:#d5f5e3,stroke:#27ae60
```

> **关键点**：CRD 只注册了类型，**光有 CRD 和 CR 什么都不会发生**。必须有一个 Controller（Operator）在 Watch 这些 CR 的变化并执行 Reconcile，声明式 API 才真正生效。

---

<a id="s03"></a>

## 03 · Informer 机制 —— Operator 的耳朵

这是 Operator 开发模型中**最核心的底层机制**，也是常见要点。

### 痛点：为什么不能轮询？

如果 Controller 每秒 `GET /apis/.../aimodels` 查一次状态：

- 1000 个 Controller × 每秒 1 次 = 1000 QPS 打到 [APIServer](Kube-APIServer%20与%20etcd.md)
- APIServer 每次都要查 [etcd](etcd.md)
- 集群规模一大，APIServer 和 etcd 直接被打爆

**Informer 的解决方案**：List-Watch + 本地缓存，Controller 读状态从本地缓存读，**几乎不打 APIServer**。

### Informer 架构全景

```mermaid
graph TB
    API["APIServer"]

    subgraph Informer ["Informer 机制"]
        REF["Reflector<br/>List + Watch"]
        FIFO["DeltaFIFO<br/>变更事件队列"]
        IDX["Indexer<br/>（本地缓存 / Local Store）"]
        EH["Event Handler<br/>OnAdd / OnUpdate / OnDelete"]
        WQ["WorkQueue<br/>（去重 + 限速重试）"]
    end

    RECONCILE["Reconcile 函数"]

    API -->|"List 首次全量同步"| REF
    API -->|"Watch 后续增量推送"| REF
    REF -->|"写入变更事件"| FIFO
    FIFO -->|"更新本地缓存"| IDX
    FIFO -->|"触发回调"| EH
    EH -->|"推入 obj key<br/>namespace/name"| WQ
    WQ -->|"取出 key"| RECONCILE
    RECONCILE -->|"从缓存读状态"| IDX
    RECONCILE -->|"创建/更新/删除资源"| API

    style API fill:#fadbd8,stroke:#e74c3c
    style IDX fill:#d5f5e3,stroke:#27ae60
    style WQ fill:#fdebd0,stroke:#e67e22
    style RECONCILE fill:#d6eaf8,stroke:#2980b9
```

### 组件详解

| 组件 | 职责 | 关键细节 |
|------|------|---------|
| **Reflector** | 负责 List（全量同步）+ Watch（增量监听） | 首次启动做 List 获取所有资源，之后通过 Watch 长连接接收增量事件；Watch 断开后自动重连并从 `resourceVersion` 续传 |
| **DeltaFIFO** | 存储资源变更事件（Added/Modified/Deleted） | 保证事件**有序**处理；Delta 包含事件类型 + 完整对象；同一资源的多次变更会合并 |
| **Indexer (Local Store)** | 本地缓存，基于内存的带索引数据存储 | Controller 读取资源状态**从这里读，不打 APIServer**；支持自定义索引（如按 label 索引） |
| **Event Handler** | OnAdd/OnUpdate/OnDelete 回调函数 | 接收到事件后，**不做业务逻辑**，只把 `namespace/name` key 推入 WorkQueue |
| **WorkQueue** | 去重 + 限速重试队列 | 同一个 key 多次入队会**自动去重**；处理失败后按退避策略重试（1s → 2s → 4s → ... → 最大 16min） |
| **Reconcile** | 核心业务逻辑：期望状态 vs 实际状态 → 执行动作 | 从 WorkQueue 取 key → 从 Indexer 读 CR 对象 → 对比实际状态 → 创建/更新/删除子资源 |

---

<a id="s04"></a>

## 04 · Reconcile 循环深度剖析

### 函数签名（Go / controller-runtime）

```go
func (r *AIModelReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // req.NamespacedName = "ai-serving/llama3-prod"
    // 返回 ctrl.Result{} 控制是否重新入队
}
```

### 核心逻辑（完整 Go 代码示例）

```go
func (r *AIModelReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    log := log.FromContext(ctx)

    // ============ Step 1: 从 Indexer 获取 CR 对象 ============
    var aiModel mlv1alpha1.AIModel
    if err := r.Get(ctx, req.NamespacedName, &aiModel); err != nil {
        if apierrors.IsNotFound(err) {
            // CR 已被删除，无需处理（Finalizer 场景下不会走到这里）
            log.Info("AIModel resource not found, skipping")
            return ctrl.Result{}, nil
        }
        return ctrl.Result{}, err
    }

    // ============ Step 2: Finalizer 处理 ============
    finalizerName := "ml.example.com/aimodel-cleanup"
    if aiModel.ObjectMeta.DeletionTimestamp.IsZero() {
        // CR 未被删除 → 确保 Finalizer 已注册
        if !controllerutil.ContainsFinalizer(&aiModel, finalizerName) {
            controllerutil.AddFinalizer(&aiModel, finalizerName)
            if err := r.Update(ctx, &aiModel); err != nil {
                return ctrl.Result{}, err
            }
        }
    } else {
        // CR 正在被删除 → 执行清理逻辑
        if controllerutil.ContainsFinalizer(&aiModel, finalizerName) {
            if err := r.cleanupExternalResources(&aiModel); err != nil {
                return ctrl.Result{}, err
            }
            controllerutil.RemoveFinalizer(&aiModel, finalizerName)
            if err := r.Update(ctx, &aiModel); err != nil {
                return ctrl.Result{}, err
            }
        }
        return ctrl.Result{}, nil
    }

    // ============ Step 3: 读取期望状态（CR.Spec） ============
    desiredReplicas := aiModel.Spec.Replicas
    gpuType := aiModel.Spec.GpuType
    framework := aiModel.Spec.Framework

    // ============ Step 4: 获取实际状态（当前 Deployment） ============
    var deployment appsv1.Deployment
    deployName := types.NamespacedName{
        Name:      aiModel.Name + "-serving",
        Namespace: aiModel.Namespace,
    }
    err := r.Get(ctx, deployName, &deployment)

    // ============ Step 5 & 6: Diff + 执行动作 ============
    if apierrors.IsNotFound(err) {
        // Deployment 不存在 → 创建
        deployment = r.buildDeployment(&aiModel, desiredReplicas, gpuType, framework)
        if err := ctrl.SetControllerReference(&aiModel, &deployment, r.Scheme); err != nil {
            return ctrl.Result{}, err
        }
        if err := r.Create(ctx, &deployment); err != nil {
            return ctrl.Result{}, err
        }
        log.Info("Created Deployment", "name", deployment.Name)
    } else if err == nil {
        // Deployment 存在 → 检查是否需要更新
        if *deployment.Spec.Replicas != desiredReplicas {
            deployment.Spec.Replicas = &desiredReplicas
            if err := r.Update(ctx, &deployment); err != nil {
                return ctrl.Result{}, err
            }
            log.Info("Updated Deployment replicas", "desired", desiredReplicas)
        }
    } else {
        return ctrl.Result{}, err
    }

    // ============ Step 7: 更新 CR.Status ============
    aiModel.Status.ReadyReplicas = deployment.Status.ReadyReplicas
    if deployment.Status.ReadyReplicas == desiredReplicas {
        aiModel.Status.Phase = "Running"
    } else {
        aiModel.Status.Phase = "Scaling"
    }
    if err := r.Status().Update(ctx, &aiModel); err != nil {
        return ctrl.Result{}, err
    }

    // 30 秒后重新 Reconcile（定时巡检）
    return ctrl.Result{RequeueAfter: 30 * time.Second}, nil
}
```

### Reconcile 时序图

```mermaid
sequenceDiagram
    participant WQ as WorkQueue
    participant R as Reconcile
    participant IDX as Indexer (缓存)
    participant API as APIServer

    WQ ->> R: 1. 取出 key: ai-serving/llama3-prod
    R ->> IDX: 2. Get AIModel CR 对象
    IDX -->> R: 返回 CR（spec.replicas=3）

    R ->> IDX: 3. Get Deployment（实际状态）
    IDX -->> R: 返回 Deployment（replicas=1）

    R ->> R: 4. Diff: 期望 3 vs 实际 1

    R ->> API: 5. Update Deployment replicas → 3
    API -->> R: OK

    R ->> API: 6. Update CR.Status<br/>(phase=Scaling, readyReplicas=1)
    API -->> R: OK

    R ->> WQ: 7. RequeueAfter: 30s
```

### 关键设计原则

| 原则 | 说明 |
|------|------|
| **[幂等性](../../开发/分布式系统/幂等性.md)** | 同一个 key 可能因多次事件被重复入队，Reconcile 必须幂等——多次执行结果一致。用"先读实际状态再决定动作"代替"直接执行创建" |
| **Level-Triggered 而非 Edge-Triggered** | Reconcile 不关心"发生了什么事件"，只关心"当前期望状态 vs 当前实际状态的差异"——这就是为什么 Event Handler 只传 key 不传事件类型 |
| **Requeue 机制** | 返回 `ctrl.Result{RequeueAfter: 30 * time.Second}` 实现定时巡检；返回 `ctrl.Result{Requeue: true}` 立即重试；返回 error 则按 WorkQueue 退避策略重试 |
| **Owner Reference** | 通过 `SetControllerReference` 设置 CR 为子资源的 Owner，CR 删除时子资源自动级联删除（GC） |

---

<a id="s05"></a>

## 05 · Finalizer —— 优雅清理的钩子

### 问题

CR 被删除时，K8s 只会删除 CR 对象本身和通过 OwnerReference 关联的**集群内**子资源。但**外部资源**怎么办？

- 云上 GPU 实例（按量计费，不释放就烧钱）
- S3 上的模型文件
- Prometheus 中的告警规则
- DNS 记录

### Finalizer 机制

```mermaid
graph TB
    A["用户: kubectl delete aimodel llama3-prod"] --> B{"CR 有 Finalizer？"}
    B -->|"有"| C["K8s 设置 deletionTimestamp<br/>但 不删除 CR"]
    C --> D["Controller 检测到 deletionTimestamp<br/>执行清理逻辑"]
    D --> E["清理完成<br/>移除 metadata.finalizers 中的标记"]
    E --> F["K8s 发现 Finalizer 列表为空<br/>真正删除 CR"]

    B -->|"没有"| G["K8s 直接删除 CR"]

    style C fill:#fdebd0,stroke:#e67e22
    style D fill:#d6eaf8,stroke:#2980b9
    style F fill:#d5f5e3,stroke:#27ae60
```

| 阶段 | 说明 |
|------|------|
| **注册 Finalizer** | CR 创建/更新时，Controller 在 `metadata.finalizers` 添加标记（如 `ml.example.com/aimodel-cleanup`） |
| **删除触发** | 用户 `kubectl delete`，K8s 设置 `deletionTimestamp` 但因 Finalizer 存在**不会真删** |
| **执行清理** | Controller 的 Reconcile 检测到 `deletionTimestamp` 非零 → 执行自定义清理逻辑（释放 GPU、删除 S3 文件等） |
| **移除 Finalizer** | 清理完成后，Controller 从 `metadata.finalizers` 移除标记 |
| **真正删除** | K8s 发现 Finalizer 列表为空，从 [etcd](etcd.md) 中真正删除 CR 对象 |

> **坑**：如果 Controller 挂了或有 bug 导致 Finalizer 永远不被移除，CR 会一直卡在 `Terminating` 状态。紧急处理：`kubectl edit` 手动移除 Finalizer 字段。

---

<a id="s06"></a>

## 06 · 开发框架对比

| 框架 | 语言 | 核心特点 | 适用场景 |
|------|------|---------|---------|
| **Kubebuilder** | Go | 官方推荐，基于 controller-runtime，生成完整脚手架（CRD/Controller/Webhook/RBAC） | 生产级 Operator，追求性能与稳定性 |
| **Operator SDK** | Go / Ansible / Helm | Red Hat 维护，包含 OLM（Operator Lifecycle Manager）集成，支持 OperatorHub 发布 | 多语言团队，需要 OLM 生命周期管理 |
| **Kopf** | Python | 装饰器风格（`@kopf.on.create`），上手极快，10 行代码写一个 Operator | 运维脚本级 Operator，AI 团队快速原型 |
| **KUDO** | YAML（声明式） | 纯声明式，通过 Plan/Phase/Step 描述运维步骤，无需编码 | 简单有状态应用，运维流程标准化 |
| **Metacontroller** | 任意语言 | Webhook 模式——Metacontroller 负责 Watch，业务逻辑写在 HTTP JSON Webhook 中 | 多语言微服务团队，不想学 Go/K8s SDK |

**Kubebuilder 快速上手**（4 条命令）：

```bash
# 1. 初始化项目
kubebuilder init --domain example.com --repo github.com/example/aimodel-operator

# 2. 创建 API（CRD + Controller）
kubebuilder create api --group ml --version v1alpha1 --kind AIModel

# 3. 编辑 api/v1alpha1/aimodel_types.go 定义 Spec/Status 结构
# 4. 编辑 controllers/aimodel_controller.go 实现 Reconcile 逻辑

# 5. 生成 CRD YAML + RBAC + 部署清单
make manifests

# 6. 部署到集群
make deploy IMG=myregistry/aimodel-operator:v0.1.0
```

---

<a id="s07"></a>

## 07 · 生产案例：AI 模型服务 Operator

### 设计目标

将 AI 推理服务的全生命周期（部署、扩缩、升级、故障恢复、清理）编码为 Operator：

```yaml
# 用户只需提交这个 CR，Operator 自动完成所有运维
apiVersion: ml.example.com/v1alpha1
kind: AIModel
metadata:
  name: llama3-prod
spec:
  modelName: llama-3-8b
  replicas: 3
  gpuType: A100
  framework: vLLM
  minReplicas: 2
  maxReplicas: 10
```

### Reconcile 自动创建的子资源

| 子资源 | 作用 | 关键配置 |
|--------|------|---------|
| **Deployment** | 运行推理服务 Pod | GPU request via [Device Plugin](Device%20Plugin.md)；挂载模型文件 Volume |
| **Service** | 暴露推理 API 端点 | ClusterIP，端口 8080 |
| **HPA** | 自动水平扩缩 | 基于 GPU 利用率 / 请求队列长度，minReplicas=2，maxReplicas=10 |
| **PDB** (PodDisruptionBudget) | 保证最小可用副本 | minAvailable=1，避免节点维护时服务中断 |
| **ConfigMap** | 推理框架配置 | vLLM 参数：tensor_parallel_size、max_model_len |

### 自动化运维场景

```mermaid
graph TB
    subgraph 模型版本更新
        V1["CR.spec.modelName<br/>llama-3-8b → llama-3-70b"]
        V2["Reconcile 检测到变化"]
        V3["更新 Deployment image<br/>触发滚动发布"]
    end

    subgraph GPU 节点故障
        G1["Node NotReady<br/>Pod Evicted"]
        G2["Informer Watch 到<br/>Pod Deleted 事件"]
        G3["Reconcile: 实际副本 < 期望<br/>K8s Scheduler 在其他节点重建"]
    end

    subgraph 流量突增
        T1["GPU 利用率 > 80%"]
        T2["HPA 触发扩容"]
        T3["Reconcile 更新 Status<br/>phase=Scaling"]
    end

    V1 --> V2 --> V3
    G1 --> G2 --> G3
    T1 --> T2 --> T3
```

---

<a id="s08"></a>

## 08 · Operator 与 K8s 生态映射

| 生态概念 | 与 Operator 的关系 |
|---------|------------------|
| [Reconciliation](控制循环与调度.md) | Operator 的 Reconcile 就是一个自定义的控制循环，与 Deployment Controller 本质相同 |
| [List-Watch](Kube-APIServer%20与%20etcd.md) | Informer 机制的底层——Reflector 通过 List-Watch 协议从 APIServer 获取资源变更 |
| [Helm](Helm.md) | Helm 管**部署编排**（Day 1：安装/升级/回滚），Operator 管**运行时运维**（Day 2：故障恢复/扩缩/备份） |
| [幂等性](../../开发/分布式系统/幂等性.md) | Reconcile 函数的核心要求——同一个 key 多次入队，执行结果必须一致 |
| [Leader Election](../../开发/分布式系统/分布式锁.md) | 多副本 Operator 通过 Lease 资源选主，只有 Leader 执行 Reconcile，避免冲突 |
| [etcd](etcd.md) | 所有 CR 对象最终存储在 etcd 中，Informer 的 List-Watch 数据源头 |
| [Device Plugin](Device%20Plugin.md) | GPU Operator 通过 Device Plugin 机制向 kubelet 注册 GPU 资源，供推理 Pod 申请 |

---

<a id="s09"></a>

## 09 · Operator 成熟度模型

社区定义了 Operator 的 5 个成熟度等级（Operator Capability Levels）：

| 等级 | 能力 | 说明 | 示例 |
|------|------|------|------|
| **Level 1** | Basic Install | 自动化安装和配置 | Helm Operator：根据 CR 安装 Chart |
| **Level 2** | Seamless Upgrades | 支持版本升级和配置变更 | 自动执行数据库 Migration |
| **Level 3** | Full Lifecycle | 备份、恢复、故障转移 | etcd Operator：自动快照备份和恢复 |
| **Level 4** | Deep Insights | 指标采集、日志聚合、告警 | Prometheus Operator：自动生成采集配置 |
| **Level 5** | Auto Pilot | 自动扩缩、自动调优、自愈 | AI Operator：基于负载自动扩缩 GPU 实例 |

---

[← 上一篇 · Helm、配置管理与扩展模式](扩展模式与配置管理.md) · [本单元目录](../../CATALOG.md#unit-09) · [下一篇 · 集群访问控制、网络策略与可观测性 →](安全与可观测性.md)
