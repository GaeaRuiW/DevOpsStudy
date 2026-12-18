# Service 与服务发现

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [08 Kubernetes 服务与网络](../../CATALOG.md#unit-08) · 第 01 课

> **学习目标**　后端 Pod 经常变化时，客户端如何保持访问地址稳定？

## 01 · 本质：微服务的固定入口（VIP 幻象）

Service 是 K8s 中实现**服务发现与负载均衡**的核心抽象。它通过 Label Selector 圈定一组 [Pod](Pod.md)，分配一个固定的 ClusterIP（虚拟 IP）和集群内 DNS 域名（`<svc>.<ns>.svc.cluster.local`）。只要 Service 不被删除，IP 和域名永远不变。

## 02 · 核心机制

- **ClusterIP 是假 IP**：不绑定任何物理或虚拟网卡，`ip addr` 找不到它。它完全由内核 netfilter / iptables（或 IPVS）规则实现——数据包命中 ClusterIP 时，内核做 DNAT 转发到真实 Pod IP。
- **与 Endpoints 解耦**：Service 只是逻辑定义，真正决定流量去向的是 [Endpoints](Endpoints.md) 对象。Endpoint Controller 通过 [List-Watch](Kube-APIServer%20与%20etcd.md) 监听 Pod 状态，动态维护 IP 花名册。
- **[kube-proxy](kube-proxy.md)**：运行在每个 Node 上，Watch [Endpoints](Endpoints.md) 变化并刷新本机的 iptables / IPVS 转发规则。IPVS 模式本质是内核态的 [LVS](../网络/LVS与Nginx.md)。详见 [kube-proxy 与内核转发](kube-proxy%20与内核转发.md)。

## 03 · 五种类型

| 类型 | 可达范围 | 说明 |
|------|---------|------|
| **ClusterIP**（默认） | 集群内部 | 分配 VIP，仅集群内 Pod 可访问 |
| **NodePort** | 集群外部 | 在每个 Node 开放固定端口（30000-32767） |
| **LoadBalancer** | 公网 | 调用云厂商 API 创建外部 LB |
| **ExternalName** | DNS 别名 | 返回 CNAME，对接外部服务 |
| **Headless**（`clusterIP: None`） | Pod 直连 | DNS 直接返回每个 Pod 的真实 IP，用于 [StatefulSet](StatefulSet.md) 场景 |

详见 [Service 与 Endpoints](Service%20与%20Endpoints.md)。

---

[← 上一篇 · 滚动发布、资源配额与弹性伸缩](发布策略与资源管理.md) · [本单元目录](../../CATALOG.md#unit-08) · [下一篇 · Endpoints 与后端地址 →](Endpoints.md)
