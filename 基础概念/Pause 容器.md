# Pause 容器与 Pod 沙箱

[首页](../README.md) / [课程目录](../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../CATALOG.md#unit-06) · 第 02 课

> **学习目标**　业务容器重启后，Pod 的网络环境如何保留？

## 01 · 本质：Pod 的“地基”与“占位符”

在 Kubernetes 中，**Pause 容器（又称 Infra 容器）是每个 Pod 中最先启动的、隐藏在幕后的核心容器**。
你平时写 YAML 部署业务容器时，并不会写它，但 Kubelet 每次拉起一个 Pod 时，都会默认第一个启动它。

## 02 · 为什么必须要有 Pause 容器？

这要回到 Linux [Namespace](../DevOps/操作系统/Namespace.md) 的机制：**Namespace 必须有一个所有者（进程）**。如果拥有这个 Namespace 的进程退出了，这个 Namespace（连同它里面的 IP 地址、路由表等）就会被内核回收销毁。
假设没有 Pause 容器，由业务容器 A 来申请和持有网络。一旦 A 崩溃重启，整个 Pod 的网络环境就会灰飞烟灭，同一 Pod 内的其他容器也会瞬间断网。

所以，K8s 引入了 Pause 容器，它有两个核心作用：

### 持有并稳定 Namespace（网络与通信基石）

Pause 容器启动后，会向内核申请并持有 **Network Namespace** 和 **IPC Namespace**。
随后启动的业务容器和 Sidecar 容器，全部通过 `Join` 的方式加入到 Pause 容器的这两个 Namespace 中。
- **结果**：只要 Pause 容器不挂，Pod 的网络（IP、端口）就永远稳定。业务容器随便挂、随便重启，都不会影响 Pod 的网络拓扑。这也是为什么 Pod 内的容器能用 `localhost` 互相通信的根本原因。

### 扮演 PID 1，回收僵尸进程（可选开启）

在 K8s 中，如果开启了 `shareProcessNamespace`，Pause 容器将作为 Pod 内的 **PID 1 进程（即 init 进程）**。
当业务容器内部产生了一些孤儿进程（父进程崩溃退出，子进程还在），这些孤儿进程会被过继给同 Namespace 的 PID 1（也就是 Pause 容器）。Pause 容器的代码中包含 `wait()` 系统调用，会负责回收这些僵尸进程，防止系统进程表被占满。

## 03 · 源码揭秘：极简至极

Pause 容器的镜像极其微小（不到 1MB），底层代码是用 C 语言写的。
它的主函数（`main`）逻辑极其简单，核心就是一个无限循环的 **`pause()`** 系统调用：
```c
// 伪代码演示
int main() {
    // 处理各种信号，防止被误杀
    setup_sig_handlers();

    // 永远沉睡，不消耗任何 CPU 资源，除非收到特定信号
    for (;;) {
        pause();
    }
    return 0;
}
```
可以说，Pause 容器的一生都在“睡觉”，除了占住那块“地皮”（Namespace），它不消耗任何计算资源。

---

[← 上一篇 · Pod 与容器协作](../DevOps/kubernetes/Pod.md) · [本单元目录](../CATALOG.md#unit-06) · [下一篇 · kube-apiserver 与 API 请求 →](../DevOps/kubernetes/Kube-apiserver.md)
