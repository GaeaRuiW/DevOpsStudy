# Docker 镜像与容器生命周期

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [05 容器隔离与运行时](../../CATALOG.md#unit-05) · 第 05 课

> **学习目标**　跟踪从拉取镜像到启动容器进程的完整过程。

## 01 · Docker 镜像分层（Image Layering）

### 一条指令 = 一个层

Dockerfile 中的每条写入型指令（`FROM`、`RUN`、`COPY`、`ADD`）都会生成一个**只读层（Layer）**。

```dockerfile
FROM ubuntu:22.04          # 第 1 层：基础 OS 文件系统 (~77MB)
RUN apt-get update && \
    apt-get install -y python3  # 第 2 层：包管理器缓存 + python3 二进制
COPY requirements.txt /app/    # 第 3 层：一个小文件
RUN pip install -r /app/requirements.txt  # 第 4 层：Python 依赖包
COPY . /app/                   # 第 5 层：你的业务代码
CMD ["python3", "/app/main.py"]  # 不产生新层（仅写入镜像元数据 config.json）
```

```mermaid
graph BT
    L1["Layer 1: ubuntu:22.04 基础 OS<br/>sha256:a3ed95..."]
    L2["Layer 2: apt-get install python3<br/>sha256:7b2e3f..."]
    L3["Layer 3: COPY requirements.txt<br/>sha256:1c4d8a..."]
    L4["Layer 4: pip install<br/>sha256:9f02bc..."]
    L5["Layer 5: COPY . /app/<br/>sha256:e5f7d1..."]
    Config["config.json<br/>(CMD, ENV, EXPOSE 等元数据)"]

    L1 --> L2 --> L3 --> L4 --> L5
    L5 -.-> Config

    style L1 fill:#e0e0e0,stroke:#666
    style L2 fill:#e0e0e0,stroke:#666
    style L3 fill:#e0e0e0,stroke:#666
    style L4 fill:#e0e0e0,stroke:#666
    style L5 fill:#e0e0e0,stroke:#666
```

### 内容寻址（Content Addressable Storage）

每个层不是按"顺序编号"存储的，而是按**内容的 SHA256 哈希值**寻址。

```bash
# 查看镜像的每一层
docker history nginx:latest
# 查看层的 digest
docker inspect nginx:latest | jq '.[0].RootFS.Layers'
```

这意味着：
- **完全相同内容的层只存一份**。10 个镜像都 `FROM ubuntu:22.04`，宿主机上 ubuntu 基础层只占一份磁盘空间。
- **Pull 时按层去重**。如果本地已有某个 digest 的层，直接跳过不下载，这就是为什么第二次 pull 同系列镜像极快。
- **篡改检测**。任何一个 bit 的改动都会导致 digest 变化，镜像的完整性校验天然内置。

### 层共享 —— 为什么容器启动是"秒级"

```mermaid
graph TB
    subgraph Image ["nginx:latest 镜像（只读）"]
        direction BT
        IL1["Layer 1: debian base"]
        IL2["Layer 2: nginx binary"]
        IL3["Layer 3: default config"]
        IL1 --> IL2 --> IL3
    end

    subgraph C1 ["容器 A"]
        RW1["upperdir A（可写层）"]
    end
    subgraph C2 ["容器 B"]
        RW2["upperdir B（可写层）"]
    end
    subgraph C3 ["容器 C"]
        RW3["upperdir C（可写层）"]
    end

    IL3 --> RW1
    IL3 --> RW2
    IL3 --> RW3
```

启动一个容器**不需要复制整个镜像**。只需在共享的只读层之上创建一个极薄的空 upperdir（可写层），通过 [OverlayFS](../../基础概念/OverlayFS.md) 叠加出 merged 视图即可。这就是"秒级启动"的核心原因——没有数据拷贝。

### 镜像分层与 OverlayFS 的映射关系

| Docker 概念 | OverlayFS 映射 | 说明 |
|------------|----------------|------|
| 镜像各层 (Layer 1~N) | `lowerdir`（多个，冒号分隔） | 所有只读层从下到上依次叠加 |
| 容器可写层 | `upperdir` | 容器运行时产生的所有文件变更 |
| 容器看到的根文件系统 `/` | `merged` | lowerdir + upperdir 的最终合并视图 |

验证方式：
```bash
# 找到一个运行中容器的 OverlayFS 挂载信息
docker inspect <container_id> | jq '.[0].GraphDriver.Data'
# 输出:
# {
#   "LowerDir": "/var/lib/docker/overlay2/<hash1>/diff:/var/lib/docker/overlay2/<hash2>/diff:...",
#   "UpperDir": "/var/lib/docker/overlay2/<hash>/diff",
#   "MergedDir": "/var/lib/docker/overlay2/<hash>/merged",
#   "WorkDir": "/var/lib/docker/overlay2/<hash>/work"
# }
```

### 多阶段构建（Multi-stage Build）—— 生产镜像瘦身利器

**痛点**：编译型语言（Go/Java/C++）的构建环境动辄几百 MB（gcc、maven、node_modules），但运行时根本不需要这些。如果只用一个 Dockerfile 阶段，编译工具会永久留在镜像层里。

```dockerfile
# ====== 阶段 1：构建 ======
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app/server

# ====== 阶段 2：运行 ======
FROM alpine:3.19
COPY --from=builder /app/server /app/server
CMD ["/app/server"]
```

- 最终镜像**只包含阶段 2 的层**，不携带 Go 编译器和源码。
- 一个 Go 服务的镜像可以从 ~800MB 压缩到 ~15MB。
- AI Infra 场景：训练镜像（含 CUDA toolkit + PyTorch 源码编译）和推理镜像（仅含 runtime + 模型 serving 框架）应该分开构建，避免把几十 GB 的编译环境带进生产。

## 02 · `docker run` 全链路 —— 一条命令背后的 7 个阶段

当你敲下 `docker run -d -p 8080:80 nginx` 时，底层经历了以下完整链路：

```mermaid
sequenceDiagram
    participant User as 用户终端
    participant CLI as Docker CLI
    participant Daemon as Docker Daemon<br/>(dockerd)
    participant CTD as containerd
    participant Shim as containerd-shim
    participant Runc as runc
    participant Kernel as Linux Kernel

    User->>CLI: docker run -d -p 8080:80 nginx
    CLI->>Daemon: POST /containers/create (REST API)

    Note over Daemon: ① 解析参数 & 镜像准备
    Daemon->>Daemon: 检查本地镜像缓存
    Daemon->>Daemon: 缓存未命中 → docker pull 逐层下载

    Note over Daemon: ② 准备 rootfs
    Daemon->>Daemon: OverlayFS 叠加镜像各层 (lowerdir)<br/>+ 创建空 upperdir (可写层)<br/>→ mount 出 merged 目录

    Note over Daemon: ③ 生成 OCI Bundle
    Daemon->>Daemon: 生成 config.json<br/>(Namespace/Cgroup 配置、ENV、CMD)

    Daemon->>CTD: ④ 创建容器 (gRPC)
    CTD->>Shim: ⑤ 启动 containerd-shim
    Shim->>Runc: ⑥ 执行 runc create + runc start

    Runc->>Kernel: clone() 创建 Namespace
    Runc->>Kernel: 写入 Cgroup 限制
    Runc->>Kernel: pivot_root 切换根文件系统
    Runc->>Kernel: execve() 启动容器主进程

    Note over Runc: runc 退出（使命完成）
    Note over Shim: 接管容器，成为父进程

    Daemon->>Daemon: ⑦ 网络配置 (libnetwork)
    Note over Daemon: 创建 veth pair<br/>一端插入容器 Network Namespace<br/>一端挂到 docker0 网桥<br/>配置 iptables 端口映射 8080→80

    CLI-->>User: 返回 Container ID
```

### 逐阶段详解

#### ① 参数解析与镜像准备

Docker CLI 解析命令行参数后，通过 Unix Socket（`/var/run/docker.sock`）向 Docker Daemon 发送 REST API 请求。Daemon 首先在本地镜像缓存中按 `image:tag` 查找。如果没有命中，触发 `docker pull`：
- 向 Registry（如 Docker Hub）请求 **Manifest**（镜像清单），获得各层的 digest 列表。
- **逐层下载**，每层是一个压缩的 tar 包。已存在的层（digest 匹配）直接跳过。
- 所有层下载完成后，校验 digest，写入 `/var/lib/docker/overlay2/`。

#### ② 准备 rootfs（与 [OverlayFS](../../基础概念/OverlayFS.md) 的交汇点）

Daemon 将镜像各层目录作为 `lowerdir`，创建一个空的 `upperdir` 和 `workdir`，调用 `mount -t overlay` 将它们叠合成一个 `merged` 目录。这个 merged 就是容器将看到的根文件系统。

#### ③ 生成 OCI Runtime Bundle

Daemon 根据镜像的 `config.json`（CMD、ENV、EXPOSE 等元数据）和用户传入的运行参数（`-p`、`-e`、`--memory`、`--cpus` 等），生成符合 OCI Runtime Spec 的 `config.json`。这份配置精确描述了容器需要哪些 [Namespace](../操作系统/Namespace.md)、[Cgroup](../操作系统/Cgroup.md) 限制多少资源、挂载哪些文件系统。

#### ④⑤⑥ containerd → shim → runc（与 [容器运行时](容器运行时.md) 的交汇点）

- Daemon 通过 gRPC 调用 [containerd](containerd.md)，请求创建并启动容器。
- containerd 为该容器 fork 出一个 [containerd-shim](containerd-shim.md) 进程。
- shim 调用 **runc**，runc 执行真正的内核系统调用：
  - `clone()` + 各种 `CLONE_NEW*` 标志创建 Namespace（PID / NET / MNT / UTS / IPC）
  - 将容器进程写入 Cgroup 的对应子目录，施加 CPU / 内存限制
  - `pivot_root()` 将容器进程的根文件系统切换到 merged 目录
  - `execve()` 启动容器主进程（如 `nginx: master process`）
- runc 完成后**自行退出**，shim 接管成为容器的父进程，负责日志收集和状态汇报。

#### ⑦ 网络配置（libnetwork）

容器进程已经跑起来了，但此时容器还是"断网"状态。Docker Daemon 的网络组件 **libnetwork** 接管：
1. 创建一对 **veth pair**（虚拟网线）。
2. veth 的一端放入容器的 Network Namespace，配置为 `eth0`，分配 IP（默认从 `172.17.0.0/16` 网段）。
3. veth 的另一端挂到宿主机的 **docker0 网桥**。
4. 在宿主机上写入 **iptables / nftables** 规则，实现 `-p 8080:80` 的端口映射（DNAT）。

至此，`docker run` 完成。用户拿到 Container ID，容器已在后台运行。

## 03 · 镜像 vs 容器 —— 一句话总结关系

> **镜像是只读的模板（类比"类 Class"），容器是镜像加了一层可写层后的运行实例（类比"对象 Instance"）。**

| 维度 | 镜像 (Image) | 容器 (Container) |
|------|-------------|------------------|
| **状态** | 静态、不可变 | 动态、有生命周期 |
| **文件系统** | 只有 lowerdir（只读层） | lowerdir + upperdir + merged |
| **可写性** | 不可写 | upperdir 可写（CoW） |
| **创建方式** | `docker build` / `docker commit` | `docker run` / `docker create` |
| **存储位置** | `/var/lib/docker/overlay2/` 的 diff 目录 | 同路径，但多了 upperdir 和 merged |
| **数量关系** | 一个镜像可以启动无数个容器 | 每个容器对应一个独立的可写层 |

## 04 · AI Infra 视角

1. **训练镜像 vs 推理镜像分离**：训练镜像包含 CUDA Toolkit、PyTorch 源码编译产物、数据预处理工具，体积动辄 20~50 GB。通过多阶段构建，推理镜像只保留 runtime 和 model serving 框架（如 vLLM/Triton），可压缩到 3~5 GB，大幅缩短 Pod 冷启动时间。
2. **镜像预热（Image Pre-pull）**：在 GPU 节点上提前通过 [DaemonSet](../kubernetes/DaemonSet.md) 拉取大体积训练/推理镜像，避免 Pod 调度后卡在 ImagePullBackOff 长达数分钟。
3. **镜像层缓存优化 CI/CD**：Dockerfile 中将变化频率低的指令放在前面（`FROM`、`RUN apt-get`），变化频率高的放在后面（`COPY . /app`）。这样 CI 构建时可以最大程度命中层缓存，将构建时间从分钟级压缩到秒级。

> **延伸阅读**：CI 中的构建加速与质量门禁见 [DAG流水线与质量门禁](../CICD/DAG流水线与质量门禁.md)，镜像安全扫描与签名验证见 [DevSecOps供应链安全](../CICD/DevSecOps供应链安全.md)。

---

[← 上一篇 · OverlayFS 与镜像分层](../../基础概念/OverlayFS.md) · [本单元目录](../../CATALOG.md#unit-05) · [下一篇 · 容器运行时与 OCI 规范 →](容器运行时.md)
