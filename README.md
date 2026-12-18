# DevOps 学习笔记

从提交第一行配置，到排查集群里一次失败的请求。这里整理了 **201 篇笔记**，按学习顺序分成 **25 个单元**。第一次来可以先做下面的 Git 实验，已有基础可以直接按任务选读。

[查看全部课程](CATALOG.md) · [文章模板与写作约定](TEMPLATE.md) · [MIT 许可证](LICENSE)

## 第一次练习 · 只提交你想发布的改动

你把 API 副本数改成了 3，随后又打开了调试日志。同事在另一条分支上把副本数改成了 4。怎样提交扩容、保留调试改动，并把两人的修改合到一起？

1. 打开[Git 日常操作与团队协作](DevOps/CICD/Git操作实战.md)。用本地两个工作目录模拟协作，检查暂存区，解决冲突，再找回一次丢失的提交。
2. 继续[Git 分支、合并与历史整理](DevOps/CICD/Git分支与合并实战.md)。复用同一组提交，比较快进、合并、变基和压缩提交后的历史。
3. 用 `git diff` 和 `git log --graph` 验证结果。试着解释为什么文件完全相同，提交历史却不同。

两篇都可以在临时目录里独立练习，无需 GitHub 账号。涉及集群、云资源或故障注入的实验，请使用隔离的测试环境。

## DevOps 主线

| 阶段 | 推荐顺序 | 验收任务 |
| --- | --- | --- |
| 01–03 · 从提交到进程 | [Git 版本控制](CATALOG.md#unit-01) → [Linux 进程与内存](CATALOG.md#unit-02) → [Linux I/O 与排障](CATALOG.md#unit-03) | 解释一次文件读取，并找到进程使用的文件描述符。 |
| 04–05 · 从网络到容器 | [网络协议与流量转发](CATALOG.md#unit-04) → [容器隔离与运行时](CATALOG.md#unit-05) | 画出一次 HTTP 请求的连接过程，解释容器如何隔离资源。 |
| 06–09 · Kubernetes | [Kubernetes 控制面与工作负载](CATALOG.md#unit-06) → [Kubernetes 调度与资源管理](CATALOG.md#unit-07) → [Kubernetes 服务与网络](CATALOG.md#unit-08) → [Kubernetes 存储与集群运维](CATALOG.md#unit-09) | 跟踪一份 Deployment，排查 Pod 无法调度或 Service 没有后端的原因。 |
| 10–12 · 生产交付 | [持续集成与交付](CATALOG.md#unit-10) → [可观测性与可靠性](CATALOG.md#unit-11) → [云基础设施与自动化](CATALOG.md#unit-12) | 设计一次灰度发布，写明告警条件、回滚步骤和自动化方式。 |

## 按方向深入

| 方向 | 从哪里开始 | 学习顺序 |
| --- | --- | --- |
| 数据与架构 | 已了解请求处理和网络超时 | [数据库与中间件](CATALOG.md#unit-13) → [分布式系统](CATALOG.md#unit-14) → [系统设计案例](CATALOG.md#unit-15) |
| Go 服务 | 已掌握 Go 基础语法 | [Go 并发与语言基础](CATALOG.md#unit-16) → [Go 服务开发与部署](CATALOG.md#unit-17) → [Go 性能与微服务](CATALOG.md#unit-18) |
| Python 服务 | 已掌握 Python 基础语法 | [Python 后端开发](CATALOG.md#unit-19) → [数据库与中间件](CATALOG.md#unit-13) |
| AI 平台 | 熟悉容器与 Kubernetes，先理解推理再选引擎 | [大模型推理原理](CATALOG.md#unit-20) → [推理服务部署与运维](CATALOG.md#unit-21) → [AI 基础设施与平台设计](CATALOG.md#unit-22) |
| AI 应用 | 能用 Python 调用模型 API | [RAG 检索与评估](CATALOG.md#unit-23) → [Agent 工具与协作](CATALOG.md#unit-24) → [Agent 执行循环](CATALOG.md#unit-25) |

## 按问题查阅

- **Pod 一直 Pending**　[Kubernetes 生产排障手册](DevOps/kubernetes/Kubernetes生产排障Runbook.md) → [kube-scheduler 与节点筛选](DevOps/kubernetes/Scheduler.md) → [PVC 与卷绑定](DevOps/kubernetes/PVC.md)
- **网关返回 502**　[Ingress 与 HTTP 入口路由](DevOps/kubernetes/Ingress.md) → [Service 与后端地址的关联](DevOps/kubernetes/Service%20与%20Endpoints.md) → [kube-proxy 的内核转发路径](DevOps/kubernetes/kube-proxy%20与内核转发.md)
- **发布后延迟上升**　[SLI、SLO 与 PromQL 查询](DevOps/可观测性/SLO与PromQL深度.md) → [OpenTelemetry 与分布式追踪](DevOps/可观测性/OpenTelemetry生产实战.md) → [Argo Rollouts 与渐进式交付](DevOps/CICD/渐进式交付.md)
- **数据库查询越来越慢**　[MySQL 慢查询与执行计划](开发/数据库与中间件/Day05-慢查询优化.md) → [MySQL 索引与 B+ 树](开发/数据库与中间件/Day01-索引与B+树.md) → [MySQL 锁与并发控制](开发/数据库与中间件/Day03-锁机制.md)
- **推理服务显存不够**　[KV Cache 容量与显存管理](AI推理/Day06-KV%20Cache与显存管理.md) → [vLLM 与 PagedAttention](AI推理/Day07-PagedAttention与vLLM.md) → [多卡推理与并行策略](AI推理/Day09-多卡推理与并行策略.md)

## 阅读与维护

文章顶部标明所属单元、课次和学习目标。长文提供可展开的章节目录，文末可以继续阅读或返回单元。文件名中的 Day 编号沿用早期路径，阅读顺序以[课程目录](CATALOG.md)为准。

新增笔记时请使用[文章模板](TEMPLATE.md)，更新目录和相邻文章的导航。示例使用虚构数据，避免提交个人资料、内部地址、密钥或真实环境日志。
