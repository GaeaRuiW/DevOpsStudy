# API Server 与 etcd 的读写链路

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 05 课

> **学习目标**　客户端怎样通过 List 和 Watch 跟踪资源变化？

<details>
<summary>本篇目录 · 6 节</summary>

- [01 · etcd：集群的"绝对真理"与记忆中枢](#s01)
- [02 · Kube-APIServer：唯一的总前台与大权独揽者](#s02)
- [03 · 声明式 API —— "我要什么" vs "怎么做"](#s03)
- [04 · List-Watch 机制](#s04)
- [05 · 一个请求的完整旅程](#s05)
- [06 · CRD 扩展 —— 声明式 API 的终极能力](#s06)

</details>

<a id="s01"></a>

## 01 · etcd：集群的"绝对真理"与记忆中枢

### 本质

[etcd](etcd.md) 是一个基于 **Raft 强一致性算法**的分布式 Key-Value 数据库。K8s 集群里**所有**的状态数据——Node 数量、Pod 清单、Secret 密码、ConfigMap 配置——全部持久化在 etcd 中。

| 特性 | 说明 |
|------|------|
| **数据模型** | 扁平化 KV，Key 按目录结构组织（如 `/registry/pods/default/nginx-xxx`） |
| **一致性** | Raft 协议，写入必须被多数节点（Quorum）确认才算成功。典型的 [CP 系统](../../开发/分布式系统/CAP与BASE.md) |
| **部署要求** | 节点必须奇数（3 / 5 / 7），防止脑裂；SSD + 低延迟网络是硬性要求 |
| **版本机制** | 每个 Key 带有 `revision`（全局递增版本号），Watch 正是基于此实现增量推送 |

### 生死劫

etcd 数据丢失 = 整个 K8s 集群**脑死亡**。即使底层的容器还在跑，K8s 也彻底失去了对它们的控制——因为"期望状态"没了，[Controller-Manager](Kube-controller-manager.md) 的 Reconcile 循环无从对比。

> **生产铁律**：etcd 必须定时备份（`etcdctl snapshot save`），并将快照存储到集群外部（对象存储 / 异地机房）。

---

<a id="s02"></a>

## 02 · Kube-APIServer：唯一的总前台与大权独揽者

### 强制规定

K8s 规定：**任何组件**——[Scheduler](Scheduler.md)、[Controller-Manager](Kube-controller-manager.md)、[Kubelet](Kubelet.md)、甚至你敲的 `kubectl`——都**绝对不允许**直接读写 etcd。所有增删改查必须通过 APIServer。

```mermaid
graph TB
    kubectl["kubectl"] -->|"REST API"| API["Kube-APIServer<br/>（唯一合法网关）"]
    Sched["Scheduler"] -->|"List-Watch"| API
    CM["Controller-Manager"] -->|"List-Watch"| API
    KL["Kubelet (每个 Node)"] -->|"List-Watch"| API
    API <-->|"唯一读写通道"| ETCD[("etcd<br/>集群状态")]

    Sched -.->|"直接连 etcd ?"| ETCD
    linkStyle 5 stroke:red,stroke-width:2px,stroke-dasharray:5

    style ETCD fill:#f5d6c6,stroke:#d35400
    style API fill:#d5f5e3,stroke:#27ae60
```

### 为什么这么"霸道"？

| 层级 | 能力 | 说明 |
|------|------|------|
| **鉴权（AuthN / AuthZ）** | RBAC | 谁都能查库还得了？APIServer 校验请求身份（ServiceAccount / 证书）和权限（Role / ClusterRole） |
| **准入控制（Admission Control）** | Webhook 链 | 请求通过鉴权后，还要经过一系列 Admission Webhook 的拦截和变更（如自动注入 Sidecar、强制资源配额） |
| **数据校验（Validation）** | Schema 校验 | 乱七八糟的 YAML 直接打回，保证写进 etcd 的数据绝对干净 |
| **缓存减压** | 内存缓存 | 读请求直接从 APIServer 缓存返回，保护 etcd 不被海量并发压垮 |

### 无状态特性

APIServer 本身是**无状态（Stateless）**的——所有持久数据都在 etcd 里。这意味着可以横向扩展：部署 3~5 个 APIServer 实例，前面挂一个 [Nginx](../网络/LVS与Nginx.md) / HAProxy 做负载均衡，实现控制面高可用。

---

<a id="s03"></a>

## 03 · 声明式 API —— "我要什么" vs "怎么做"

K8s 的设计哲学不是命令式（"创建一个 Pod"），而是**声明式**（"我期望有 3 个 Nginx 副本"）：

| 维度 | 命令式（Imperative） | 声明式（Declarative） |
|------|---------------------|---------------------|
| **用户说** | "帮我创建 1 个 Pod" | "我期望有 3 个 Nginx 副本在运行" |
| **系统行为** | 执行一次动作 | **持续**对比期望状态与实际状态，自动修复差异 |
| **幂等性** | 重复执行会创建多个 | 重复提交同一 YAML，结果不变（详见 [幂等性](../../开发/分布式系统/幂等性.md)） |
| **代表** | `kubectl run` / `docker run` | `kubectl apply -f deployment.yaml` |

声明式 API 的强大之处：你把 YAML（期望状态）提交给 APIServer，APIServer 存入 etcd；[Controller-Manager](Kube-controller-manager.md) 通过 List-Watch 感知到变化，自动将实际状态向期望状态收敛。**即使 Pod 挂了、Node 宕了，Controller 也会持续修复**——这就是 K8s "自愈"能力的本质。

---

<a id="s04"></a>

## 04 · List-Watch 机制

K8s 组件之间是怎么配合干活的？你新建一个 Pod，[Scheduler](Scheduler.md) 怎么**瞬间**就知道要去调度它？

### 初级思维：轮询（Polling）

[Scheduler](Scheduler.md) 每隔 1 秒问一次 APIServer："有新 Pod 吗？"——如果集群有几万个 Pod，APIServer 和 etcd 的 CPU 直接原地爆炸。

### 架构师思维：List-Watch 事件驱动

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant A as APIServer
    participant E as etcd

    Note over S,A: 启动阶段
    S->>A: 1. List：全量拉取所有待调度 Pod
    A->>E: 查询 /registry/pods
    E-->>A: 返回全量数据 + 当前 revision=100
    A-->>S: 返回 Pod 列表 (revision=100)

    Note over S,A: 进入 Watch 长连接
    S->>A: 2. Watch：从 revision=100 开始监听
    Note over S,A: HTTP 长连接<br/>(Chunked / HTTP/2 Stream)

    Note over E: 用户 apply 了一个新 Pod
    E-->>A: revision=101, Event: ADDED pod/nginx-xyz
    A-->>S: 3. 推送 Event: ADDED pod/nginx-xyz
    Note over S: 立即执行调度逻辑

    Note over E: 用户删了一个 Pod
    E-->>A: revision=102, Event: DELETED pod/old-xxx
    A-->>S: 4. 推送 Event: DELETED pod/old-xxx
```

| 阶段 | 动作 | 说明 |
|------|------|------|
| **List** | 全量拉取 | 组件启动时一次性拉取当前所有数据，同步到本地缓存（Informer Cache） |
| **Watch** | 增量监听 | 基于 HTTP 长连接（[Chunked 分块传输](../网络/长连接与短连接.md) / HTTP/2 Stream），APIServer **主动推送**增量事件 |
| **Event 类型** | ADDED / MODIFIED / DELETED | etcd 的 revision 机制保证事件不丢不乱 |

### 客户端侧：Informer 机制

在 Go 的 `client-go` 库中，List-Watch 被封装为 **Informer**：

```
Informer = List + Watch + 本地缓存 + 事件分发 (EventHandler)
```

- **本地缓存（Store）**：List 拉回的全量数据 + Watch 推送的增量，合并成一份完整的本地缓存。组件读数据时直接查本地缓存，**不再请求 APIServer**，进一步减轻 APIServer 压力。
- **事件分发（EventHandler）**：`AddFunc` / `UpdateFunc` / `DeleteFunc` 回调函数，组件只需注册处理逻辑即可。

> **这就是 K8s 能够支撑千 Node、万 Pod 级别并发的核心秘密：全异步的事件驱动架构！**

---

<a id="s05"></a>

## 05 · 一个请求的完整旅程

以 `kubectl apply -f deployment.yaml` 为例，走完 APIServer 的全链路：

```mermaid
graph LR
    U["kubectl apply"] -->|"REST API POST"| AUTH["AuthN/AuthZ<br/>RBAC 鉴权"]
    AUTH -->|"通过"| ADM["Admission Control<br/>Webhook 链"]
    ADM -->|"通过"| VAL["Validation<br/>Schema 校验"]
    VAL -->|"通过"| ETCD["写入 etcd<br/>revision +1"]
    ETCD -->|"Watch 事件"| CM["Controller-Manager<br/>创建 ReplicaSet 再创建 Pod"]
    CM -->|"新 Pod 写回 etcd"| ETCD2["etcd<br/>revision +N"]
    ETCD2 -->|"Watch 事件"| SCHED["Scheduler<br/>Filter Score Bind"]
    SCHED -->|"绑定结果写回 etcd"| ETCD3["etcd"]
    ETCD3 -->|"Watch 事件"| KL["Kubelet<br/>调用 CRI 拉起容器"]
```

每一步都经过 APIServer 中转，任何组件都不直接碰 etcd——这就是 K8s 控制面的铁律。完整的端到端链路（含数据面 CRI/CNI/CSI 和服务发现）详见 [kubectl apply 全链路](kubectl%20apply%20全链路.md)。

---

<a id="s06"></a>

## 06 · CRD 扩展 —— 声明式 API 的终极能力

K8s 不仅管 Pod、Deployment 这些内置资源。通过 **CRD（Custom Resource Definition）**，你可以自定义任意资源类型，让 APIServer 像管理原生资源一样管理它们：

| 概念 | 说明 |
|------|------|
| **CRD** | 向 APIServer 注册一种新资源（如 `RayCluster`、`PyTorchJob`） |
| **CR（Custom Resource）** | CRD 的实例，一份描述期望状态的 YAML |
| **Operator / 自定义控制器** | 你自己写的 Controller，List-Watch 监听 CR 的变化并执行业务逻辑 |

> **AI Infra 实战**：提交一个 `RayCluster` YAML → APIServer 存入 etcd 并触发 Watch → 你编写的 AI Operator 收到 ADDED 事件 → 自动拉起 GPU 容器、配置 NCCL 网络、挂载模型权重卷。整个流程完全复用 K8s 的声明式 API + List-Watch 底座。

---

[← 上一篇 · etcd 与集群状态存储](etcd.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · kube-controller-manager 与控制器 →](Kube-controller-manager.md)
