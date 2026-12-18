# StatefulSet 与有状态副本

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 10 课

> **学习目标**　重建副本后，名称、启动顺序和存储如何保持稳定？

## 01 · 本质：有状态应用的守护者

与 [Deployment](Deployment.md) 相反，StatefulSet 专门用于部署**有状态（Stateful）**的应用（如 MySQL、Redis、Kafka、Zookeeper、Elasticsearch 等）。
有状态应用具有“不可替代性”：Pod 之间有主从关系，每个 Pod 的数据、网络身份都是独一无二的，绝不能随便被别的 Pod 替换。

## 02 · 核心特性

1. **稳定的网络标识（主机名）**：StatefulSet 创建的 Pod，名字带有极其严格的顺序编号（如 `mysql-0`, `mysql-1`），而不是像 Deployment 那样生成一串随机乱码。即便 Pod 挂了在另一台机器上重启，它的名字和网络 DNS 域名**永远保持不变**。这对于数据库集群互相寻找节点至关重要。
2. **稳定的持久化存储**：结合 [StorageClass](StorageClass.md)，StatefulSet 会为每个 Pod **独立动态绑定**一个独立的 [PVC](PVC.md)。`mysql-0` 挂载的盘就是盘 A。哪怕 `mysql-0` 节点宕机被调度到其他节点，K8s 也会确保盘 A 紧紧跟着 `mysql-0` 一起挂载过去，绝不会发生数据错乱。
3. **有序部署与销毁**：StatefulSet 的启动是**严格串行**的。必须等 `mysql-0` 完全 Ready 后，才会启动 `mysql-1`。删除时则是逆序（先杀 `1` 再杀 `0`）。这保证了分布式数据库在初始化时能正确建立主从选举集群。

---

[← 上一篇 · DaemonSet 与节点级服务](DaemonSet.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · Kubernetes 控制循环与调度流程 →](控制循环与调度.md)
