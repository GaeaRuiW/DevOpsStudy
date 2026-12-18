## 全链路引爆 —— kubectl apply -f vllm-deployment.yaml


> **场景设定**：一个 vLLM 大模型推理 Deployment，需要挂载 100GB 模型权重（[[PVC]]），需要 GPU，`replicas: 3`。
>
> **延伸**：生产环境中这个 YAML 通常不是手写的，而是 [[Helm]] Chart 渲染生成——`helm install` 的底层本质就是模板渲染 + 逐个调用 APIServer 创建资源。详见 [[扩展模式与配置管理]]。

---

### 全景架构图

```mermaid
graph TB
    subgraph Client ["客户端"]
        KC["kubectl apply -f<br/>vllm-deployment.yaml"]
    end

    subgraph CP ["控制面 Control Plane"]
        API["① Kube-APIServer<br/>认证 → 准入 → 校验 → 落盘"]
        ETCD[("② etcd<br/>单一真相源")]
        DC["③ Deployment Controller<br/>→ 创建 ReplicaSet"]
        RSC["④ ReplicaSet Controller<br/>→ 创建 3 个 Pod (Pending)"]
        SCH["⑤ Scheduler<br/>Filter → Score → Bind"]

        API <--> ETCD
        ETCD -->|"Watch"| DC
        DC -->|"写回"| API
        ETCD -->|"Watch"| RSC
        RSC -->|"写回"| API
        ETCD -->|"Watch"| SCH
        SCH -->|"Bind 写回"| API
    end

    subgraph WN ["数据面 Worker Node-A"]
        KL["⑥ Kubelet<br/>List-Watch 接单"]
        CSI_P["⑦a CSI 插件<br/>挂载 100GB PVC"]
        CNI_P["⑦b CNI 插件<br/>分配 Pod IP + 路由"]
        CRI_P["⑦c CRI (containerd)<br/>拉镜像 → 起容器"]
        PROBE["⑧ Readiness Probe<br/>模型加载完毕 → Ready ✅"]
        KP["⑨ kube-proxy<br/>IPVS Hash 表更新"]
    end

    subgraph SVC ["服务发现"]
        EC["⑧ Endpoint Controller<br/>Pod IP → Endpoints"]
        ING["⑨ Ingress Controller<br/>路由规则 Reload"]
    end

    KC -->|"HTTP POST"| API
    API -->|"Watch 事件"| KL
    KL --> CSI_P
    KL --> CNI_P
    KL --> CRI_P
    CRI_P --> PROBE
    PROBE -->|"上报 Ready"| API
    API -->|"Watch"| EC
    EC -->|"写入 Endpoints"| API
    API -->|"Watch"| KP
    API -->|"Watch"| ING

    style ETCD fill:#f5d6c6,stroke:#d35400
    style API fill:#d5f5e3,stroke:#27ae60
    style KL fill:#d6eaf8,stroke:#2980b9
```

---

### 第一阶段：控制面的"决策风暴"

#### ① 敲门与验明正身（APIServer & etcd）

```mermaid
sequenceDiagram
    participant KC as kubectl
    participant API as APIServer
    participant ETCD as etcd

    KC ->> API: 1. HTTP POST /apis/apps/v1/deployments<br/>(YAML → JSON)
    API ->> API: 2. 认证鉴权 (RBAC)<br/>你有权限在此 Namespace 部署吗？
    API ->> API: 3. 准入控制 (Admission Control)<br/>Webhook 链拦截/变更
    API ->> API: 4. 数据校验 (Validation)<br/>YAML 语法和字段合法性
    API ->> ETCD: 5. 序列化并持久化 Deployment 对象
    ETCD -->> API: revision +1, 写入成功
    API -->> KC: deployment.apps/vllm created

    Note over KC: 此时连容器的影子都还没有！<br/>全是数据库里的状态声明。
```

> **关键认知**：`deployment.apps/vllm created` 只意味着期望状态写入了 [[etcd]]，**没有任何容器被创建**。

#### ② - ④ 大管家的疯狂调谐（Controller-Manager）

[[Kube-controller-manager|Controller-Manager]] 通过 [[Kube-APIServer 与 etcd|List-Watch]] 长连接接收到事件，触发两轮 [[控制循环与调度|控制循环]]：

```mermaid
sequenceDiagram
    participant ETCD as etcd
    participant DC as Deployment Controller
    participant RSC as ReplicaSet Controller
    participant API as APIServer

    ETCD -->> DC: Watch: ADDED Deployment/vllm
    DC ->> API: 创建 ReplicaSet/vllm-abc<br/>(replicas: 3)
    API ->> ETCD: 持久化 ReplicaSet

    ETCD -->> RSC: Watch: ADDED ReplicaSet/vllm-abc
    RSC ->> RSC: 实际 Pod = 0, 期望 = 3<br/>差值 = 3 → 创建 3 个 Pod
    RSC ->> API: 创建 Pod/vllm-abc-001 (nodeName: 空)
    RSC ->> API: 创建 Pod/vllm-abc-002 (nodeName: 空)
    RSC ->> API: 创建 Pod/vllm-abc-003 (nodeName: 空)
    API ->> ETCD: 持久化 3 个 Pending Pod
```

此时 3 个 Pod 的 `spec.nodeName` 为空，状态 = **Pending**。

#### ⑤ HR 的精打细算（Scheduler）

[[Scheduler]] 抓取到 3 个 `nodeName` 为空的 Pending Pod，执行[[控制循环与调度|两步调度法]]：

| 阶段 | 动作 | 本场景关键检查 |
|------|------|---------------|
| **Filter** | 一票否决 | 无 GPU 的节点 → 淘汰；内存 < requests → 淘汰；不容忍 GPU [[Taint]] → 淘汰 |
| **Score** | 优中选优 | ImageLocality（已有 vLLM 镜像？）+ LeastAllocated（谁更空闲？） |
| **Bind** | 写入 etcd | `nodeName: node-a`，Pod 状态仍为 Pending |

---

### 第二阶段：数据面的"落地施工"（CRI / CNI / CSI 铁三角）

#### ⑥ 包工头接单（Kubelet）

Node-A 上的 [[Kubelet]] 通过 List-Watch 发现："有 3 个 Pod 绑定给我了！" 立即开始在本地筹备。

#### ⑦ 铁三角并发出击

```mermaid
graph LR
    KL["Kubelet"] --> CSI["⑦a CSI 存储就绪"]
    KL --> CNI["⑦b CNI 网络就绪"]
    KL --> CRI["⑦c CRI 容器拉起"]

    CSI --> CSI_D["CSI 插件 → 划分 PV<br/>→ Attach 到 Node<br/>→ Format + Mount<br/>→ 100GB 模型权重就绪"]

    CNI --> CNI_D["CNI 插件 (Calico)<br/>→ 创建 veth pair<br/>→ 分配 10.244.x.x IP<br/>→ 配置 BGP 路由表"]

    CRI --> CRI_D["containerd<br/>→ 拉取 vLLM 镜像<br/>→ OverlayFS 联合挂载<br/>→ containerd-shim<br/>→ nvidia-container-runtime<br/>→ Namespace + Cgroup<br/>→ GPU 驱动注入<br/>→ vLLM 进程 (PID 1) 启动"]

    style CSI fill:#fdebd0,stroke:#e67e22
    style CNI fill:#d5f5e3,stroke:#27ae60
    style CRI fill:#d6eaf8,stroke:#2980b9
```

| 铁三角 | 标准接口 | 本场景动作 | 对应知识点 |
|--------|---------|-----------|-----------|
| **存储（CSI）** | Container Storage Interface | 划分 [[PV]] → Attach 网络盘到 Node → Format → Mount 到容器 | [[PVC]]、[[StorageClass]] |
| **网络（CNI）** | Container Network Interface | 创建 veth pair → 分配 Pod IP → 配置跨节点路由 | [[CNI]]、[[Ingress 与 CNI]] |
| **运行时（CRI）** | Container Runtime Interface | 拉镜像 → [[containerd]] → shim → nvidia-runtime → [[Namespace]] + [[Cgroup]] → 容器启动 | [[容器运行时]]、[[Docker 镜像与容器生命周期]] |

> **GPU 场景特殊点**：普通容器用 `runc` 作为 OCI 运行时。GPU Pod 使用 **nvidia-container-runtime**（runc 的 wrapper），它在创建容器时自动将宿主机的 NVIDIA 驱动和 GPU 设备文件注入到容器的 [[Namespace]] 中。GPU 的注册与分配由 [[Device Plugin]]（nvidia-device-plugin）负责。

---

### 第三阶段：服务发现与网络打通

#### ⑧ 花名册更新（Readiness Probe + Endpoint Controller）

```mermaid
sequenceDiagram
    participant VLLM as vLLM 进程
    participant KL as Kubelet
    participant API as APIServer
    participant EC as Endpoint Controller

    Note over VLLM: 容器启动，开始加载<br/>100GB 模型权重到 GPU 显存<br/>(约 2 分钟)

    loop 每 10s 探测
        KL ->> VLLM: Readiness Probe: GET /health
        VLLM -->> KL: 503 (模型加载中...)
        Note over KL: Pod 状态: Running 但 NOT Ready<br/>→ 不写入 Endpoints
    end

    Note over VLLM: 模型加载完毕！
    KL ->> VLLM: Readiness Probe: GET /health
    VLLM -->> KL: 200 OK ✅
    KL ->> API: 更新 Pod 状态 → Ready

    EC ->> API: Watch 到 Pod Ready
    EC ->> API: 将 Pod IP 写入 Endpoints/EndpointSlice

    Note over EC: 在模型加载完成之前，<br/>没有任何流量会打到这个 Pod
```

> **Readiness Probe 的决定性作用**：100GB 模型加载需要约 2 分钟。在此期间 Pod 虽然 Running，但探针返回 503 → Endpoint Controller **不会**把它加入 [[Endpoints]] → 用户不会收到 503 错误。这是 AI 推理服务高可用的第一道防线。

#### ⑨ 流量大门敞开（kube-proxy & Ingress）

```mermaid
sequenceDiagram
    participant API as APIServer
    participant KP as kube-proxy (所有 Node)
    participant ING as Ingress Controller
    participant USER as 公网用户

    API -->> KP: Watch: Endpoints 更新<br/>新增 10.244.1.5:8080
    KP ->> KP: 计算 Hash → 写入 IPVS 表<br/>Service VIP → 10.244.1.5:8080

    API -->> ING: Watch: Service 后端变化
    ING ->> ING: 重新生成 nginx.conf<br/>nginx -s reload

    USER ->> ING: HTTPS: api.example.com/v1/chat
    ING ->> ING: 路由匹配 → vllm-backend Service
    Note over ING: DNAT by IPVS:<br/>ClusterIP → 10.244.1.5:8080
    ING ->> VLLM: 请求通过 CNI 网络抵达 Pod
    VLLM -->> USER: 流式推理响应 (SSE)
```

1. [[kube-proxy]] Watch 到 [[Endpoints]] 更新 → 将新 Pod IP 写入 IPVS Hash 表（详见 [[kube-proxy 与内核转发]]）
2. [[Ingress]] Controller Watch 到 Service 后端变化 → 动态 Reload 路由规则（详见 [[Ingress 与 CNI]]）
3. 公网请求 → SLB → Ingress → [[Service]] VIP → IPVS DNAT → [[CNI]] 网络 → Pod 容器内 vLLM 进程

**完美闭环。**

---

### 全链路一览表

| 步骤 | 组件 | 动作 | 知识点 |
|------|------|------|--------|
| ① | [[Kube-apiserver\|APIServer]] | RBAC → Admission → Validation → 写入 etcd | [[Kube-APIServer 与 etcd]] |
| ② | [[etcd]] | 持久化 Deployment，revision +1 | [[Kube-APIServer 与 etcd]] |
| ③ | Deployment Controller | Watch → 创建 ReplicaSet | [[控制循环与调度]] |
| ④ | ReplicaSet Controller | Watch → 创建 3 个 Pending Pod | [[控制循环与调度]] |
| ⑤ | [[Scheduler]] | Filter（GPU/资源/污点）→ Score → Bind | [[控制循环与调度]] |
| ⑥ | [[Kubelet]] | Watch → 接单，开始本地施工 | [[控制循环与调度]] |
| ⑦a | CSI 插件 | Attach → Format → Mount 100GB PVC | [[PVC]]、[[StorageClass]] |
| ⑦b | [[CNI]] 插件 | 创建 veth → 分配 IP → BGP 路由 | [[Ingress 与 CNI]] |
| ⑦c | [[CRI]]（containerd） | 拉镜像 → [[Namespace]] + [[Cgroup]] → nvidia-runtime → 容器启动 | [[容器运行时]] |
| ⑧ | Readiness Probe + Endpoint Controller | 模型加载完毕 → Ready → Pod IP 写入 [[Endpoints]] | [[Service 与 Endpoints]] |
| ⑨a | [[kube-proxy]] | Watch Endpoints → IPVS Hash 表更新 | [[kube-proxy 与内核转发]] |
| ⑨b | [[Ingress]] Controller | Watch Service → nginx.conf Reload | [[Ingress 与 CNI]] |
