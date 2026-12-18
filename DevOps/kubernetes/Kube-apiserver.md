# kube-apiserver 与 API 请求

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 03 课

> **学习目标**　资源写入存储前需要经过哪些检查？

## 01 · 本质：Kubernetes 唯一的 API 网关

Kube-apiserver 是 K8s 控制面的核心入口组件，运行在 Master 节点上。整个集群中，**只有 APIServer 被允许直接读写 [etcd](etcd.md)**，所有其他组件（[Scheduler](Scheduler.md)、[Controller-Manager](Kube-controller-manager.md)、[Kubelet](Kubelet.md)、`kubectl`）必须通过 APIServer 的 RESTful API 进行交互。

## 02 · 核心能力

1. **鉴权（RBAC）**：校验请求身份（X.509 证书 / ServiceAccount Token）和权限（Role / ClusterRole），未授权请求直接拒绝。详见 [安全与可观测性](安全与可观测性.md)。
2. **准入控制（Admission Control）**：请求通过鉴权后，经过一系列 Admission Webhook 链拦截——可自动注入 Sidecar、强制资源配额、修改默认值。
3. **数据校验（Validation）**：基于 OpenAPI Schema 校验资源对象的字段合法性，不合格的 YAML 直接打回。
4. **List-Watch 事件驱动**：各组件通过 HTTP 长连接（Chunked / HTTP/2 Stream）向 APIServer 发起 Watch，APIServer 在 etcd 状态变更时主动推送增量事件（ADDED / MODIFIED / DELETED）。详见 [Kube-APIServer 与 etcd](Kube-APIServer%20与%20etcd.md)。
5. **CRD 扩展入口**：通过 CRD 注册自定义资源后，APIServer 像管理原生资源一样提供 CRUD + Watch 能力，是 Operator 模式的基石。详见 [扩展模式与配置管理](扩展模式与配置管理.md)。

## 03 · 架构特性

- **无状态（Stateless）**：所有持久数据存在 [etcd](etcd.md) 中，APIServer 本身不保存状态。可横向扩展部署多副本，前端挂 [Nginx / HAProxy](../网络/LVS与Nginx.md) 负载均衡。
- **内存缓存**：APIServer 在内存中缓存 etcd 数据，读请求直接从缓存返回，保护 etcd 不被高并发压垮。

---

[← 上一篇 · Pause 容器与 Pod 沙箱](../../基础概念/Pause%20容器.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · etcd 与集群状态存储 →](etcd.md)
