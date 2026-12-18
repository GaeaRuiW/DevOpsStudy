# 阻塞 I/O、非阻塞 I/O 与 epoll

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [03 Linux I/O 与排障](../../CATALOG.md#unit-03) · 第 02 课

> **学习目标**　连接数增大时，epoll 能省掉哪些遍历工作？

## 01 · Linux 的五种 I/O 模型

在 Linux 中，I/O 模型严谨地分为五类。在工程实践中，我们最常打交道的是前三种和第五种。

1. **阻塞 IO (Blocking I/O - BIO)**
2. **非阻塞 IO (Non-blocking I/O - NIO)**
3. **I/O 多路复用 (I/O Multiplexing)**（`select` / `poll` / `epoll`）
4. **信号驱动 IO (Signal-driven I/O - SIGIO)**
5. **异步 IO (Asynchronous I/O - AIO / io_uring)**

---

## 02 · BIO vs NIO：从挂起到轮询

### 阻塞 IO (BIO)

- **机制**：线程调用 `read()` 时，如果内核缓冲区没有数据准备好，**线程会被直接挂起（休眠）**，直到数据到达才被唤醒返回。
- **痛点**：一个连接就需要霸占一个线程。在海量并发（如 C10K）下，光是创建成千上万个线程所吃掉的[虚拟内存空间](../../基础概念/虚拟内存空间.md)（每个线程默认 1MB~8MB [栈](../../基础概念/栈.md)）和频繁上下文切换的代价，就能让系统直接崩溃。

### 非阻塞 IO (NIO)

- **机制**：线程调用 `read()` 时，如果数据没准备好，内核绝不挂起线程，而是**立刻返回一个错误码（`EAGAIN` 或 `EWOULDBLOCK`）**。
- **痛点**：程序必须通过一个 `while(true)` 循环不断去问内核（用户态**忙轮询**）。这避免了线程阻塞，但会疯狂消耗 CPU 空转算力。

**结论**：NIO = Non-blocking Socket + 用户态忙轮询。

---

## 03 · I/O 多路复用 (Multiplexing)

> **核心思想**：找一个“大堂经理（内核）”，让**一个线程同时监听成百上千个 Socket**。只有当某个 Socket 真的有数据了，再通知业务线程去处理。

### select / poll 的悲剧（O(N) 复杂度）

- **`select`**：每次调用，都需要把你想监听的所有 [文件描述符](../../基础概念/文件描述符.md) (FD) 集合从用户态拷贝到内核态。内核遍历所有 FD 检查谁有数据。**致命限制**：它使用了 `fd_set` bitmap，默认写死了最多只能监听 **1024** 个 FD。
- **`poll`**：用链表突破了 1024 的硬限制，但**依然没有解决根本痛点**：每次都要把海量 FD 从用户态拷给内核，内核每次都要**从头到尾遍历（O(N)）**。随着连接数飙升，性能呈线性雪崩。

### epoll 的神之操作（O(1) 复杂度，Linux 专属）

`epoll` 是当今高并发架构（Nginx, Redis, Go/FastAPI）的底层基石，它通过三个核心机制彻底干掉了 `select` 的痛点：

```mermaid
graph TD
    subgraph UserSpace [用户空间 User Space]
        App[应用程序 / 事件循环 Event Loop]
    end

    subgraph KernelSpace [内核空间 Kernel Space - epoll 实例]
        direction TB
        RBTree[Interest List <br/>红黑树]
        ReadyList[Ready List <br/>双向链表]

        RBTree -.发生网络事件.-> ReadyList
    end

    App -->|1. epoll_ctl: 添加/删除监听的 fd| RBTree
    App -->|2. epoll_wait: 阻塞等待就绪 fd| ReadyList
```

1. **红黑树（Interest List）**：通过 `epoll_ctl` 注册你想监听的 FD。内核用红黑树维护，增删改的时间复杂度是 O(log N)。不需要每次调用时重复传入所有 FD。
2. **就绪队列（Ready List）**：内核采用**事件驱动**，网卡一旦收到数据触发中断，内核会把对应的 FD 挑出来，直接丢进一个双向链表中。
3. **极速获取**：当你调用 `epoll_wait` 时，内核**不需要遍历**，而是直接把你准备好的那个链表（Ready List）里的 FD 返回给你，**时间复杂度近乎 O(1)**。

*(注意：更严谨的说法是，epoll 避免了遍历所有 FD，只需遍历有事件的 FD。)*

---

[← 上一篇 · 文件描述符与资源上限](../../基础概念/文件描述符.md) · [本单元目录](../../CATALOG.md#unit-03) · [下一篇 · Page Cache 与文件读写 →](../../基础概念/Page%20Cache.md)
