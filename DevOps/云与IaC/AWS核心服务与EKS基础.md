# AWS 网络、身份管理与 EKS

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [12 云基础设施与自动化](../../CATALOG.md#unit-12) · 第 02 课

> **学习目标**　从网络路由和身份权限两条路径排查集群访问问题。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · VPC 基础：云上的私有网络边界](#s02)
- [03 · VPC 高级网络 —— Peering / TGW / Endpoint / 混合云](#s03)
- [04 · Security Group vs NACL（扩展）](#s04)
- [05 · IAM 纵深 —— Policy / SCP / AssumeRole / OIDC](#s05)
- [06 · IRSA 与 EKS Pod Identity —— Pod 级最小权限](#s06)
- [07 · S3 对象存储与 ALB/NLB 选型](#s07)
- [08 · EKS 架构与生产运维](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Terraform与IaC工程化](Terraform与IaC工程化.md) · [安全治理与合规](../CICD/安全治理与合规.md) · [成本优化与资源管理](成本优化与资源管理.md) · [Kubernetes生产排障Runbook](../kubernetes/Kubernetes生产排障Runbook.md) · [CNI底层原理](../网络/CNI底层原理.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph Pub["Public Subnets (multi-AZ)"]
            ALB["ALB / NLB"]; NAT["NAT Gateway"]
        end
        subgraph Pri["Private Subnets (multi-AZ)"]
            Node["EKS Node Group"]; Pod["Pods (VPC IP)"]
        end
        IGW["Internet Gateway"]; VPCE["VPC Endpoint (S3/ECR)"]
    end
    Internet["Internet"] --> IGW --> ALB --> Pod
    Pod -->|"出公网"| NAT --> IGW
    Pod --> VPCE
    style ALB fill:#3498db,stroke:#2980b9,color:#fff
    style NAT fill:#f39c12,stroke:#e67e22,color:#fff
    style Node fill:#2ecc71,stroke:#27ae60,color:#fff
    style IGW fill:#e74c3c,stroke:#c0392b,color:#fff
    style VPCE fill:#9b59b6,stroke:#8e44ad,color:#fff
```

| 领域 | 核心服务 | 关键词 |
|------|---------|-----------|
| 网络 | VPC / Subnet / TGW / Endpoint / PrivateLink | CIDR 规划、Peering 无传递、TGW hub-spoke |
| 权限 | IAM Role / Policy / SCP / IRSA / Pod Identity | 最小权限、AssumeRole、OIDC Federation |
| 计算 | EC2 / ASG / EKS Node Group / Fargate | Spot 策略、Karpenter、VPC CNI |
| 入口 | ALB / NLB / Route53 / ACM | L7 vs L4、源 IP 保留、TLS 终结 |
| 存储 | S3 / EBS / EFS | 生命周期策略、Bucket Policy、CSI Driver |
| 监控 | CloudWatch / Prometheus / Grafana | 原生指标 vs 自定义指标、PromQL |
| 安全 | SG / NACL / Pod Security Standards / NetworkPolicy | Stateful vs Stateless、RBAC 映射 |

---

<a id="s02"></a>

## 02 · VPC 基础：云上的私有网络边界

VPC 是你在 AWS 上切出来的一块隔离网络，所有资源（EC2、EKS、RDS）都必须运行在 VPC 内。

```text
VPC: 10.0.0.0/16  (65536 个 IP)
├── Public Subnet A:  10.0.1.0/24   (AZ-a, 251 可用)
├── Public Subnet B:  10.0.2.0/24   (AZ-b)
├── Private Subnet A: 10.0.11.0/24  (AZ-a)
├── Private Subnet B: 10.0.12.0/24  (AZ-b)
├── DB Subnet A:      10.0.21.0/24  (AZ-a, 隔离层)
└── DB Subnet B:      10.0.22.0/24  (AZ-b, 隔离层)
```

| 组件 | 作用 | 要点 |
|------|------|---------|
| VPC CIDR | 整个私有网络地址段 | 生产建议 /16，避免与 Peering 对端重叠 |
| Subnet | 按 AZ 切分的子网 | 至少两个 AZ 做高可用 |
| Internet Gateway | 让 public subnet 出入公网 | 一个 VPC 只绑一个 IGW |
| NAT Gateway | private subnet 出公网但不被公网访问 | 每个 AZ 各放一个，避免跨 AZ 流量费 |
| Route Table | 决定流量下一跳 | Public RT: `0.0.0.0/0 → IGW`，Private RT: `0.0.0.0/0 → NAT` |

**Public vs Private Subnet 本质区别**：

| 类型 | Route Table 特征 | 放什么 |
|------|-----------------|--------|
| Public Subnet | `0.0.0.0/0 → IGW` | ALB、堡垒机、NAT Gateway |
| Private Subnet | `0.0.0.0/0 → NAT` 或无默认路由 | EKS Node、RDS、内部服务 |
| Isolated Subnet | 无任何外网路由 | 数据库、合规敏感资源 |

---

<a id="s03"></a>

## 03 · VPC 高级网络 —— Peering / TGW / Endpoint / 混合云

### VPC Peering

两个 VPC 之间的私有网络直连，流量不走公网。

```text
VPC-A (10.0.0.0/16) ←── Peering ──→ VPC-B (10.1.0.0/16)
```

⚠️ **核心限制**：
- **无传递路由**：A 和 B 互通、B 和 C 互通，不代表 A 能通过 B 到达 C
- **CIDR 不能重叠**
- **跨账户/跨 Region 均支持**，但每对 VPC 需要独立 Peering
- 规模大时 N*(N-1)/2 连接，运维爆炸 → 用 Transit Gateway

### Transit Gateway (TGW)

**Hub-Spoke 架构**：所有 VPC 连到中心 TGW，TGW 做路由枢纽。

```mermaid
graph TB
    TGW["Transit Gateway (Hub)"]
    VPC1["VPC-Prod<br>10.0.0.0/16"]
    VPC2["VPC-Staging<br>10.1.0.0/16"]
    VPC3["VPC-Shared<br>10.2.0.0/16"]
    DC["On-Premise DC<br>172.16.0.0/12"]

    VPC1 --> TGW
    VPC2 --> TGW
    VPC3 --> TGW
    DC -->|"VPN / Direct Connect"| TGW

    style TGW fill:#e74c3c,stroke:#c0392b,color:#fff
    style VPC1 fill:#3498db,stroke:#2980b9,color:#fff
    style VPC2 fill:#3498db,stroke:#2980b9,color:#fff
    style VPC3 fill:#2ecc71,stroke:#27ae60,color:#fff
    style DC fill:#f39c12,stroke:#e67e22,color:#fff
```

TGW 优势：**支持传递路由**、集中管理路由表、可做网络隔离（不同路由表关联不同 VPC）。

### VPC Endpoint — 不走公网访问 AWS 服务

| 类型 | Gateway Endpoint | Interface Endpoint |
|------|------------------|--------------------|
| 支持服务 | **仅 S3 和 DynamoDB** | 几乎所有 AWS 服务（ECR/STS/SSM/KMS 等） |
| 实现方式 | 修改 Route Table，加一条前缀列表路由 | 在 Subnet 中创建 ENI，分配私有 IP |
| 费用 | ✅ 免费 | ❌ 按小时 + 流量计费 |
| 安全控制 | Endpoint Policy | Endpoint Policy + Security Group |
| 典型场景 | Private Subnet 访问 S3 | EKS Node 在无 NAT 环境拉 ECR 镜像 |

**Terraform 配置 VPC Endpoint 示例**：

```hcl
# Gateway Endpoint — S3（免费）
resource "aws_vpc_endpoint" "s3" {
  vpc_id       = aws_vpc.main.id
  service_name = "com.amazonaws.us-east-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [aws_route_table.private.id]
}

# Interface Endpoint — ECR（私有子网拉镜像）
resource "aws_vpc_endpoint" "ecr_api" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.us-east-1.ecr.api"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = [aws_subnet.private_a.id, aws_subnet.private_b.id]
  security_group_ids  = [aws_security_group.vpce.id]
  private_dns_enabled = true
}
```

### PrivateLink — 跨账户/跨 VPC 服务暴露

PrivateLink 让服务提供方通过 NLB 暴露服务，消费方通过 Interface Endpoint 访问，**流量始终在 AWS 骨干网内**。

```text
Provider VPC → NLB → Endpoint Service
                          ↓
Consumer VPC → Interface Endpoint → 私有 IP 访问
```

典型场景：SaaS 产品对外暴露 API、跨账户微服务调用。

### 混合云连接

| 方式 | 带宽 | 延迟 | 成本 | 适用场景 |
|------|------|------|------|---------|
| Site-to-Site VPN | ~1.25 Gbps | 波动（走公网） | 低 | 小流量、快速搭建 |
| Direct Connect | 1/10/100 Gbps | 稳定低延迟 | 高 | 大流量、合规要求 |
| DX + VPN 备份 | 混合 | 混合 | 中 | 生产推荐：DX 主路径 + VPN failover |

**对比总结表**：

| 维度 | VPC Peering | Transit Gateway | PrivateLink |
|------|-------------|-----------------|-------------|
| 传递路由 | ❌ 不支持 | ✅ 支持 | N/A（点对点） |
| 规模 | 小（N² 连接） | 大（hub-spoke） | 服务级暴露 |
| 跨账户 | ✅ | ✅ | ✅ |
| 跨 Region | ✅ | ✅（inter-region peering） | ❌ 同 Region |
| 典型场景 | 2-3 VPC 互通 | 企业多 VPC + DC | SaaS / 跨账户 API |

---

<a id="s04"></a>

## 04 · Security Group vs NACL（扩展）

| 维度 | Security Group | NACL |
|------|----------------|------|
| 绑定对象 | ENI / 实例 | Subnet |
| 状态 | **Stateful** — 回包自动放行 | **Stateless** — 必须显式写回包规则 |
| 规则类型 | 只有 Allow | Allow + Deny |
| 规则匹配 | 所有规则同时评估 | 按编号从低到高匹配，命中即停 |
| 默认 | 出站全放行、入站全拒绝 | 默认 NACL 全放行 |
| 常用程度 | ✅ 高频，主力防护 | 较少，做子网边界加固 |
| 引用其他 SG | ✅ 可以 `source: sg-xxx` | ❌ 只能用 CIDR |
| 典型用途 | 控制 Pod/Node/ALB 间访问 | 阻断已知恶意 IP 段 |

**Stateful vs Stateless 图示**：

```text
Security Group (Stateful):
  入站允许 443 → 返回流量自动允许 ✅

NACL (Stateless):
  入站允许 443 → 出站必须显式允许 ephemeral port (1024-65535) ⚠️
```

**排查链**（"SG 开了 443 为什么还是访问不了？"）：

```text
1. ALB SG → 是否允许来源 CIDR 的 443
2. Node/Pod SG → 是否允许 ALB SG 的 target port
3. NACL → 是否有 Deny 规则阻断
4. Route Table → 流量路径是否正确
5. Target Group → Health Check 是否通过
6. 应用 → 是否监听正确端口
```

---

<a id="s05"></a>

## 05 · IAM 纵深 —— Policy / SCP / AssumeRole / OIDC

### IAM 核心对象

| 对象 | 作用 | 要点 |
|------|------|---------|
| User | 人类账号 | 生产禁用长期 Access Key，强制 MFA |
| Group | 用户分组 | 按职能分组（Admin/ReadOnly/DevOps） |
| Role | 可被 Assume 的临时身份 | EC2/EKS/Lambda/跨账户都用 Role |
| Policy | JSON 权限定义 | Effect + Action + Resource + Condition |
| Permission Boundary | 权限上限 | 限制即使 Admin 也不能超越的边界 |
| SCP | 组织级策略 | 在 AWS Organizations 层限制所有账户 |

### IAM Policy JSON 结构

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowS3ReadSpecificBucket",
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": ["arn:aws:s3:::my-app-bucket", "arn:aws:s3:::my-app-bucket/*"],
    "Condition": {
      "StringEquals": { "aws:RequestedRegion": "us-east-1" },
      "IpAddress": { "aws:SourceIp": "10.0.0.0/8" }
    }
  }]
}
```

🔑 **最小权限实战要点**：
- **Action**：不写 `s3:*`，只写真正需要的操作
- **Resource**：不写 `*`，限定到具体 bucket/prefix
- **Condition**：加 Region/IP/MFA/Tag 等约束
- 用 **IAM Access Analyzer** 根据 CloudTrail 日志生成最小权限 Policy

### 跨账户 AssumeRole 完整流程

```mermaid
sequenceDiagram
    participant DevAcc as Dev Account<br>(111111111111)
    participant STS as AWS STS
    participant ProdAcc as Prod Account<br>(222222222222)

    Note over ProdAcc: 1. 在 Prod 创建 Role<br>Trust Policy 允许 Dev Account
    Note over DevAcc: 2. Dev 账户 User/Role<br>有 sts:AssumeRole 权限

    DevAcc->>STS: aws sts assume-role<br>--role-arn arn:aws:iam::222..:role/ProdDeploy
    STS->>STS: 验证 Trust Policy + Permission
    STS-->>DevAcc: 返回临时凭证<br>(AccessKey/SecretKey/SessionToken)
    DevAcc->>ProdAcc: 使用临时凭证操作 Prod 资源
```

**CLI 示例**：

```bash
# 从 Dev 账户 Assume Prod 账户的 Role
aws sts assume-role \
  --role-arn arn:aws:iam::222222222222:role/ProdDeployRole \
  --role-session-name "ci-deploy-$(date +%s)" \
  --duration-seconds 3600

# 返回的临时凭证
export AWS_ACCESS_KEY_ID="ASIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_SESSION_TOKEN="..."
```

**Trust Policy（Prod 侧 Role）**：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:role/CIRole" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "unique-external-id-12345" } }
  }]
}
```

### SCP 与 Permission Boundary

| 机制 | 作用范围 | 典型用途 |
|------|---------|---------|
| SCP (Service Control Policy) | AWS Organizations → 整个 OU/Account | 禁止所有账户离开指定 Region、禁止关闭 CloudTrail |
| Permission Boundary | 单个 IAM User/Role | 即使开发者有 Admin Policy，也不能创建不带 boundary 的 Role |

> SCP 是**天花板** — 组织层面限制所有人都不能做的事；Permission Boundary 是**围栏** — 限制某个角色能做的最大范围。两者与 Identity Policy 取**交集**。

### OIDC Federation

用外部 IdP（GitHub Actions / GitLab CI / Google）的 token 直接 Assume AWS Role，不需要存 AWS 密钥。

```text
GitHub Actions OIDC Token
    → AWS STS AssumeRoleWithWebIdentity
    → 临时凭证
    → 部署到 AWS
```

这正是 IRSA 的底层机制（EKS OIDC Provider → STS）。

---

<a id="s06"></a>

## 06 · IRSA 与 EKS Pod Identity —— Pod 级最小权限

### IRSA (IAM Role for Service Account)

**错误方式** 💀：

```text
把 AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY 放进 Kubernetes Secret
→ 长期凭证、泄露风险高、轮换困难、所有 Pod 共享过大权限
```

**正确方式** ✅：

```text
Pod → K8s ServiceAccount (annotated with IAM Role ARN)
    → projected OIDC token (volume mount)
    → AWS STS AssumeRoleWithWebIdentity
    → 短期凭证 → 访问 S3/DynamoDB/SQS 等
```

IRSA 关键配置：

```yaml
# ServiceAccount 绑定 IAM Role
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
  namespace: production
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/MyAppS3ReadRole
```

### EKS Pod Identity（IRSA 的演进）

2023 年 AWS 推出的新方案，**不再需要在 ServiceAccount 上写 annotation**，改为在 EKS 控制台/API 直接绑定 SA ↔ Role。

| 维度 | IRSA | Pod Identity |
|------|------|-------------|
| 配置位置 | SA annotation + IAM Trust Policy | EKS Pod Identity Association API |
| Trust Policy | 需要写 OIDC Provider ARN + SA 条件 | AWS 自动管理 |
| 跨账户 | 复杂（需配置多个 Trust） | 支持 Pod Identity Association 链式 Assume |
| 最小权限 | ✅ Pod 级 | ✅ Pod 级 |
| 推荐 | 存量集群 | 新集群优先 |

---

<a id="s07"></a>

## 07 · S3 对象存储与 ALB/NLB 选型

### S3 核心概念

| 概念 | 说明 |
|------|------|
| Bucket | 顶层命名空间，**全球唯一** |
| Object | key + value + metadata，不是文件系统 |
| Versioning | 对象版本控制，防误删 |
| Lifecycle Policy | 自动转 IA/Glacier/删除，降成本 |
| Bucket Policy | 资源级访问控制（JSON），与 IAM Policy 取并集 |
| SSE-S3 / SSE-KMS | 服务端加密，合规必选 |

典型 DevOps 用途：Terraform state backend、CI 构建产物、日志归档、制品存储（类比 MinIO）。

### ALB vs NLB 选型

| 维度 | ALB (L7) | NLB (L4) |
|------|----------|----------|
| 协议 | HTTP/HTTPS/gRPC | TCP/UDP/TLS |
| 路由能力 | 路径路由、Host 路由、Header 路由 | 无应用层路由 |
| 源 IP | 默认 X-Forwarded-For | ✅ 原生保留源 IP |
| 延迟 | ~ms 级 | ~μs 级，极低延迟 |
| 固定 IP | ❌ (用 Global Accelerator) | ✅ 每个 AZ 一个固定 IP / EIP |
| TLS 终结 | ✅ ACM 证书 | ✅ TLS passthrough 也支持 |
| WebSocket | ✅ | ✅ |
| 典型场景 | Web/API/Ingress | gRPC、游戏、金融、需源 IP |

**ALB vs NLB 选型决策树**：

```text
需要 L7 能力吗？（路径/Host 路由、Header 匹配、OIDC 认证、WAF 集成）
├── 是 → ALB
│   ├── 纯 HTTP/HTTPS API 或 Web → ALB (AWS LB Controller, IP target mode)
│   ├── 需要 WAF/Shield 防护 → ALB (原生集成 AWS WAF)
│   └── gRPC / WebSocket → ALB (原生支持, idle timeout 可调至 4000s)
└── 否 → NLB
    ├── 固定 IP / 源 IP 保留 → NLB (每 AZ 一个静态 IP; 原生保留源 IP)
    ├── TCP/UDP 透传 / 极致性能 → NLB (延迟 ~100μs, 数百万并发)
    └── PrivateLink 暴露服务 → NLB (PrivateLink 仅支持 NLB 后端)
```

**性能参考**（AWS 基准）：ALB 新建连接 ~数万/s、p99 延迟 1-5ms；NLB 新建连接 ~数百万/s、p99 延迟 ~100μs、无需预热。

**EKS 中两种入口模式**：

```text
模式 A：AWS LB Controller → ALB（直接 target Pod IP）
  K8s Ingress + annotation → Controller watch → 创建 ALB + Target Group (IP mode)

模式 B：NLB → Nginx Ingress Controller → Service → Pod
  NLB 暴露 Nginx IC Service → Nginx 做 L7 路由 → 更灵活的路由规则
```

---

<a id="s08"></a>

## 08 · EKS 架构与生产运维

### EKS 架构总览

```text
AWS 托管（用户无需管理）：         用户管理：
├── API Server (多 AZ)            ├── Worker Node Group
├── etcd (加密、备份)              ├── Add-ons (CoreDNS/kube-proxy/VPC CNI)
├── Controller Manager             ├── Workload (Deployment/StatefulSet)
└── 控制面 HA + 自动升级           ├── IAM ↔ RBAC 映射
                                   ├── Ingress / Service Mesh
                                   └── Observability
```

**节点类型**：

| 类型 | 特点 | 适用场景 |
|------|------|---------|
| Managed Node Group | AWS 管理节点生命周期和 AMI 升级 | 通用工作负载 |
| Self-managed Node | 自己管理 ASG/AMI/kubelet | 需要自定义 AMI 或特殊内核 |
| Fargate | 无节点，按 Pod 运行 | 低频 batch job、安全隔离 |

### VPC CNI — EKS 网络模型

EKS 默认使用 **VPC CNI**，Pod 直接获得 VPC subnet IP。

```text
VPC CIDR: 10.0.0.0/16
Node ENI primary IP: 10.0.11.5
Node ENI secondary IPs: 10.0.11.10, 10.0.11.11, 10.0.11.12 → 分配给 Pod
```

| 维度 | VPC CNI (EKS) | Overlay CNI (Flannel/Calico) |
|------|---------------|------------------------------|
| Pod IP | VPC 内可路由 | 集群内虚拟网段，外部不可直达 |
| 性能 | ✅ 无封装开销 | 有 VXLAN/IPIP 封装 |
| 安全组集成 | ✅ SG for Pods | ❌ |
| IP 消耗 | ⚠️ 消耗 VPC IP，受 ENI 限制 | 独立网段，不消耗 VPC IP |
| 大规模挑战 | 需规划 CIDR、启用 prefix delegation | 无此问题 |

⚠️ **IP 耗尽应对策略**：
1. **Prefix Delegation**：每个 ENI slot 分配 /28 前缀而非单个 IP，Pod 密度提升 ~4x
2. **Secondary CIDR**：给 VPC 加 100.64.0.0/16 等 RFC6598 地址段
3. **自定义网络模式**：Pod 用独立 subnet（`AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true`）

### EKS 安全加固

**aws-auth ConfigMap — K8s RBAC 与 AWS IAM 映射**：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapRoles: |
    - rolearn: arn:aws:iam::123456789012:role/EKSNodeRole   # Node Group
      username: system:node:{{EC2PrivateDNSName}}
      groups: [system:bootstrappers, system:nodes]
    - rolearn: arn:aws:iam::123456789012:role/DevOpsRole     # DevOps 团队
      username: devops-admin
      groups: [system:masters]
  mapUsers: |
    - userarn: arn:aws:iam::123456789012:user/emergency-admin  # break-glass
      username: emergency-admin
      groups: [system:masters]
```

⚠️ **aws-auth 是 EKS 最危险的配置之一**：误删 mapRoles 会导致所有节点脱离集群、所有人锁死在外面。生产必须 GitOps 管理 + 备份。

**Pod Security Standards**：

```yaml
# 在 Namespace 级别启用 Pod Security
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

| 级别 | 限制 | 适用场景 |
|------|------|---------|
| Privileged | 无限制 | kube-system 特权组件 |
| Baseline | 禁止 hostNetwork/hostPID/特权容器 | 一般工作负载 |
| Restricted | 必须 non-root、drop ALL capabilities、readOnlyRootFS | 生产强烈推荐 |

**NetworkPolicy（需安装 Calico）**：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector: { matchLabels: { app: backend } }
  policyTypes: [Ingress]
  ingress:
    - from: [{ podSelector: { matchLabels: { app: frontend } } }]
      ports: [{ port: 8080, protocol: TCP }]
```

### CloudWatch vs Prometheus 分工

| 系统 | 更适合什么 | 短板 |
|------|-----------|------|
| CloudWatch | AWS 原生资源指标、VPC Flow Log、审计日志 | 自定义指标贵、PromQL 不如原生 |
| Prometheus | K8s workload、自定义 exporter、应用指标 | 不直接采集 AWS 资源 |
| Grafana | 统一可视化，同时接 CW + Prometheus | 只是展示层 |

```text
生产组合：
  AWS 原生资源 → CloudWatch Metrics + Alarms
  K8s / 应用指标 → Prometheus (AMP 或自建)
  日志 → CloudWatch Logs / Loki
  可视化 → Grafana (AMG 或自建)
```

### EKS 成本优化 —— Spot / Karpenter / Right-sizing

**Karpenter vs Cluster Autoscaler**：

| 维度 | Cluster Autoscaler | Karpenter |
|------|-------------------|-----------|
| 调度感知 | 基于 ASG DesiredCapacity | 直接读 pending Pod 的 resource request |
| 实例选择 | 固定在 ASG 配置的实例类型 | **动态选择最优实例类型** |
| 扩容速度 | ~分钟级（ASG → EC2） | ~秒级（直接调 EC2 Fleet API） |
| 缩容 | 节点空闲后缩容 | Consolidation — 主动合并碎片节点 |
| Spot 支持 | 需要手动配多个 ASG | ✅ 内建，自动 diversify 实例类型 |
| 维护 | AWS 官方维护 | AWS 开源项目，社区活跃 |

**Karpenter NodePool 示例**（关键字段）：

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]        # 混合 Spot + OD
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]              # 多系列分散中断风险
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["4"]                        # 只用 5 代及以上
      nodeClassRef: { name: default }
  limits: { cpu: "1000", memory: 1000Gi }
  disruption:
    consolidationPolicy: WhenUnderutilized     # 自动合并碎片
    expireAfter: 720h                          # 节点最长存活 30 天
```

**生产级 NodePool — Spot/OD 混合 + disruption budget + limits**：

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: production-mixed     # 与上面的 default pool 共存，按 weight 调度
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]           # 混合使用
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]                 # 三系列分散中断风险
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["5"]                            # 仅 6 代+
        - key: topology.kubernetes.io/zone
          operator: In
          values: ["us-east-1a", "us-east-1b", "us-east-1c"]
      nodeClassRef: { name: production }
  limits: { cpu: "200", memory: 400Gi }           # 防意外扩容成本爆炸
  disruption:
    consolidationPolicy: WhenUnderutilized
    expireAfter: 336h                             # 14 天强制轮换
    budgets: [{ nodes: "10%" }]                   # 同时最多中断 10% 节点
```

> 🔑 **要点**：`limits` 防成本爆炸；`budgets` 限同时中断比例保可用性；三系列 × 3 AZ = 20+ 实例类型组合，Spot 中断概率大幅降低。

**Spot Instance 策略**：

```text
✅ 正确做法：
1. 配置 10+ 种实例类型 → 降低单类型中断概率
2. 跨 3+ AZ → 分散容量池
3. 使用 capacity-optimized 分配策略
4. 设置 Pod Disruption Budget 保护关键服务
5. 处理 Spot 中断通知（2 分钟预警 → 优雅退出）

❌ 错误做法：
- 只用一种实例类型的 Spot
- 数据库 / StatefulSet 跑在 Spot 上
- 不设 PDB，中断时同时杀掉所有副本
```

**Right-sizing 与成本可见性**：

| 工具 | 作用 |
|------|------|
| VPA (Vertical Pod Autoscaler) | 推荐 Pod request/limit 值 |
| Kubecost / OpenCost | Namespace/Team 级成本分摊 |
| AWS Cost Explorer + Tags | 按 Environment/Team/Service 拆分账单 |
| Karpenter Consolidation | 自动合并节点，减少空闲资源 |

> 🔑 **成本优化公式**：`Right-size requests + Spot for stateless + Karpenter consolidation + Lifecycle 归档 S3`

---

### 多云对比 —— EKS vs GKE vs AKS

| 维度 | EKS (AWS) | GKE (Google) | AKS (Azure) |
|------|-----------|--------------|-------------|
| 控制面费用 | $0.10/h (~$73/月) | 免费 (Standard) / $0.10/h (Enterprise) | 免费 |
| 默认 CNI | VPC CNI (Pod 用 VPC IP) | GKE VPC-native (Alias IP) | Azure CNI / kubenet |
| Pod 级 IAM | IRSA / Pod Identity | Workload Identity (最成熟) | Workload Identity Federation |
| 节点自动扩缩 | Karpenter / CA | GKE Autopilot (全托管) | KEDA + CA |
| Ingress | AWS LB Controller → ALB | GKE Ingress → GCLB | Azure App Gateway Ingress |
| 服务网格 | App Mesh (弱) / Istio | Anthos Service Mesh (强) | Open Service Mesh / Istio |
| 易用性 | ⚠️ 配置多、灵活但复杂 | ✅ 开箱即用、Autopilot 极简 | ✅ 与 Azure AD 深度集成 |
| 存储 CSI | EBS / EFS / FSx | Persistent Disk / Filestore | Azure Disk / Azure Files |
| 多集群管理 | 手动 / Rancher | GKE Fleet (原生) | Azure Arc |
| 生态优势 | 最大市场份额、服务最全 | K8s 原生体验最佳 | 企业 AD/Office365 集成 |

**关键差异深度分析**：

**网络模型**：EKS VPC CNI 让 Pod 直接消耗 VPC IP（优势：SG for Pods、与 AWS 服务互通；代价：IP 消耗大需 Prefix Delegation）。GKE Alias IP 为 Node 预分配范围再分给 Pod，IP 管理最自动化。AKS Azure CNI 类似 EKS，也提供 kubenet overlay。**关键**：IP 耗尽问题 EKS 需最多优化手段，GKE 最省心。

**IAM 与 Pod 身份**：GKE Workload Identity 最成熟、配置最少。EKS IRSA 需手动配 OIDC + Trust Policy，Pod Identity 在简化中。AKS 基于 Azure AD，对 Microsoft 生态最自然。

**成本**：EKS 控制面 $73/月，GKE Standard 和 AKS 免费。但大规模下控制面占比 <1%，**真正差异在计算和网络**——AWS Spot 池最大（600+ 类型）、GCP Spot 通常更低、Azure 居中。跨 AZ 流量费 AWS 最贵（$0.01/GB）。

**Addon、升级与多集群**：GKE Autopilot 完全托管升级无感；EKS addon 需手动或 Terraform 管理；AKS 支持自动升级通道。多集群方面 GKE Fleet 原生最完善，EKS 需 Rancher/Argo CD，Azure Arc 可管理 on-premise 集群。

**选型建议**：已有 AWS 基础设施 → EKS（网络最紧密、Spot 池最大）；K8s 原生体验优先 → GKE Autopilot（最省心）；企业 Microsoft 生态 → AKS（Azure AD 开箱即用）；多云策略 → 标准化 Terraform + Helm + GitOps，减少特定云 addon 依赖。

---

<a id="s09"></a>

## 09 · 知识地图

```text
AWS 核心服务与 EKS 深度
├── VPC 网络
│   ├── 基础：CIDR / Subnet / IGW / NAT / Route Table  → 网络基础
│   ├── 高级：Peering / TGW / Endpoint / PrivateLink    → VPC高级组网
│   ├── 安全：Security Group / NACL                     → 安全治理与合规
│   └── 混合云：Direct Connect / Site-to-Site VPN       → 混合云架构
├── IAM 权限体系
│   ├── 基础：User / Group / Role / Policy              → IAM最佳实践
│   ├── 高级：SCP / Permission Boundary / OIDC          → 安全治理与合规
│   └── 跨账户：AssumeRole / ExternalId                 → 多账户架构
├── EKS 生产运维
│   ├── 网络：VPC CNI / Prefix Delegation               → CNI底层原理
│   ├── 安全：IRSA / Pod Identity / RBAC / PSS          → Kubernetes安全加固
│   ├── 入口：ALB / NLB / Ingress                       → Ingress与CNI
│   ├── 扩缩容：Karpenter / Spot / VPA                  → 成本优化与资源管理
│   └── 可观测：CloudWatch / Prometheus / Grafana        → 可观测性体系
├── 存储
│   ├── S3：Bucket Policy / Lifecycle / 加密             → 存储与数据管理
│   └── EBS/EFS CSI Driver                              → Kubernetes存储
└── 多云对比
    ├── EKS vs GKE vs AKS                               → 多云Kubernetes对比
    └── 选型决策框架                                      → 架构决策记录
```

---

[← 上一篇 · Bash 与 Python 运维脚本](DevOps脚本自动化实战.md) · [本单元目录](../../CATALOG.md#unit-12) · [下一篇 · Terraform 状态与多环境管理 →](Terraform与IaC工程化.md)
