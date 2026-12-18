## StorageClass

### 本质：动态存储分配的“自动化流水线”
在拥有成千上万个容器的现代 K8s 集群中，如果每个研发想要一块盘，运维人员都得手动去创建 [[PV]]，运维部门一定会疯掉。
**StorageClass（SC）**的出现就是为了解决这个痛点，它实现了存储空间的**按需自动化动态制备（Dynamic Provisioning）**。

### 核心机制
1. **模版与驱动对接**：StorageClass 本质上是一个模版，它里面最重要的一行配置就是 `provisioner`（即关联哪个 **[[CSI]] 控制器插件**，比如 `ebs.csi.aws.com`）。
2. **自动化流水线**：
   - 研发人员提交一个 [[PVC]]，里面指定了 `storageClassName: fast-disk`。
   - K8s 看到后，立刻唤醒名为 `fast-disk` 的 StorageClass。
   - SC 将参数和大小诉求传递给背后的 **[[CSI]] Controller 插件**。
   - CSI 插件调用底层云厂商 API，瞬间切出一块真实的盘，并在 K8s 中自动生成一个 [[PV]]。
   - 最终将这个新造的 PV 和用户的 PVC 绑定。全过程无需任何人工介入。
