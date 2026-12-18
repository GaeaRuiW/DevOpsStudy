# StorageClass 与动态供给

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [09 Kubernetes 存储与集群运维](../../CATALOG.md#unit-09) · 第 03 课

> **学习目标**　提交 PVC 后，什么决定创建哪种存储卷？

## 01 · 本质：动态存储分配的“自动化流水线”

在拥有成千上万个容器的现代 K8s 集群中，如果每个研发想要一块盘，运维人员都得手动去创建 [PV](PV.md)，运维部门一定会疯掉。
**StorageClass（SC）**的出现就是为了解决这个痛点，它实现了存储空间的**按需自动化动态制备（Dynamic Provisioning）**。

## 02 · 核心机制

1. **模版与驱动对接**：StorageClass 本质上是一个模版，它里面最重要的一行配置就是 `provisioner`（即关联哪个 **[CSI](CSI.md) 控制器插件**，比如 `ebs.csi.aws.com`）。
2. **自动化流水线**：
   - 研发人员提交一个 [PVC](PVC.md)，里面指定了 `storageClassName: fast-disk`。
   - K8s 看到后，立刻唤醒名为 `fast-disk` 的 StorageClass。
   - SC 将参数和大小诉求传递给背后的 **[CSI](CSI.md) Controller 插件**。
   - CSI 插件调用底层云厂商 API，瞬间切出一块真实的盘，并在 K8s 中自动生成一个 [PV](PV.md)。
   - 最终将这个新造的 PV 和用户的 PVC 绑定。全过程无需任何人工介入。

---

[← 上一篇 · PVC 与卷绑定](PVC.md) · [本单元目录](../../CATALOG.md#unit-09) · [下一篇 · CSI 与存储驱动 →](CSI.md)
