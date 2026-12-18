# eBPF 与内核可观测性

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [03 Linux I/O 与排障](../../CATALOG.md#unit-03) · 第 08 课

> **学习目标**　解释探针、校验器和 Map 在观测链路中的分工。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么需要 eBPF？](#s01)
- [02 · eBPF 架构全景](#s02)
- [03 · eBPF vs 传统内核模块](#s03)
- [04 · Hook 点与应用场景](#s04)
- [05 · 杀手级应用](#s05)
- [06 · eBPF 程序的生命周期](#s06)
- [07 · eBPF 与 K8s 生态映射](#s07)
- [08 · eBPF 工具链速查](#s08)
- [09 · eBPF 的局限性与注意事项](#s09)

</details>

> **思考题**　eBPF 到底是什么？为什么它能在不修改内核源码的情况下扩展内核能力？它和传统内核模块的区别？在可观测性和网络领域有哪些杀手级应用？

---

<a id="s01"></a>

## 01 · 为什么需要 eBPF？

### 传统内核扩展的痛点

Linux 内核是操作系统的核心——所有网络包的转发、[系统调用](../../基础概念/syscall.md)的处理、文件系统的读写，都发生在[内核态](用户态内核态.md)。然而，如果你想在内核中添加自定义逻辑（比如一种新的网络策略、一套自定义的性能追踪），传统方案只有一条路：**编写 Loadable Kernel Module（LKM，可加载内核模块）**。

LKM 的致命问题：
1. **安全性为零**：内核模块运行在 Ring 0，与内核拥有同等权限。一个空指针解引用就能导致 **Kernel Panic → 整机宕机**。
2. **开发周期极长**：需要深入理解内核内部数据结构，编译依赖特定内核头文件，调试手段原始（printk 大法）。
3. **版本不兼容**：内核数据结构在不同版本之间频繁变化（没有稳定 ABI），为 5.4 编译的模块在 5.15 上大概率无法加载。
4. **运维噩梦**：在生产环境的几千台机器上滚动部署一个内核模块，风险等级堪比"带电换引擎"。

### eBPF 的革命性突破

**eBPF（extended Berkeley Packet Filter）** 的核心思想是：**在内核中运行一个沙箱化的虚拟机**，让用户态程序可以安全、动态地注入逻辑到内核的关键路径上。

- **安全**：所有 eBPF 程序在加载前必须通过**验证器（Verifier）**的静态分析——保证不会死循环、不会越界访问内存、不会 crash 内核。
- **动态加载**：无需重启内核或机器，通过 `bpf()` 系统调用即时加载/卸载。
- **高性能**：验证通过后，eBPF 字节码被 **JIT（Just-In-Time）编译器**编译为原生机器码（x86/ARM），执行效率接近手写内核代码。
- **版本兼容**：通过 **CO-RE（Compile Once – Run Everywhere）** 和 **BTF（BPF Type Format）** 技术，一次编译的 eBPF 程序可以在不同内核版本上运行。

> **一句话总结**：eBPF 之于 Linux 内核，就像 JavaScript 之于浏览器——让一个原本封闭的运行时变成了可编程的平台。

---

<a id="s02"></a>

## 02 · eBPF 架构全景

```mermaid
graph TD
    subgraph UserSpace [用户空间 User Space]
        direction TB
        BCC[BCC / bpftrace<br/>高级追踪工具]
        Cilium[Cilium / Falco / Tetragon<br/>K8s 生态工具]
        Bpftool[bpftool / libbpf<br/>底层工具库]
    end

    subgraph KernelEntry [内核入口]
        Syscall[bpf 系统调用]
        Verifier[Verifier 验证器<br/>静态安全检查]
        JIT[JIT Compiler<br/>编译为原生机器码]
    end

    subgraph KernelRuntime [内核运行时]
        direction TB
        Maps[BPF Maps<br/>内核态 ↔ 用户态<br/>数据共享]
        Helpers[Helper Functions<br/>内核 API 白名单]
    end

    subgraph HookPoints [Hook 挂载点]
        XDP[XDP<br/>网卡驱动层]
        TC[TC<br/>流量控制层]
        Kprobes[kprobes / kretprobes<br/>内核函数追踪]
        Tracepoints[Tracepoints<br/>静态追踪点]
        CgroupHook[Cgroup Hooks<br/>容器级别控制]
        Socket[Socket Hooks<br/>套接字层]
    end

    BCC --> Syscall
    Cilium --> Syscall
    Bpftool --> Syscall
    Syscall --> Verifier
    Verifier -->|通过| JIT
    Verifier -->|拒绝: 不安全| Syscall
    JIT --> HookPoints
    HookPoints <--> Maps
    HookPoints <--> Helpers
    Maps <-.用户态读取.-> UserSpace
```

### 核心组件详解

| 组件 | 职责 | 类比 |
|------|------|------|
| **Verifier（验证器）** | 静态分析 eBPF 字节码：检查是否有死循环、越界内存访问、未初始化变量。**不通过验证的程序绝不会被执行** | 安检机——上飞机前必须过 |
| **JIT Compiler** | 将验证通过的 eBPF 字节码编译为 x86/ARM 原生机器码，消除解释执行的开销 | 从脚本语言到编译语言的加速 |
| **BPF Maps** | 内核态与用户态之间的高性能数据通道。支持 Hash、Array、Ring Buffer、LRU 等多种数据结构 | 内核与用户态之间的"共享内存数据库" |
| **Helper Functions** | 内核暴露给 eBPF 程序的一组白名单 API（如获取当前时间、读取进程信息、操作网络包） | eBPF 程序的"标准库" |
| **Hook Points** | eBPF 程序的挂载位置——决定了程序在内核的哪个执行路径上被触发 | "在哪里埋点" |

---

<a id="s03"></a>

## 03 · eBPF vs 传统内核模块

核心结论：**eBPF 用"受限的自由"换来了安全性和可维护性**。

| 维度 | eBPF 程序 | 传统内核模块 (LKM) |
|------|-----------|-------------------|
| **安全性** | 🛡️ **沙箱隔离**：Verifier 静态保证不会 crash 内核 | ⚠️ **无限制**：与内核同权限，bug = Kernel Panic |
| **加载方式** | ✅ **动态加载**：`bpf()` syscall 即时注入，无需重启 | ❌ 需编译 `.ko` 文件，`insmod` 加载，部分场景需重启 |
| **稳定性** | ✅ Verifier 保证程序终止、内存安全 | ⚠️ 可能引发 panic、内存泄漏、死锁 |
| **性能** | ✅ JIT 编译为原生机器码，接近内核原生 | ✅ 原生内核代码，性能最优 |
| **开发难度** | 中等：C/Rust + BCC/libbpf 工具链，bpftrace 一行搞定简单追踪 | 极高：纯内核 C 开发，需深入理解内核内部结构 |
| **版本兼容** | ✅ CO-RE + BTF：一次编译，跨内核版本运行 | ❌ 每个内核版本可能需要重新编译 |
| **功能范围** | 受限：只能调用 Helper Functions，不能任意调用内核函数 | 无限制：可以调用任何内核导出符号 |
| **生产部署** | 低风险：加载失败只是返回错误，不影响系统 | 高风险：加载失败可能导致系统不稳定 |

---

<a id="s04"></a>

## 04 · Hook 点与应用场景

eBPF 的威力取决于它能挂载到内核的哪些位置。不同的 Hook 点决定了 eBPF 程序能"看到"什么、能"做"什么。

```mermaid
graph TB
    subgraph Network ["网络数据包的生命周期"]
        direction TB
        NIC["🔌 网卡 NIC"] --> XDP_Hook["XDP Hook<br/>最早拦截点"]
        XDP_Hook --> TC_Hook["TC Hook<br/>流量控制层"]
        TC_Hook --> Netfilter["Netfilter / iptables"]
        Netfilter --> Socket_Hook["Socket Hook<br/>套接字层"]
        Socket_Hook --> App["应用进程"]
    end

    subgraph Kernel ["内核函数调用"]
        direction TB
        SyscallEntry["系统调用入口"] --> Tracepoint_Hook["Tracepoint Hook"]
        Tracepoint_Hook --> KFunc["内核函数"]
        KFunc --> Kprobe_Hook["kprobe / kretprobe Hook"]
    end

    subgraph Container ["容器与 Cgroup"]
        direction TB
        CgroupHook2["Cgroup Hook"] --> PodNetwork["Pod 网络策略"]
        CgroupHook2 --> ResourceCtrl["资源控制"]
    end

    style XDP_Hook fill:#e74c3c,color:#fff
    style TC_Hook fill:#e67e22,color:#fff
    style Socket_Hook fill:#3498db,color:#fff
    style Kprobe_Hook fill:#2ecc71,color:#fff
    style Tracepoint_Hook fill:#9b59b6,color:#fff
    style CgroupHook2 fill:#1abc9c,color:#fff
```

### Hook 点速查表

| Hook 类型 | 挂载位置 | 典型应用场景 | 代表工具/项目 |
|-----------|---------|-------------|-------------|
| **XDP (eXpress Data Path)** | 网卡驱动层，数据包进入内核协议栈**之前** | DDoS 防御（百万级 pps 丢包）、高性能负载均衡、流量镜像 | Facebook Katran、Cloudflare |
| **TC (Traffic Control)** | 内核流量控制层（ingress/egress） | 容器网络数据面、替代 iptables 实现网络策略、流量整形 | **Cilium CNI** 的核心数据面 |
| **kprobes / kretprobes** | 任意内核函数的入口/返回处 | 性能分析、延迟追踪、内核函数调用链分析 | bpftrace、BCC tools（如 `funclatency`） |
| **tracepoints** | 内核预定义的静态追踪点 | [系统调用](../../基础概念/syscall.md)审计、调度器事件分析、块设备 I/O 追踪 | bpftrace、perf |
| **cgroup hooks** | [Cgroup](Cgroup.md) 级别的网络/资源事件 | K8s Pod 级别网络策略、容器级别流量控制 | Cilium NetworkPolicy |
| **socket hooks** | 套接字操作层（connect/sendmsg 等） | Service Mesh 加速（socket 级别重定向，绕过内核协议栈） | Cilium Service Mesh |

### XDP 的三种工作模式

XDP 是 eBPF 在网络领域最强大的 Hook 点，它有三种运行模式，性能从高到低：

| 模式 | 执行位置 | 性能 | 要求 |
|------|---------|------|------|
| **Offloaded XDP** | 直接在智能网卡（SmartNIC）硬件上执行 | 🚀 最高：线速处理 | 需要硬件支持（如 Netronome） |
| **Native XDP** | 网卡驱动的收包路径中执行（软件） | ⚡ 极高：单核百万 pps | 需要网卡驱动支持 XDP |
| **Generic XDP** | 内核协议栈的通用路径中执行 | 🐢 最慢（但仍比 iptables 快） | 任何网卡都支持，用于开发测试 |

---

<a id="s05"></a>

## 05 · 杀手级应用

### Cilium —— 用 eBPF 重塑 K8s 网络

Cilium 是当今最具影响力的 eBPF 项目，它用 eBPF 从根本上替代了传统 K8s 网络的 iptables 数据面。

**传统 kube-proxy 的痛点**（详见 [kube-proxy 与内核转发](../kubernetes/kube-proxy%20与内核转发.md)）：
- kube-proxy 通过 iptables/IPVS 实现 [Service](../kubernetes/Service.md) 到 Pod 的转发。
- iptables 规则是线性匹配的，**O(N) 复杂度**。当集群中有数千个 Service 时，每个数据包都要遍历上万条规则，延迟线性增长。
- iptables 规则更新是全量替换，更新一个 Service 需要重写所有规则，大规模集群中规则更新需要数秒。

**Cilium 的 eBPF 方案**：
- 在 **TC hook** 和 **XDP hook** 上挂载 eBPF 程序，直接在数据包进入内核协议栈的早期进行 Service 转发。
- 使用 **BPF Hash Map** 存储 Service → Endpoints 的映射，查找复杂度 **O(1)**。
- 支持直接在 XDP 层做负载均衡，跳过整个内核网络栈，性能比 IPVS 高出一个量级。

```mermaid
graph LR
    subgraph Traditional ["传统 kube-proxy"]
        direction TB
        Pkt1["数据包"] --> IPT["iptables 规则链<br/>O(N) 线性遍历"]
        IPT --> Pod1["目标 Pod"]
    end

    subgraph CiliumWay ["Cilium eBPF"]
        direction TB
        Pkt2["数据包"] --> BPF["eBPF @ TC/XDP<br/>BPF Map O(1) 查找"]
        BPF --> Pod2["目标 Pod"]
    end

    style IPT fill:#e74c3c,color:#fff
    style BPF fill:#2ecc71,color:#fff
```

> 📌 深入参考：[Cilium](../kubernetes/Ingress%20与%20CNI.md)、[替代 kube-proxy](../kubernetes/kube-proxy%20与内核转发.md)

### 可观测性三件套

eBPF 在可观测性领域的核心优势：**无需修改应用代码（No Instrumentation）**，直接在内核层面采集数据。

| 工具 | 定位 | 工作原理 | 适用场景 |
|------|------|---------|---------|
| **bpftrace** | 命令行级性能追踪 | 类 AWK 语法的 one-liner，底层编译为 eBPF 程序挂载到 kprobes/tracepoints | 生产环境实时排障："哪个进程在疯狂读磁盘？" |
| **Pixie** | K8s 集群自动遥测 | 自动用 eBPF 采集 HTTP/gRPC/MySQL/DNS 等协议的请求级别指标，无需 Sidecar | "我想看所有 Pod 之间的 HTTP 延迟分布" |
| **Hubble** | Cilium 的网络可观测层 | 基于 Cilium 的 eBPF 数据面，提供 L3/L4/L7 网络流量可视化和 DNS 审计 | "两个 Service 之间的流量被哪条 NetworkPolicy 阻断了？" |

**bpftrace 实战示例**——追踪所有进程的 `open()` 系统调用：
```bash
# 一行命令，零侵入，无需重启任何服务
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
```

### 安全：内核级运行时防护

传统的容器安全方案（如 AppArmor、SELinux）是基于静态策略的。eBPF 为安全领域带来了**运行时动态检测**的能力：

- **Tetragon（Cilium 出品）**：在内核层面实时监控进程的 [系统调用](../../基础概念/syscall.md)、文件访问、网络连接，支持实时阻断恶意行为（如检测到容器内执行 `curl` 下载可疑脚本时立即 kill）。
- **Falco（CNCF 项目）**：利用 eBPF（或内核模块）监控系统调用，基于规则引擎检测异常行为（如容器内启动 shell、读取 `/etc/shadow`）。

> 📌 深入参考：[安全与可观测性](../kubernetes/安全与可观测性.md)

### Service Mesh 加速：消灭 Sidecar 的额外跳数

传统 Service Mesh（如 Istio + Envoy）的架构是每个 Pod 注入一个 Sidecar 代理。每个请求需要经过：

```
App → iptables → Envoy Sidecar（当前 Pod）→ 网络 → Envoy Sidecar（目标 Pod）→ iptables → App
```

这意味着每个请求额外增加了 **2 次用户态↔内核态切换**（详见 [用户态内核态](用户态内核态.md)）和 **2 次 TCP 连接的开销**。

**Cilium Service Mesh 的 eBPF 方案**：
- 用 **socket hook** 直接在内核层面完成 L4 负载均衡和流量重定向。
- 对于 L7 策略（如 HTTP 路由），仅在需要时才启用 Envoy（Per-Node 模式，而非 Per-Pod Sidecar）。
- 消除了 Sidecar 模式下的额外网络跳数，**延迟降低 30%-50%**，**资源消耗大幅减少**。

---

<a id="s06"></a>

## 06 · eBPF 程序的生命周期

理解一个 eBPF 程序从编写到执行的完整流程：

```mermaid
graph LR
    A["1️⃣ 编写<br/>C / Rust 源码"] --> B["2️⃣ 编译<br/>Clang/LLVM → BPF 字节码"]
    B --> C["3️⃣ 加载<br/>bpf() syscall 送入内核"]
    C --> D["4️⃣ 验证<br/>Verifier 静态分析"]
    D -->|通过| E["5️⃣ JIT 编译<br/>字节码 → 原生机器码"]
    D -->|拒绝| F["返回错误码<br/>程序不会执行"]
    E --> G["6️⃣ 挂载到 Hook 点<br/>开始在内核中执行"]
    G --> H["7️⃣ 数据通信<br/>通过 BPF Maps<br/>与用户态交互"]
```

### Verifier 的检查清单

Verifier 是 eBPF 安全模型的基石。它在程序加载时进行严格的静态分析：

1. **控制流检查**：程序必须是有限的（DAG——有向无环图），不允许无限循环（循环上界必须可计算）。
2. **内存安全**：所有内存访问必须在合法范围内，不允许越界读写。
3. **类型安全**：寄存器中的值有明确类型（指针 vs 标量），不允许非法的类型转换。
4. **指令限制**：程序长度有上限（Linux 5.2+ 为 100 万条指令），防止过于复杂的程序拖慢内核。
5. **Helper 白名单**：只能调用内核允许的 Helper Functions，不能直接调用任意内核函数。

---

<a id="s07"></a>

## 07 · eBPF 与 K8s 生态映射

eBPF 并不是孤立的技术，它已经深度融入了 Kubernetes 的各个层面：

| K8s / Linux 概念 | eBPF 的融合方式 | 说明 |
|------------------|----------------|------|
| [Cgroup](Cgroup.md) | eBPF cgroup hooks | 在 [Cgroup](Cgroup.md) 级别挂载 eBPF 程序，实现 Pod 级别的网络策略和流量控制。Cilium 的 NetworkPolicy 底层就是 cgroup eBPF |
| [Namespace](Namespace.md) | eBPF 可感知 network namespace | eBPF 程序可以读取数据包所属的 network namespace，实现跨 namespace 的流量追踪和策略 |
| [kube-proxy 与内核转发](../kubernetes/kube-proxy%20与内核转发.md) | Cilium 用 eBPF 替代 iptables/IPVS | 从 O(N) iptables 规则匹配升级为 O(1) BPF Map 查找，大规模集群网络性能提升数倍 |
| [安全与可观测性](../kubernetes/安全与可观测性.md) | Tetragon / Falco | 用 eBPF 在内核态实时监控 syscall 和进程行为，实现运行时安全检测与响应 |
| [IO模型](IO模型.md) | XDP 在 NIC driver 层拦截 | XDP 比 [epoll](IO模型.md) 更早介入数据包处理——epoll 是"数据到了 socket 后高效分发"，XDP 是"数据还没进协议栈就处理掉" |
| [用户态内核态](用户态内核态.md) | eBPF 模糊了用户态/内核态的边界 | 用户编写的逻辑在内核态执行，但受 Verifier 沙箱保护，兼得内核性能与用户态安全 |
| [进程线程协程](进程线程协程.md) | eBPF 追踪进程调度事件 | 通过 tracepoints 追踪 `sched_switch`、`sched_wakeup` 等调度器事件，分析容器级别的 [上下文切换](上下文切换.md) 开销 |

---

<a id="s08"></a>

## 08 · eBPF 工具链速查

| 工具 | 层级 | 说明 |
|------|------|------|
| **bpftrace** | 高级追踪 | 类 AWK 语法，one-liner 追踪。适合生产环境快速排障 |
| **BCC (BPF Compiler Collection)** | 高级工具集 | 包含 60+ 即用工具（`tcplife`、`execsnoop`、`biolatency` 等） |
| **libbpf** | C 库 | 官方推荐的 eBPF 开发库，支持 CO-RE |
| **libbpf-rs / Aya** | Rust 库 | 用 Rust 编写 eBPF 程序，内存安全 |
| **Cilium** | K8s CNI | 用 eBPF 实现 K8s 网络、安全、可观测 |
| **bpftool** | 底层管理 | 查看/管理系统中已加载的 eBPF 程序和 Maps |
| **Tetragon** | 安全 | Cilium 出品，eBPF 运行时安全与可观测 |
| **Pixie** | K8s 可观测 | 自动用 eBPF 采集应用级遥测数据 |

### BCC 经典工具示例

```bash
# 追踪所有新创建的进程
execsnoop

# 追踪 TCP 连接建立，包含延迟
tcpconnlat

# 追踪块设备 I/O 延迟分布（直方图）
biolatency

# 追踪 TCP 连接的生命周期（建立→关闭），显示 PID、进程名、持续时间
tcplife

# 追踪文件系统级别的慢 I/O
fileslower 10  # 显示耗时 > 10ms 的文件 I/O
```

---

<a id="s09"></a>

## 09 · eBPF 的局限性与注意事项

eBPF 不是万能的。作为 DevOps/SRE 工程师，你需要清醒地认识到它的边界：

1. **内核版本要求**：eBPF 的核心功能需要 Linux 4.x+，而很多高级特性（如 BTF、CO-RE、Ring Buffer）需要 5.x+。CentOS 7（内核 3.10）基本无法使用现代 eBPF。
2. **Verifier 的保守性**：Verifier 会拒绝它无法证明安全的程序，即使程序实际上是安全的。复杂的循环和指针操作可能需要特殊技巧才能通过验证。
3. **栈空间限制**：eBPF 程序的栈大小限制为 **512 字节**，不能声明大型局部变量（需要用 BPF Maps 或 Per-CPU Array 替代）。
4. **不能直接睡眠**：eBPF 程序不能调用可能睡眠的函数（如内存分配），因为它运行在内核的不可抢占上下文中。
5. **调试困难**：虽然比内核模块好很多，但 eBPF 程序的调试仍然不如用户态程序直观，主要依赖 `bpf_printk()` 输出到 trace_pipe。

---

[← 上一篇 · sendfile 与文件传输](../../基础概念/sendfile.md) · [本单元目录](../../CATALOG.md#unit-03) · [下一篇 · Linux 网络与系统排障 →](Linux网络与系统排障.md)
