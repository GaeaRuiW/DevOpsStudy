# Endpoints 与后端地址

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [08 Kubernetes 服务与网络](../../CATALOG.md#unit-08) · 第 02 课

> **学习目标**　Service 的后端地址从哪里来，什么时候会更新？

## 01 · 本质：Service 背后的真实 IP 花名册

Endpoints 是 K8s 中与 [Service](Service.md) 同名自动创建的对象，记录着该 Service 所有**健康且就绪**的后端 [Pod](Pod.md) 的 IP + 端口列表。它才是真正决定流量去向的实体。

## 02 · 维护机制

1. **Endpoint Controller**（[Kube-controller-manager](Kube-controller-manager.md) 内部）通过 [List-Watch](Kube-APIServer%20与%20etcd.md) 监听 Service 的 Label Selector 和 Pod 状态。
2. Pod 启动且 **Readiness Probe 通过** → 该 Pod 的 IP:Port 被写入 Endpoints。
3. Pod 崩溃 / Readiness Probe 失败 → IP 被**秒级踢除**，新流量不再路由到该 Pod。
4. [kube-proxy](kube-proxy.md) Watch 到 Endpoints 变化 → 刷新本机 iptables / IPVS 规则。详见 [kube-proxy 与内核转发](kube-proxy%20与内核转发.md)。

> Readiness Probe 是 Pod 进入 Endpoints 的"门票"——没有它或探针未通过，Pod 永远不会出现在转发列表中。

## 03 · EndpointSlice（K8s 1.21+ 标配）

早期 Endpoints 对象将所有 Pod IP 塞在一起，单 Pod 变动需全量更新整个对象。在万级 Pod 规模下引发 APIServer 性能灾难。

**EndpointSlice** 将 IP 切分为多个 Slice（每个默认 100 条）：
- 单 Pod 变动 → 只更新所在 Slice → 增量分发，影响极小
- APIServer 压力从 O(全量) 降为 O(单 Slice)

详见 [Service 与 Endpoints](Service%20与%20Endpoints.md)。

---

[← 上一篇 · Service 与服务发现](Service.md) · [本单元目录](../../CATALOG.md#unit-08) · [下一篇 · Service 与后端地址的关联 →](Service%20与%20Endpoints.md)
