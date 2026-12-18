# Raft 选主与日志复制

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [14 分布式系统](../../CATALOG.md#unit-14) · 第 02 课

> **学习目标**　旧主节点恢复后，集群如何处理不一致的日志？

<details>
<summary>本篇目录 · 6 节</summary>

- [01 · 三种角色与 Leader 选举](#s01)
- [02 · Quorum —— 刻在骨子里的公式](#s02)
- [03 · Log Replication —— 为什么写 etcd "慢"](#s03)
- [04 · 脑裂防御 —— Quorum 的终极意义](#s04)
- [05 · 成员变更 —— 运维最危险的操作](#s05)
- [06 · Raft 与 etcd 性能调优映射](#s06)

</details>

> **思考题**　为什么 [etcd](../../DevOps/kubernetes/etcd.md) 集群节点数必须是奇数？挂掉 1 个节点还能不能写？挂掉 2 个呢？什么是 Quorum？怎么安全地扩缩容节点？

---

<a id="s01"></a>

## 01 · 三种角色与 Leader 选举

### 角色定义

| 角色 | 职责 | 数量 |
|------|------|------|
| **Leader** | **唯一**能处理写请求的节点，负责向 Follower 复制日志 | 1 个 |
| **Follower** | 被动接收 Leader 的心跳和日志，处理读请求（线性一致性读除外） | N-1 个 |
| **Candidate** | 选举期间的临时身份——想当 Leader 的"造反派" | 0~多个 |

### 心跳与选举触发

```mermaid
stateDiagram-v2
    [*] --> Follower: 节点启动
    Follower --> Candidate: 心跳超时<br/>(150~300ms 随机)
    Candidate --> Leader: 获得多数派投票
    Candidate --> Follower: 发现更高 Term 的 Leader
    Candidate --> Candidate: 选举超时，重新发起<br/>(Term + 1)
    Leader --> Follower: 发现更高 Term
```

| 机制 | 说明 |
|------|------|
| **心跳（Heartbeat）** | Leader 持续给所有 Follower 发心跳——"我还活着，别造反" |
| **选举超时** | Follower 在 **150~300ms 随机超时**内没收到心跳 → 变成 Candidate |
| **任期（Term）** | 全局递增的逻辑时钟。每次选举 Term+1，低 Term 的 Leader 自动退位 |
| **随机超时** | 防止所有 Follower 同时发起选举导致选票分裂（Split Vote） |

### 选举全过程

```mermaid
sequenceDiagram
    participant A as Node A (Follower)
    participant B as Node B (Follower)
    participant C as Node C (Follower)

    Note over A,C: Leader 宕机，所有 Follower 开始倒计时

    Note over A: 超时最短（随机 180ms）<br/>率先变成 Candidate
    A ->> A: Term 1 → Term 2<br/>先投自己一票

    A ->> B: RequestVote(Term=2)
    A ->> C: RequestVote(Term=2)

    B -->> A: 投票 ✅ (我的 Term < 2，且未投过)
    C -->> A: 投票 ✅

    Note over A: 收到 3 票（含自己）≥ Quorum(2)<br/>当选 Leader 🎉
    A ->> B: 心跳 AppendEntries
    A ->> C: 心跳 AppendEntries
```

> **运维关联**：如果 etcd 宿主机 CPU 飙高或网络抖动，Follower 收不到心跳，就会频繁触发选举。选举期间**整个集群不可写**——这就是为什么 [etcd 必须独占机器 + SSD + 低延迟网络](../../DevOps/kubernetes/生产运维与集群规划.md)。

---

<a id="s02"></a>

## 02 · Quorum —— 刻在骨子里的公式

$$Quorum = \lfloor N/2 \rfloor + 1$$

**任何决定**——选新 Leader、提交一条写入——都必须得到 **半数以上** 节点同意。

### 为什么节点必须是奇数？

| 节点数 N | Quorum | 容忍故障数 | 分析 |
|----------|--------|-----------|------|
| **3** | 2 | **1** | 挂 1 台，剩 2 台 ≥ Quorum ✅ |
| **4** | 3 | **1** | 挂 1 台剩 3 ≥ 3 ✅；挂 2 台剩 2 < 3 ❌ |
| **5** | 3 | **2** | 挂 2 台，剩 3 台 ≥ Quorum ✅ |
| **6** | 4 | **2** | 挂 2 台剩 4 ≥ 4 ✅；挂 3 台剩 3 < 4 ❌ |
| **7** | 4 | **3** | 挂 3 台，剩 4 台 ≥ Quorum ✅ |

> **关键发现**：**4 台和 3 台容灾能力一样（都只容忍 1 台故障），6 台和 5 台也一样（都容忍 2 台）。** 多花钱加了 1 台机器，容灾能力没有任何提升，反而增加了网络通信开销和写入延迟（需要更多节点 ACK）。所以 etcd 永远只部署 **3、5、7 台**。

### 生产选型

| 规模 | 推荐节点数 | 理由 |
|------|-----------|------|
| 中小集群（< 500 Node） | **3** | 容忍 1 台故障，写入延迟最低 |
| 大型集群（500~5000 Node） | **5** | 容忍 2 台故障，维护窗口更宽裕 |
| 超大集群 / 跨机房 | **7**（极少用） | 容忍 3 台，但写入延迟显著增大 |

---

<a id="s03"></a>

## 03 · Log Replication —— 为什么写 etcd "慢"

### 写入全链路

```mermaid
sequenceDiagram
    participant CLI as kubectl apply
    participant API as APIServer
    participant L as etcd Leader
    participant F1 as etcd Follower-1
    participant F2 as etcd Follower-2

    CLI ->> API: 1. POST Deployment YAML
    API ->> L: 2. 写请求转发给 Leader

    L ->> L: 3. 写入本地 WAL 日志<br/>(fsync 刷盘)
    par 并行复制
        L ->> F1: 4a. AppendEntries(日志条目)
        L ->> F2: 4b. AppendEntries(日志条目)
    end

    F1 ->> F1: 5a. 写入本地 WAL (fsync)
    F1 -->> L: 6a. ACK ✅

    F2 ->> F2: 5b. 写入本地 WAL (fsync)
    F2 -->> L: 6b. ACK ✅

    Note over L: 收到 2 个 ACK + 自己 = 3<br/>≥ Quorum(2)，标记 Commit

    L -->> API: 7. 写入成功 ✅
    API -->> CLI: 8. 200 OK
```

| 步骤 | 耗时关键 | 运维映射 |
|------|---------|---------|
| WAL fsync（步骤 3/5） | **磁盘 IO 是最大瓶颈** | etcd 必须本地 NVMe SSD。HDD / 网络存储（Ceph）→ API 卡死 |
| AppendEntries 网络传输（步骤 4） | 网络延迟 | etcd 节点间延迟必须 < 1ms（同机房） |
| 等待 Quorum ACK | 取决于最慢的那个 Quorum 成员 | 5 节点集群需等第 3 快的节点响应 |

> **DevOps 排障口诀**：etcd 写入慢 → 先查 `etcd_disk_wal_fsync_duration_seconds`（Prometheus 指标），健康值 < 10ms。超过说明磁盘 IO 有问题。再查 `etcd_network_peer_round_trip_time_seconds`，节点间 RTT 应 < 1ms。

---

<a id="s04"></a>

## 04 · 脑裂防御 —— Quorum 的终极意义

```mermaid
graph TB
    subgraph LEFT ["左侧分区（1 个节点）"]
        A["Node A<br/>(老 Leader)"]
    end

    subgraph RIGHT ["右侧分区（2 个节点）"]
        B["Node B"]
        C["Node C"]
    end

    A -.->|"❌ 网络断开"| B
    A -.->|"❌ 网络断开"| C
    B <-->|"正常通信"| C

    style LEFT fill:#fadbd8,stroke:#e74c3c
    style RIGHT fill:#d5f5e3,stroke:#27ae60
```

3 节点 etcd 被网络切成两半：左边 1 个老 Leader，右边 2 个 Follower。

| 分区 | 发生了什么 | 能写吗？ |
|------|-----------|---------|
| **左侧（1 节点）** | 老 Leader 写入数据，发给 Follower 要 ACK——但只有自己 1 票，永远凑不够 Quorum(2) | **不能写** ❌ 数据不会被 Commit |
| **右侧（2 节点）** | B 和 C 收不到心跳 → 选举 → 新 Leader 产生（2 票 ≥ Quorum） | **能写** ✅ |

> **这就是 [CP](CAP与BASE.md) 的底层实现**：分区发生时，少数派自动失去写入能力，**从物理上杜绝了脑裂**——不可能出现两个 Leader 同时 Commit 矛盾数据的情况。这也是 etcd 能用来做[分布式锁 / Leader Election](分布式锁.md) 的根本保障。

网络恢复后，老 Leader 发现对面有更高 Term 的新 Leader → 自动退位为 Follower → 丢弃未 Commit 的日志 → 从新 Leader 同步数据。

---

<a id="s05"></a>

## 05 · 成员变更 —— 运维最危险的操作

### 为什么不能直接加节点？

假设 3 节点集群（存活 2 节点），直接强行加入 1 个新节点：

```
集群总数：3 → 4    Quorum：2 → 3
```

新节点还没同步好数据，网络不稳。2 个老节点 + 1 个不稳定的新节点 → 很可能凑不够 3 票 → **整个集群 Crash**。

### 安全操作 SOP：先删后加

```mermaid
sequenceDiagram
    participant OPS as SRE 运维
    participant ETCD as etcd 集群 (A, B, C-dead)

    Note over ETCD: 现状：3 节点，C 物理机烧毁<br/>存活 A+B，Quorum=2 ✅

    OPS ->> ETCD: ① etcdctl member remove C<br/>(将 C 从集群元数据中剔除)
    Note over ETCD: 集群规模：3→2，Quorum=2

    OPS ->> OPS: ② 新机器 D：清空数据目录<br/>确保绝对干净

    OPS ->> ETCD: ③ etcdctl member add D<br/>(声明 D 的 IP 加入集群)
    Note over ETCD: 集群规模：2→3，Quorum=2

    OPS ->> OPS: ④ 启动 D 上的 etcd 进程<br/>(--initial-cluster-state=existing)
    Note over ETCD: D 作为 Follower 加入<br/>自动向 Leader 请求日志同步

    Note over ETCD: 同步完成后：3 节点高可用恢复 ✅
```

```bash
# 实际命令
# ① 剔除死节点
etcdctl member list                              # 找到 C 的 member ID
etcdctl member remove <C-member-id>

# ② 清理新机器
rm -rf /var/lib/etcd/*

# ③ 声明新节点
etcdctl member add node-d \
  --peer-urls=https://10.0.0.4:2380

# ④ 启动新节点（注意 initial-cluster-state=existing）
etcd \
  --name=node-d \
  --data-dir=/var/lib/etcd \
  --initial-cluster="node-a=https://10.0.0.1:2380,node-b=https://10.0.0.2:2380,node-d=https://10.0.0.4:2380" \
  --initial-cluster-state=existing \
  --listen-peer-urls=https://10.0.0.4:2380 \
  --listen-client-urls=https://10.0.0.4:2379
```

### 扩缩容黄金法则

| 法则 | 说明 |
|------|------|
| **先删后加** | 缩容时先 `member remove`，再停进程。扩容时先 `member add` 声明，再启动 |
| **一次只变一个节点** | 一次加/删多个节点可能导致 Quorum 瞬间断裂 |
| **确认同步完成** | 新节点加入后，等 `etcdctl endpoint status` 显示 DB 大小与其他节点一致 |
| **维护前先备份** | `etcdctl snapshot save` → 存到集群外部（[备份铁律](../../DevOps/kubernetes/生产运维与集群规划.md)） |

---

<a id="s06"></a>

## 06 · Raft 与 etcd 性能调优映射

| Raft 机制 | etcd 参数 | 生产建议 |
|-----------|----------|---------|
| 心跳间隔 | `--heartbeat-interval` | 默认 100ms，同机房不要改 |
| 选举超时 | `--election-timeout` | 默认 1000ms，跨机房可调大（但不推荐跨机房部署） |
| WAL 刷盘 | 磁盘类型 | **NVMe SSD 是硬性要求**，`wal_fsync_duration` < 10ms |
| 快照间隔 | `--snapshot-count` | 默认 100000 条日志触发一次快照，大集群可调小加速恢复 |
| 最大请求体 | `--max-request-bytes` | 默认 1.5MB，存大 ConfigMap 时可能需要调大 |
| DB 大小上限 | `--quota-backend-bytes` | 默认 2GB，千节点集群调至 8GB（[生产运维与集群规划](../../DevOps/kubernetes/生产运维与集群规划.md)） |

---

[← 上一篇 · CAP 与 BASE 一致性模型](CAP与BASE.md) · [本单元目录](../../CATALOG.md#unit-14) · [下一篇 · 接口幂等性与安全重试 →](幂等性.md)
