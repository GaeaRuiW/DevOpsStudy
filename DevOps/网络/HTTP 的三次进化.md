# HTTP/1.1、HTTP/2 与 HTTP/3

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [04 网络协议与流量转发](../../CATALOG.md#unit-04) · 第 06 课

> **学习目标**　对照三个版本，指出队头阻塞分别出现在哪一层。

## 01 · 核心概念解析

### HTTP/1.1 —— 缝缝补补的"排队买票"模型

**进步**：默认开启了 Keep-Alive（长连接），不用每次发请求都重新三次握手了（详见 [TIME_WAIT](TIME_WAIT.md)）。

**致命缺陷 —— HTTP 层的队头阻塞（Head-of-Line Blocking）**：

HTTP/1.1 是纯文本协议，请求和响应必须**严格排队**。假设在同一个 [TCP](tcp.md) 连接上，你发了请求 A（下载 100MB 权重文件），接着发了请求 B（获取一个 1KB 的 JSON 状态）。服务器必须先完完整整地把 100MB 传完，才能传那个 1KB 的 JSON。B 被 A 死死堵在后面。

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Server as 服务器

    Note over Client,Server: 同一条 TCP 连接（Keep-Alive）

    Client->>Server: 请求 A（下载 100MB 模型权重）
    Server-->>Client: 响应 A ... 持续传输中 ...

    Note over Client: 请求 B（1KB JSON）排队等待中...
    Note over Client: 请求 C（2KB 状态码）排队等待中...

    Server-->>Client: 响应 A 传输完毕（漫长等待）
    Client->>Server: 请求 B（终于轮到了）
    Server-->>Client: 响应 B（1KB，秒回）
    Client->>Server: 请求 C
    Server-->>Client: 响应 C
```

> 浏览器的无奈绕行：对同一域名强行开 6 条 TCP 并发连接，用连接数硬抗队头阻塞，极其浪费 [文件描述符](../../基础概念/文件描述符.md) 和端口资源。

### HTTP/2 —— 二进制分帧与"多路复用"

**革命性改造**：把纯文本协议变成了**二进制帧（Frame）**，引入了**流（Stream）**的概念。

```mermaid
graph LR
    subgraph HTTP1 ["HTTP/1.1 — 串行排队"]
        direction TB
        A1["请求 A（大）"] --> B1["请求 B（小）"] --> C1["请求 C（小）"]
    end

    subgraph HTTP2 ["HTTP/2 — 多路复用"]
        direction TB
        MUX["单条 TCP 连接"]
        S1["Stream 1: A 的帧"]
        S2["Stream 2: B 的帧"]
        S3["Stream 3: C 的帧"]
        MUX --> S1
        MUX --> S2
        MUX --> S3
    end
```

**多路复用（Multiplexing）**：一条 TCP 连接上可以同时跑成百上千个 Stream。请求 A 和 B 的数据被切碎成一块块帧（Frame），打上各自的 Stream ID，在同一个 TCP 通道里**交织混流传输**。接收端根据 Stream ID 重新拼装。大文件 A 再也堵不住小文件 B。

| 特性 | 说明 |
|------|------|
| **二进制分帧** | 替代 HTTP/1.1 的纯文本解析，性能更高、解析无歧义 |
| **多路复用** | 一个连接并发传输多条流，彻底消灭 HTTP 层队头阻塞 |
| **HPACK 头部压缩** | 把重复的 Header 字典化 + 霍夫曼编码，减少 80%+ 的头部传输量 |
| **服务端推送** | 服务器可以主动推送客户端即将需要的资源（如 CSS/JS） |

> **AI Infra 关联**：gRPC 就是强依赖 HTTP/2 多路复用的 RPC 框架。Protobuf 二进制序列化 + HTTP/2 多路复用 + 双向流式传输，是 AI 微服务间通信的黄金组合。

### HTTP/2 的悲剧 —— TCP 层的队头阻塞

HTTP/2 完美解决了**应用层**的排队问题，但它依然跑在 TCP 上。而 TCP 是严格保证字节有序的（详见 [TCP](tcp.md)）。

假设一条 TCP 连接里跑了 100 个 HTTP/2 Stream，底层网络丢了 1 个包（属于 Stream 1）：
- TCP 会把**整个连接踩刹车**——即使 Stream 2~100 的数据都已经到了网卡缓冲区，TCP 也不准操作系统把它们交给应用层，必须等丢失的包重传成功。
- 这就是 **TCP 层的队头阻塞**——一处丢包，全家罚站。

```mermaid
graph TB
    subgraph TCP_HoL ["TCP 层队头阻塞"]
        direction LR
        PKT1["包 1<br/>Stream 1"]
        PKT2["包 2 ❌<br/>Stream 1<br/>(丢失!)"]
        PKT3["包 3 ✓<br/>Stream 2"]
        PKT4["包 4 ✓<br/>Stream 3"]
        PKT5["包 5 ✓<br/>Stream 4"]

        PKT1 --> PKT2
        PKT2 -->|"等待重传..."| PKT3
        PKT3 -->|"被阻塞"| PKT4
        PKT4 -->|"被阻塞"| PKT5
    end

    BLOCK["Stream 2/3/4 的数据<br/>已经到了，但不能读取！<br/>必须等 Stream 1 的包重传成功"]
    TCP_HoL --> BLOCK
```

> **弱网下 HTTP/2 甚至不如 HTTP/1.1**：HTTP/1.1 开 6 条连接，丢包只影响其中一条；HTTP/2 所有流挤在一条连接里，丢包影响全部。

### HTTP/3（QUIC）—— 干掉 TCP，基于 UDP 涅槃重生

既然 TCP 这个底层地基改不动了（全地球的路由器和操作系统都焊死了 TCP 的逻辑），那就不用 TCP 了。

HTTP/3 基于 [UDP](udp.md)，在其之上由 Google 主导构建了 **QUIC 协议**——在用户态手写了一套可靠传输，把 TCP 的拥塞控制（详见 [滑动窗口与拥塞控制](滑动窗口与拥塞控制.md)）、重传机制全部搬到了应用层实现。

```mermaid
graph TB
    subgraph QUIC_Streams ["HTTP/3 (QUIC) — Stream 物理独立"]
        direction LR
        QS1["Stream 1<br/>丢包 → 只卡 Stream 1"]
        QS2["Stream 2<br/>正常传输 ✓"]
        QS3["Stream 3<br/>正常传输 ✓"]
        QS4["Stream 4<br/>正常传输 ✓"]
    end

    NOBLOCK["每条 Stream 有独立序列号空间<br/>一条流丢包，其他流不受影响<br/>彻底消灭一切队头阻塞"]
    QUIC_Streams --> NOBLOCK
```

| HTTP/3 核心能力 | 说明 |
|-----------------|------|
| **彻底消灭队头阻塞** | Stream 之间物理独立，各有独立的序列号空间，丢包互不影响 |
| **0-RTT 建连** | 首次 1-RTT，重连 0-RTT 即可发数据（TCP+TLS 需要 3-RTT） |
| **连接迁移** | 不绑定 IP:Port，而是绑定 Connection ID。WiFi 切 5G 不断线 |
| **用户态可靠传输** | 绕过内核僵化的 TCP 栈，在应用层实现拥塞控制，可快速迭代升级 |

> QUIC 协议的完整架构对比和 AI Infra 中的 RDMA 应用，详见 [UDP](udp.md)。

## 02 · 三代协议全景对比

| 维度 | HTTP/1.1 | HTTP/2 | HTTP/3 (QUIC) |
|------|----------|--------|---------------|
| **传输层** | [TCP](tcp.md) | [TCP](tcp.md) | [UDP](udp.md) + QUIC |
| **格式** | 纯文本 | 二进制帧 | 二进制帧 |
| **并发模型** | 串行排队（或开多条连接） | 多路复用（单连接多 Stream） | 多路复用（Stream 物理独立） |
| **HTTP 层队头阻塞** | 有 | 无 | 无 |
| **TCP 层队头阻塞** | 有（单连接时） | 有（致命！） | 无 |
| **建连延迟** | 1-RTT (TCP) + 2-RTT (TLS) | 同 HTTP/1.1 | 1-RTT / 0-RTT |
| **头部压缩** | 无 | HPACK | QPACK |
| **典型场景** | 传统 Web | gRPC / 内部微服务 | 移动端 / 弱网 / 边缘 AI |

## 03 · AI Infra 架构师视角：东西向 vs 南北向选型

```mermaid
graph LR
    subgraph NS ["南北向（面向用户）"]
        Mobile["移动端 / 边缘客户端"]
        GW["API 网关<br/>(Nginx / Envoy)"]
        Mobile -->|"HTTP/3 (QUIC)<br/>弱网友好 + 0-RTT"| GW
    end

    subgraph EW ["东西向（内部微服务）"]
        GW -->|"gRPC (HTTP/2)<br/>多路复用 + Protobuf"| Triton["Triton / vLLM<br/>推理服务"]
        GW -->|"gRPC (HTTP/2)"| VectorDB["向量检索服务"]
    end
```

- **东西向（内部微服务通信）**：废弃 HTTP/1.1 RESTful，全面转 **gRPC（基于 HTTP/2）**。AI 推理场景存在高并发的流式返回（Streaming）和张量数据传递，HTTP/1.1 的队头阻塞必须靠庞大的连接池硬抗，会耗尽 [文件描述符](../../基础概念/文件描述符.md) 和端口（引发 [TIME_WAIT](TIME_WAIT.md) 风暴）。HTTP/2 多路复用只需极少量长连接就能并发传递上万请求，配合 Protobuf 二进制序列化，CPU 开销和网络延迟大幅下降。
- **南北向（面向移动端 / 边缘侧）**：在 [Nginx](LVS与Nginx.md) / Envoy 层开启 **HTTP/3 (QUIC)**。弱网环境下（丢包率 > 2%）HTTP/2 的 TCP 队头阻塞会导致所有并发请求全部卡死，体验甚至不如 HTTP/1.1。HTTP/3 的 Stream 物理独立 + 0-RTT + 连接迁移，对边缘 AI 客户端体验是跨时代提升。

---

[← 上一篇 · 长短连接与连接池](长连接与短连接.md) · [本单元目录](../../CATALOG.md#unit-04) · [下一篇 · LVS 四层转发与 Nginx 七层代理 →](LVS与Nginx.md)
