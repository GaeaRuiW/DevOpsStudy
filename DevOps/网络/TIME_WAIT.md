# TCP 连接关闭与 TIME_WAIT

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [04 网络协议与流量转发](../../CATALOG.md#unit-04) · 第 03 课

> **学习目标**　谁会进入 TIME_WAIT，等待期间要防止什么问题？

## 01 · 核心概念解析

### 为什么偏偏是"三次"握手？（防止历史连接捣乱）

```mermaid
sequenceDiagram
    participant C as 客户端 (Client)
    participant S as 服务器 (Server)

    Note over C: 状态: CLOSED
    Note over S: 状态: LISTEN

    C->>S: ① SYN=1, seq=x
    Note over C: 状态: SYN_SENT

    S->>C: ② SYN=1, ACK=1, seq=y, ack=x+1
    Note over S: 状态: SYN_RCVD

    C->>S: ③ ACK=1, seq=x+1, ack=y+1
    Note over C: 状态: ESTABLISHED
    Note over S: 状态: ESTABLISHED

    Note over C,S: 连接建立完成，双方开始传输数据
```

- **初级回答**：为了确认双方都能收发消息。
- **架构师回答**：[TCP](tcp.md) 是可靠传输，核心是同步双方的**序列号（Sequence Number，简称 SYN）**。
  如果只有两次：客户端发了 `SYN_1`（因为网络拥堵卡在半路了），客户端超时后又发了 `SYN_2`。服务器收到了 `SYN_2`，建立连接，聊完天关闭了。这时候，那个迷路的 `SYN_1` 突然到了服务器！如果只有两次握手，服务器会傻傻地为这个"历史过期连接"分配内存和端口，这就是极大的资源浪费。
  有了第三次：服务器收到过期的 `SYN_1`，回复 ACK。客户端一看："不对啊，我没要建立这个连接"，直接发一个 RST 报文把服务器的错误连接重置掉。

### 为什么挥手要"四次"？（全双工与半关闭）

TCP 是**全双工**的（双向车道，两边能同时发车）。

```mermaid
sequenceDiagram
    participant C as 客户端 (主动关闭方)
    participant S as 服务器 (被动关闭方)

    Note over C,S: 双方正在通信 (ESTABLISHED)

    C->>S: ① FIN=1, seq=u
    Note over C: 状态: FIN_WAIT_1
    Note right of C: "我发完了，我要关了"

    S->>C: ② ACK=1, seq=v, ack=u+1
    Note over S: 状态: CLOSE_WAIT
    Note over C: 状态: FIN_WAIT_2
    Note right of S: "收到。但我可能还有数据没发完"

    Note over S: 服务器继续发送剩余数据...

    S->>C: ③ FIN=1, ACK=1, seq=w, ack=u+1
    Note over S: 状态: LAST_ACK
    Note right of S: "我也发完了，关吧"

    C->>S: ④ ACK=1, seq=u+1, ack=w+1
    Note over C: 状态: TIME_WAIT
    Note over S: 状态: CLOSED

    Note over C: 等待 2MSL (约60秒)...
    Note over C: 状态: CLOSED
```

- 客户端说："我发完了（FIN），我要关了。" -> 服务器回："收到（ACK）。" 此时，客户端到服务器的单行道关闭了（**半关闭状态**）。
- 但是！**服务器可能还有数据没发完！** 所以服务器可以继续给客户端发数据。
- 等服务器也发完了，服务器再说："我也发完了（FIN）。" -> 客户端回："收到（ACK）。" 彻底断开。

> **一句话总结**：握手可以三次是因为服务器的 SYN+ACK 能合并为一步；挥手必须四次是因为被动关闭方在 ACK 之后可能还有数据要发，FIN 和 ACK 不能合并。

### 终极大 Boss：TIME_WAIT 状态

- **谁会进入 TIME_WAIT？** 记住一个铁律：**谁主动发起关闭（发第一个 FIN），谁最后就会进入 TIME_WAIT**。
- **它要等多久？** 2MSL（Maximum Segment Lifetime，报文最大生存时间的 2 倍，Linux 中通常是 **60 秒**）。
- **为什么非要等这 60 秒？（两大神圣使命）**：
  1. **兜底最后一个 ACK**：如果客户端发的最后一个 ACK 丢了，服务器没收到，服务器会重发 FIN。如果客户端不等这 60 秒直接跑路（端口释放），服务器的 FIN 就会收到一个 RST 报错。
  2. **让网络里的"老旧流浪报文"死透**：等 2MSL，确保这个连接里产生的所有报文都在网络里消亡了。否则，如果你立刻用相同的端口连上同一个服务器，网络里突然飘来上一个连接的延迟报文，数据就全乱套了！

### 生产灾难：高并发下的 TIME_WAIT 爆炸

**场景**：Nginx 网关把用户的请求转发给后端的 vLLM 推理服务。如果 Nginx 每次都和后端建立短连接（发完就关），那么 Nginx 作为"主动关闭方"，会产生海量的 TIME_WAIT。
**后果**：Linux 默认对外发起的本地端口范围有限（比如 `32768 - 61000`，不到 3 万个）。如果有 3 万个端口全部卡在 TIME_WAIT 等待 60 秒，你的 Nginx 将再也无法建立任何新连接，直接宕机报错——**端口耗尽**（`Address already in use`），同时大量 TIME_WAIT 也会耗尽 [文件描述符](../../基础概念/文件描述符.md)！

## 02 · 解决方案：三维度治理

### 第一，系统内核参数调优（治标）

修改 Linux 的 `sysctl.conf`：
- **`net.ipv4.tcp_tw_reuse = 1`**（最关键）：允许在安全的情况下，复用处于 TIME_WAIT 状态的端口用于新的外出连接。
- 适当缩小 `tcp_max_tw_buckets` 的限制，防止 TIME_WAIT 占用过多内核内存。
- **坚决不能开 `tcp_tw_recycle`**，在 NAT 网络下会引发大规模丢包，Linux 4.12 已经把它删了。

### 第二，应用架构改造（治本）

TIME_WAIT 多的核心是"[短连接](长连接与短连接.md)"。对于网关到后端大模型推理服务（如 vLLM/Triton）的内部 RPC 或 HTTP 调用，在网关层（如 [Nginx](LVS与Nginx.md) 或 Go 写的 API 网关）**强制开启 Keep-Alive 连接池**。将短连接改造为[长连接](长连接与短连接.md)复用，彻底消灭频繁建连和主动断连的动作。

### 第三，资源隔离（结合 K8s 底座）

在 K8s 环境下，大量 TIME_WAIT 会占用宿主机资源。如果是外部恶意的短连接攻击（DDoS），在更外层的 Load Balancer 或利用 K8s 的 Network Policy 进行限流，确保核心的 AI 算力节点网络协议栈的纯净与稳定。

---

[← 上一篇 · UDP 数据报与传输语义](udp.md) · [本单元目录](../../CATALOG.md#unit-04) · [下一篇 · TCP 滑动窗口与拥塞控制 →](滑动窗口与拥塞控制.md)
