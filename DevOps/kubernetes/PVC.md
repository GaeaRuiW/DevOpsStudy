# PVC 与卷绑定

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [09 Kubernetes 存储与集群运维](../../CATALOG.md#unit-09) · 第 02 课

> **学习目标**　PVC 一直 Pending 时，先检查哪些匹配条件？

## 01 · 本质：用户的存储“需求单”

PVC 是 Namespace 级别的资源，它代表了用户（或某个 [Pod](Pod.md)）对存储资源的**消费请求和声明**。

## 02 · 核心交互逻辑

在 K8s 中，**Pod 永远不应该直接去绑定 [PV](PV.md)**，而是应该绑定 PVC。
1. **提出需求**：开发人员写一个 PVC 的 YAML，声明：“我需要一个 50GB 大小的、支持 ReadWriteOnce（单节点读写）的盘。”
2. **系统撮合（Binding）**：K8s 的存储控制器会去集群里找，有没有刚好满足这个要求的空闲 [PV](PV.md)？如果有，就把这个 PVC 和那个 PV 牢牢绑在一起。如果没有，并且配置了 [StorageClass](StorageClass.md)，就会让 SC 立刻自动造一个出来并绑定。
3. **Pod 使用**：最终，Pod 的 `volumes` 配置里只需写上这个 PVC 的名字即可。

通过引入 PVC 这一层抽象，K8s 完美实现了**“研发”与“运维”职责的解耦**。开发人员只需要提需求（PVC），而底层到底是用阿里云还是本地硬盘，开发人员完全不需要关心。

---

[← 上一篇 · PV 与持久化存储资源](PV.md) · [本单元目录](../../CATALOG.md#unit-09) · [下一篇 · StorageClass 与动态供给 →](StorageClass.md)
