# Helm Chart 与应用安装

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [09 Kubernetes 存储与集群运维](../../CATALOG.md#unit-09) · 第 05 课

> **学习目标**　模板和 values 如何生成最终提交的资源清单？

<details>
<summary>本篇目录 · 5 节</summary>

- [01 · 本质：Kubernetes 的包管理器与交付引擎](#s01)
- [02 · 核心概念](#s02)
- [03 · 架构特性（Helm 3）](#s03)
- [04 · 与 Kustomize 的选型](#s04)
- [05 · 关键认知](#s05)

</details>

<a id="s01"></a>

## 01 · 本质：Kubernetes 的包管理器与交付引擎

Helm 将一组关联的 K8s 资源（Deployment + Service + Ingress + ConfigMap + ...）打包成一个可参数化、可版本化、可复用的 **Chart**，用一条命令完成部署、升级、回滚。

<a id="s02"></a>

## 02 · 核心概念

| 概念 | 说明 |
|------|------|
| **Chart** | 安装包——K8s 资源模板 + 默认配置（类比 `.deb`） |
| **values.yaml** | 可覆盖的配置变量（镜像版本、副本数、资源限制） |
| **Release** | Chart 的一次安装实例（同一 Chart 可装多次） |
| **Repository** | Chart 仓库（OCI Registry / HTTP 仓库） |

<a id="s03"></a>

## 03 · 架构特性（Helm 3）

- **纯客户端**：Helm 3 去掉了 Helm 2 的 Tiller（集群内 Pod），直接用 kubeconfig 身份调 [APIServer](Kube-apiserver.md)，权限交给 [RBAC](安全与可观测性.md)
- **Release 存 Secret**：类型 `helm.sh/release.v1`，存在 Release 所在 Namespace，是回滚的数据基础
- **三路合并升级**：对比 live 状态 / old Chart / new Chart，不会覆盖手动修改

<a id="s04"></a>

## 04 · 与 Kustomize 的选型

| Helm | Kustomize |
|------|-----------|
| **模板化**（Go template），参数化能力极强 | **补丁化**（overlay patch），纯 YAML |
| 适合对外分发、复杂参数化 | 适合团队内部多环境微调 |
| 庞大的社区 Chart 生态 | kubectl 原生集成 `apply -k` |

两者可配合：Helm 渲染基础 YAML（`helm template`），Kustomize 叠加环境差异。

<a id="s05"></a>

## 05 · 关键认知

- `helm install` 底层 = 模板渲染 → 资源排序 → 调用 APIServer → 存 Release Secret
- Hook 机制（`pre-upgrade`）可插入数据库 Migration Job
- GitOps 场景下 ArgoCD 直接用 Helm 做模板引擎，`git revert` 即回滚

详见 [扩展模式与配置管理](扩展模式与配置管理.md)。

---

[← 上一篇 · CSI 与存储驱动](CSI.md) · [本单元目录](../../CATALOG.md#unit-09) · [下一篇 · Helm、配置管理与扩展模式 →](扩展模式与配置管理.md)
