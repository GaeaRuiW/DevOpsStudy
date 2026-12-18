## Kube-apiserver

### 本质：Kubernetes 唯一的 API 网关
Kube-apiserver 是 K8s 控制面的核心入口组件，运行在 Master 节点上。整个集群中，**只有 APIServer 被允许直接读写 [[etcd]]**，所有其他组件（[[Scheduler]]、[[Kube-controller-manager|Controller-Manager]]、[[Kubelet]]、`kubectl`）必须通过 APIServer 的 RESTful API 进行交互。

### 核心能力
1. **鉴权（RBAC）**：校验请求身份（X.509 证书 / ServiceAccount Token）和权限（Role / ClusterRole），未授权请求直接拒绝。详见 [[安全与可观测性]]。
2. **准入控制（Admission Control）**：请求通过鉴权后，经过一系列 Admission Webhook 链拦截——可自动注入 Sidecar、强制资源配额、修改默认值。
3. **数据校验（Validation）**：基于 OpenAPI Schema 校验资源对象的字段合法性，不合格的 YAML 直接打回。
4. **List-Watch 事件驱动**：各组件通过 HTTP 长连接（Chunked / HTTP/2 Stream）向 APIServer 发起 Watch，APIServer 在 etcd 状态变更时主动推送增量事件（ADDED / MODIFIED / DELETED）。详见 [[Kube-APIServer 与 etcd]]。
5. **CRD 扩展入口**：通过 CRD 注册自定义资源后，APIServer 像管理原生资源一样提供 CRUD + Watch 能力，是 Operator 模式的基石。详见 [[扩展模式与配置管理]]。

### 架构特性
- **无状态（Stateless）**：所有持久数据存在 [[etcd]] 中，APIServer 本身不保存状态。可横向扩展部署多副本，前端挂 [[LVS与Nginx|Nginx / HAProxy]] 负载均衡。
- **内存缓存**：APIServer 在内存中缓存 etcd 数据，读请求直接从缓存返回，保护 etcd 不被高并发压垮。
