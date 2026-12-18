# sendfile 与文件传输

[首页](../README.md) / [课程目录](../CATALOG.md) / [03 Linux I/O 与排障](../CATALOG.md#unit-03) · 第 07 课

> **学习目标**　用 sendfile 发送文件时，哪些拷贝可以省掉？

## 01 · 本质：让数据在内核态“内循环”

`sendfile` 是 Linux 提供的一个专门用于数据传输的系统调用（[syscall](syscall.md)）。
它的设计初衷就是为了解决传统 `read` + `write` 模型中，数据需要反复在[用户态内核态](../DevOps/操作系统/用户态内核态.md)之间搬运的性能痛点。

## 02 · 工作原理

当你调用 `sendfile(out_fd, in_fd, offset, count)` 时：
1. 应用程序向内核发起单次系统调用。
2. 内核指令 [DMA](DMA.md) 将数据从磁盘（`in_fd`）读取到内核态的 Page Cache。
3. 内核直接将数据从 Page Cache 传递到目标 Socket 缓冲区（`out_fd`）。
4. [DMA](DMA.md) 将数据从 Socket 缓冲区发送到网卡。

## 03 · 与传统方式的区别

- **传统方式**：数据需要通过 CPU 被复制到用户态，然后再复制回内核态（经历 4 次拷贝，4 次上下文切换）。
- **sendfile**：数据完全不经过用户态，直接在内核空间流转（2 次 DMA 拷贝，1 次/0 次 CPU 拷贝，2 次上下文切换）。

## 04 · 生产场景

- **Nginx**：`sendfile on;` 是 Nginx 处理静态文件的标配优化。
- **Kafka**：消费者拉取消息时，Kafka 底层（在 Java 中是 `FileChannel.transferTo()`）正是利用 `sendfile` 直接将日志文件发送到网卡，成就了其高吞吐神话。

---

[← 上一篇 · 零拷贝与内核数据路径](零拷贝.md) · [本单元目录](../CATALOG.md#unit-03) · [下一篇 · eBPF 与内核可观测性 →](../DevOps/操作系统/eBPF.md)
