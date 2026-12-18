## dockershim

### 本质：时代的眼泪（K8s 的妥协补丁）
`dockershim` 是 Kubernetes 早期版本中内置的一个**适配器代码**。
当年 K8s 推出 **[[CRI]] (Container Runtime Interface)** 标准时，Docker 仗着自己是行业霸主，**拒绝去原生实现 CRI 接口**。
为了能让 K8s 依然能用 Docker 跑容器，K8s 社区只能无奈地自己在 [[Kubelet]] 的代码里硬塞进了一块叫 `dockershim` 的代码。

### 它的作用与原罪
- **作用**：当 Kubelet 发出标准 CRI 请求时，`dockershim` 会把它“翻译”成 Docker Engine 能听懂的 API 请求发给 Docker。
- **原罪（为什么被抛弃）**：
  这条调用链路极其臃肿且奇葩：`Kubelet -> dockershim -> Docker Daemon -> containerd -> shim -> runc`。
  这里面过了一层毫无必要的 Docker Daemon，不仅平白无故增加了 CPU 消耗和网络延迟，而且 `dockershim` 的维护成本极高，因为每次 Docker 更新 API，K8s 都得跟着改代码。

### 历史的终结
在 Kubernetes 1.20 宣布废弃，并在 **1.24 版本中被彻底移除**。
如今的 K8s 直接通过 CRI 插件对话 **[[containerd]]**，彻底踢开了中间的 Docker Daemon 和 `dockershim`，实现了底层的轻量化。这也是为什么很多人说“K8s 不再支持 Docker”的真相（其实不支持的只是 Docker Engine，Docker 编译的镜像依然能完美运行）。
