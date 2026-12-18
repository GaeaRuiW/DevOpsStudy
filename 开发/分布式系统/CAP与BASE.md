# CAP 与 BASE 一致性模型

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [14 分布式系统](../../CATALOG.md#unit-14) · 第 01 课

> **学习目标**　网络分区期间，系统如何取舍一致性与可用性？

<details>
<summary>本篇目录 · 6 节</summary>

- [01 · CAP 定理 —— 分布式系统的不可能三角](#s01)
- [02 · 极其残酷的真相：P 是没得选的](#s02)
- [03 · CP 典型代表 —— etcd / Zookeeper](#s03)
- [04 · AP 典型代表 —— Eureka / Nacos / Redis](#s04)
- [05 · BASE 理论 —— AP 阵营的工程哲学](#s05)
- [06 · CAP 选型决策框架](#s06)

</details>

<a id="s01"></a>

## 01 · CAP 定理 —— 分布式系统的不可能三角

假设你有北京和上海两个机房（两台机器），里面存着同一个变量 `X=1`。

| 字母 | 全称 | 白话定义 |
|------|------|---------|
| **C** | Consistency（强一致性） | 北京把 `X` 改成 `2`，你立刻去上海查，**必须也查到 `2`**。多台机器对外看起来像一台 |
| **A** | Availability（可用性） | 只要机器没死，用户的任何请求**必须在合理时间内给个回复**——哪怕给的是旧数据，也不准卡着不回 |
| **P** | Partition Tolerance（分区容错） | 北京和上海之间的网线被挖断了（网络分区），两台机器**依然得继续工作**，不能双双自杀 |

### CAP 不可能三角

```mermaid
graph TB
    C["C 强一致性"] --- CA_LINE["CA<br/>❌ 分布式里是伪命题<br/>（单机数据库才行）"]
    CA_LINE --- A["A 可用性"]
    C --- CP_LINE["CP 死保一致<br/>拒绝服务"]
    CP_LINE --- P["P 分区容错"]
    A --- AP_LINE["AP 将错就错<br/>最终一致"]
    AP_LINE --- P

    style CA_LINE fill:#fadbd8,stroke:#e74c3c
    style CP_LINE fill:#d6eaf8,stroke:#2980b9
    style AP_LINE fill:#d5f5e3,stroke:#27ae60
```

---

<a id="s02"></a>

## 02 · 极其残酷的真相：P 是没得选的

很多人以为 CAP 是在 CA、CP、AP 里随便挑。**大错特错。**

在真实的物理世界里，网线被挖断、交换机宕机、跨机房延迟飙升——**网络分区（P）是客观物理规律**，你必须接受。

> **所以你真正在做的，是当 P 发生时，在 C 和 A 之间做极其痛苦的抉择。**

### 选 CP：保一致性，牺牲可用性

网断了，北京改了 `X=2` 传不到上海。用户去查上海的 `X`：

```
上海节点："对不起，我连不上北京，不知道最新数据是啥，我拒绝回答。"
→ 返回 503 / 阻塞 / 超时
→ 牺牲了可用性（A），死保了一致性（C）
```

### 选 AP：保可用性，牺牲强一致性

```
上海节点："虽然我连不上北京，但手里还有旧数据 X=1，你先凑合看。"
→ 返回 200 + 旧数据
→ 牺牲了强一致性（C），保住了可用性（A）
```

---

<a id="s03"></a>

## 03 · CP 典型代表 —— etcd / Zookeeper

### 为什么 etcd 必须是 CP？

```mermaid
sequenceDiagram
    participant A as etcd 节点 A (Leader)
    participant B as etcd 节点 B
    participant C as etcd 节点 C

    Note over A,C: 正常状态：Raft 写入需多数派确认

    rect rgb(255, 230, 230)
        Note over A,C: 网络分区！A 和 B/C 断开
        A ->> A: 我还是 Leader？<br/>但写入无法获得多数派确认
        A --x A: 拒绝所有写入 ❌<br/>(牺牲 A，保 C)
        B ->> C: 重新选举新 Leader
        B ->> B: 新 Leader 继续服务<br/>(但只有 B+C 的 Quorum)
    end
```

**假设 etcd 选了 AP 会怎样？**

想象 K8s 的 [etcd 集群](../../DevOps/kubernetes/Kube-APIServer%20与%20etcd.md)发生网络分区：
- 节点 A 以为 Pod 死光了，[Controller-Manager](../../DevOps/kubernetes/Kube-controller-manager.md) 开始疯狂新建 Pod
- 节点 B 以为 Pod 还活着，继续往里打流量
- 整个集群**精神分裂（脑裂）**——调度混乱、资源冲突、数据不一致

所以 [etcd](../../DevOps/kubernetes/etcd.md) 用 Raft 协议强制要求：**写入必须被多数节点确认**。一旦凑不够半数以上节点，宁可全集群停止写入（不可用），也绝对不允许写出矛盾的数据。

| CP 系统 | Raft/ZAB 协议 | 写入条件 | 分区时行为 |
|---------|--------------|---------|-----------|
| **[etcd](../../DevOps/kubernetes/etcd.md)** | [Raft](Raft.md) | 多数派 ACK | 少数派节点**拒绝写入** |
| **Zookeeper** | ZAB | 多数派 ACK | 同上 |
| **Consul（默认）** | [Raft](Raft.md) | 多数派 ACK | 同上 |

---

<a id="s04"></a>

## 04 · AP 典型代表 —— Eureka / Nacos / Redis

### 为什么微服务注册中心偏爱 AP？

场景：你的 AI 业务网关需要拉取后端推理节点 IP（服务发现）。网络抖动了：

| 如果选 CP | 如果选 AP |
|----------|----------|
| 网关报错："找不到服务"→ 用户界面**白屏** | 网关使用 5 分钟前缓存的旧 IP 列表去试 |
| 一个推理节点都调不了 | 大不了个别请求失败再重试 |
| **不可接受** | **业务可以容忍** |

> **核心判断标准**：你的业务能容忍短暂的数据不一致吗？如果能，选 AP + 最终一致性。

| AP 系统 | 分区时行为 | 一致性模型 |
|---------|-----------|-----------|
| **Eureka** | 每个节点独立提供服务发现，不需要 Leader | 最终一致（Peer-to-Peer 异步复制） |
| **Nacos（AP 模式）** | Distro 协议，节点间异步同步 | 最终一致 |
| **Redis（主从）** | 主节点异步复制到从节点 | 最终一致（异步复制可能丢数据） |
| **Cassandra** | 每个节点可独立读写 | 可调一致性（ONE / QUORUM / ALL） |

---

<a id="s05"></a>

## 05 · BASE 理论 —— AP 阵营的工程哲学

BASE 是对 AP 选型的系统化工程实践，是 CAP 中选了 A 之后的**落地方法论**：

| 缩写 | 全称 | 含义 | 实战举例 |
|------|------|------|---------|
| **BA** | Basically Available（基本可用） | 大促/故障时**允许降级**，保核心链路不死 | 秒杀排队页面、推理服务[限流](限流算法.md)返回"稍后重试"、[熔断降级](熔断与降级.md)兜底 |
| **S** | Soft State（软状态） | 允许多节点数据在一段时间内**不一致** | 注册中心节点 A 和 B 的服务列表暂时不同步 |
| **E** | Eventual Consistency（最终一致性） | 网线修好后，数据**最终会同步成一样** | Eureka 的 Peer-to-Peer 复制最终追平 |

```mermaid
graph LR
    ACID["ACID<br/>(强一致性)<br/>传统数据库"] -->|"分布式场景<br/>性能/可用性不够"| CAP["CAP 定理<br/>选 AP"]
    CAP -->|"工程落地"| BASE["BASE<br/>基本可用 + 软状态<br/>+ 最终一致性"]

    style ACID fill:#d6eaf8,stroke:#2980b9
    style BASE fill:#d5f5e3,stroke:#27ae60
```

### 最终一致性的常见实现手段

| 手段 | 原理 | 代表 |
|------|------|------|
| **异步复制** | 主节点写入成功后异步推送到从节点 | Redis 主从、MySQL 异步复制 |
| **Gossip 协议** | 节点间随机交换状态信息，最终全网收敛 | Cassandra、Consul Serf |
| **反熵（Anti-Entropy）** | 定期比对哈希树（Merkle Tree），修复不一致 | DynamoDB、Cassandra |
| **Read Repair** | 读操作时发现数据不一致，顺手修复 | Cassandra |
| **消息队列补偿** | 通过 MQ 异步发送变更事件，消费端最终追平 | 电商下单→扣库存→发物流 |

---

<a id="s06"></a>

## 06 · CAP 选型决策框架

不要死记 CP/AP，而是**从业务需求倒推**：

```mermaid
graph TB
    Q1{"数据不一致会导致<br/>系统性灾难吗？"}
    Q1 -->|"是（脑裂=灾难）"| CP["选 CP<br/>etcd / Zookeeper / Consul"]
    Q1 -->|"否（可容忍短暂不一致）"| Q2{"对延迟敏感吗？<br/>并发量大吗？"}
    Q2 -->|"是"| AP["选 AP + BASE<br/>Eureka / Nacos / Redis"]
    Q2 -->|"不太敏感"| CP2["也可以选 CP<br/>但用读副本分流"]

    style CP fill:#d6eaf8,stroke:#2980b9
    style AP fill:#d5f5e3,stroke:#27ae60
```

| 场景 | 选型 | 理由 |
|------|------|------|
| K8s 集群状态存储（[etcd](../../DevOps/kubernetes/etcd.md)） | **CP** | 编排系统脑裂 = 集群瘫痪 |
| 分布式锁（Redis RedLock / etcd） | **CP** | 锁不一致 = 超卖、重复扣款 |
| 微服务注册中心 | **AP** | 旧 IP 列表能用，白屏不能忍 |
| [配置中心](../../DevOps/系统设计/分布式配置中心.md)（Apollo/Nacos） | **AP** | 旧配置能用，启动失败不能忍 |
| CDN / 缓存层 | **AP** | 旧数据 > 无数据 |
| 金融转账 / 库存扣减 | **CP** | 钱和库存不能乱 |
| AI 推理路由（服务发现） | **AP** | 宁可打到旧节点（重试），不能无节点可打 |

---

[← 上一篇 · PostgreSQL 与 MySQL 选型](../数据库与中间件/Day12-PostgreSQL与MySQL对比.md) · [本单元目录](../../CATALOG.md#unit-14) · [下一篇 · Raft 选主与日志复制 →](Raft.md)
