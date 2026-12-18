## PV (Persistent Volume)

### 本质：集群级别的存储“资产”
PV 是 Kubernetes 里的全局资源，它代表了底层存储系统（如 AWS EBS、Ceph 集群、NFS 服务器）中**确确实实划出来的一块物理存储空间**。

### 核心特性
- **生命周期独立**：PV 作为一个独立存在的资源，它的生命周期和任何使用它的 [[Pod]] 是完全脱钩的。即使 Pod 被删除了，PV 及其里面的数据依然可以安然无恙（这取决于你配置的回放策略 Reclaim Policy）。
- **静态 vs 动态**：
  - 早年是**静态制备（Static Provisioning）**：系统管理员必须手动去 Ceph 里建一个 100G 的盘，然后写个 PV 的 yaml 把它引入集群，极其繁琐。
  - 现在全是**动态制备（Dynamic Provisioning）**：依靠 [[StorageClass]] 自动化工厂，当用户需要盘时，自动实时生成 PV，不再需要人工干预。
