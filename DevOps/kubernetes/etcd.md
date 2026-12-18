# etcd 与集群状态存储

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 04 课

> **学习目标**　为什么 Kubernetes 需要一致的集群状态存储？

## 01 · 本质：Kubernetes 的"唯一真理之源"

etcd 是一个高可用、强一致性的**分布式键值（Key-Value）数据库**，通常部署在 K8s 的 Master 节点上。
在整个 K8s 集群中，**所有**的集群配置、状态数据、对象的 YAML 甚至账号密码（Secret），统统都持久化存储在 etcd 里。

## 02 · 架构与 DevOps 核心

1. **单点交互**：在 K8s 架构中，**只有 [APIServer](Kube-apiserver.md) 允许直接读写 etcd**。其他所有组件（[Kubelet](Kubelet.md)、[Scheduler](Scheduler.md)、[Controller-Manager](Kube-controller-manager.md)）想获取数据，必须通过 APIServer 中转。这保证了数据的安全和校验逻辑的一致性。详见 [Kube-APIServer 与 etcd](Kube-APIServer%20与%20etcd.md)。
2. **Raft 共识算法**：etcd 底层使用 [Raft](../../开发/分布式系统/Raft.md) 协议来保证分布式环境下的数据强一致性。因此，etcd 节点必须是奇数个（3、5、7），以防止脑裂（Brain Split），并保证在少数节点挂掉时依然能正常选举 Leader 和写入数据。这使得 etcd 成为典型的 **CP 系统**——分区发生时宁可拒绝写入也不写出矛盾数据。详见 [CAP与BASE](../../开发/分布式系统/CAP与BASE.md)。
3. **性能瓶颈**：随着 K8s 集群规模变大（数千个 Node，数万个 Pod），etcd 的读写延迟往往会成为整个集群的性能瓶颈（尤其是写操作必须落盘并同步大多数节点）。SSD 硬盘和良好的网络延迟对于大规模 K8s 的 etcd 节点是硬性要求。

## 03 · 数据模型与版本机制

- **Key 结构**：扁平化 KV，按目录组织（如 `/registry/pods/default/nginx-xxx`、`/registry/secrets/kube-system/...`）。
- **Revision**：每次写操作全局递增一个 revision 号。List-Watch 机制正是基于 revision 实现增量事件推送——Watch 从指定 revision 开始，etcd 推送之后的所有变更事件。
- **Compact & Defrag**：随着 revision 持续增长，历史版本会占用磁盘。需要定期执行 `etcdctl compact` 清理旧版本，并 `etcdctl defrag` 回收碎片空间。

## 04 · 生产备份

etcd 数据丢失等于整个 K8s 集群脑死亡（期望状态消失，[Controller-Manager](Kube-controller-manager.md) 的 Reconcile 循环无从对比）。

**备份铁律**：
- 定时执行 `etcdctl snapshot save /backup/etcd-$(date +%Y%m%d).db`
- 快照存储到集群外部（对象存储 / 异地机房），不能只放在本机
- 恢复：`etcdctl snapshot restore` → 替换数据目录 → 重启 etcd

详细的 etcd 空间爆满排查四步法、性能瓶颈指标与千节点 etcd 调优见 [生产运维与集群规划](生产运维与集群规划.md)。

---

[← 上一篇 · kube-apiserver 与 API 请求](Kube-apiserver.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · API Server 与 etcd 的读写链路 →](Kube-APIServer%20与%20etcd.md)
