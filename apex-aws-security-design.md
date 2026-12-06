# Apex 金融分析混合云安全架构：身份、加密、合规与威胁检测

## 概览

Apex 正在把交易处理和敏感客户数据从本地数据中心迁到混合云，迁移的同时要满足 GDPR、HIPAA 和 PCI DSS。我们的方案分四块。身份上，用 IAM Identity Center 的权限集做 RBAC，用标签条件做 ABAC，MFA 在登录层和授权层各设一道闸。加密上，用 AWS KMS 按数据域分密钥并开自动轮换，TLS 1.3 按入口、专线、服务间三条链路落实。合规上，用 AWS Config 的托管规则加自定义规则持续评估，审计日志进独立的日志归档账号并用 Object Lock 锁住。威胁检测上，用 GuardDuty 当检测引擎，EventBridge 接 Lambda 做第一时间的遏制，Security Hub 和 Athena 承担 SIEM 的聚合与调查。

## 一、身份与访问：RBAC 定职责，ABAC 定边界，MFA 设两道闸

### 1.1 RBAC 和 ABAC 各管一段

RBAC（基于角色的访问控制）把权限绑在角色上，人再绑定角色。好处是角色可枚举、可复核，管理员、开发、分析师三张权限清单，审计时一眼看完。短板是策略数量会跟着“团队 × 环境 × 资源”的组合膨胀。

ABAC（基于属性的访问控制）不写死资源，而是比对主体属性和资源属性。AWS 把这些属性叫标签（tag）：`aws:PrincipalTag/Team` 表示“你是哪个团队”，`aws:ResourceTag/Team` 表示“资源属于哪个团队”。一条策略就能覆盖所有团队，新资源打上标签自动纳入管控。代价是标签必须准确，标签错了权限就跟着错。ABAC 在实际场景下更灵活，更适合复杂场景，但部署和管理负担更高。

所以我们的取舍是：RBAC 做骨架，ABAC 做收口。职责边界用角色表达，资源边界用标签表达。

### 1.2 一个入口，三层约束

**使用 IAM Identity Center 作为唯一入口。** 员工经企业 IdP 单点登录，权限集（Permission Set）会在每个账号里生成受控的 IAM 角色，人拿到的全是临时凭证。长期 Access Key 只留给两处：封存的 break-glass 账号，以及迁移期还没改造完的本地系统。

| 角色 | RBAC（权限集） | ABAC 与条件 | 生产访问 |
|---|---|---|---|
| 管理员 | AdministratorAccess 加权限边界 | 默认只分配到非生产账号，生产走 JIT 临时分配 | 零常备权限 |
| 开发 | PowerUserAccess 为底，加自定义策略 | 只能操作 `Team` 等于自己团队且 `Environment=dev` 的资源 | 只读 |
| 分析师 | ReadOnlyAccess，加 Athena、QuickSight 读取 | 只读脱敏数据集，没有 PCI、PHI 密钥的解密权 | 只读 |

**第一层约束是 SCP（服务控制策略）。** SCP 不授予权限，只给全组织设权限上限，对管理账号和服务相关角色（service-linked role）不生效。我们只放行两条：区域白名单，以及禁止任何成员账号关掉安全基线。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnapprovedRegions",
      "Effect": "Deny",
      "NotAction": ["cloudfront:*", "iam:*", "organizations:*", "route53:*", "support:*"],
      "Resource": "*",
      "Condition": {"StringNotEquals": {"aws:RequestedRegion": ["eu-central-1", "us-east-1"]}}
    },
    {
      "Sid": "ProtectSecurityBaseline",
      "Effect": "Deny",
      "Action": ["guardduty:DeleteDetector", "guardduty:UpdateDetector", "config:StopConfigurationRecorder", "config:DeleteConfigurationRecorder", "cloudtrail:StopLogging", "cloudtrail:DeleteTrail", "securityhub:DisableSecurityHub", "kms:ScheduleKeyDeletion"],
      "Resource": "*"
    }
  ]
}
```

第一条把可用的 Region 限制在两个之内，全球性的服务（IAM、CloudFront、Route 53）不受影响。第二条从组织层面拒绝“关掉审计和安全检测”这类动作。

**第二层约束是权限边界（permissions boundary）。** 实体的最终权限是身份策略和边界的交集。即使有人给开发权限集多挂了一条宽策略，边界也会把它截掉。要注意边界管不住资源策略直接授给会话的权限，所以 S3 桶策略和 KMS 密钥策略同样要纳入代码评审。

**第三层约束是条件，也就是题目说的条件访问。** 这里做两件事。

第一件事是 MFA，我们设两道闸。第一道在登录层。Apex 用连接了本地 AD 的企业 IdP 当 Identity Center 的身份源，这时 Identity Center 自带的 MFA 不支持，MFA 放在 IdP 侧的条件访问里强制；如果改用 Identity Center 自带的身份源，MFA 默认就是开启的。第二道在授权层，分两种身份写。

Identity Center 的会话，AWS 文档给的办法是把 IdP 的认证方式作为属性传成会话标签，再用 `aws:PrincipalTag` 做条件，落到策略上是这样：

```json
{
  "Sid": "DenyUnlessSignInUsedMFA",
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {"StringNotEquals": {"aws:PrincipalTag/AuthnMethod": "MFA"}}
}
```

这条挂在权限集的策略里，标签名 `AuthnMethod` 由我们在 Identity Center 的属性映射里定义：传进来的值不是 `MFA`，所有动作一律拒绝。

对走 IAM 用户路径的身份，用条件键 `aws:MultiFactorAuthPresent` 检查这次请求的临时凭证有没有经过 MFA 验证：

```json
{
  "Sid": "DenyAllExceptListedIfNoMFA",
  "Effect": "Deny",
  "NotAction": ["iam:*MFADevice*", "iam:GetUser", "sts:GetSessionToken"],
  "Resource": "*",
  "Condition": {"BoolIfExists": {"aws:MultiFactorAuthPresent": "false"}}
}
```

这段的意思是：没过 MFA 的会话什么都做不了，只留下注册 MFA 和换取 MFA 会话的几个动作。它来自 AWS 官方示例，`iam:*MFADevice*` 是对示例里几个 MFA 动作的通配合并。这里有个坑：长期 Access Key 签名的请求里这个键根本不存在，所以要用 `BoolIfExists`，直接写 `Bool` 不可靠。

第二件事是最小权限。开发只能携带自己团队标签、并且环境是 dev 的资源：

```json
{
  "Sid": "DevTeamDevResourcesOnly",
  "Effect": "Allow",
  "Action": ["ec2:StartInstances", "ec2:StopInstances"],
  "Resource": "arn:aws:ec2:*:123456789012:instance/*",
  "Condition": {"StringEquals": {"ec2:ResourceTag/Team": "${aws:PrincipalTag/Team}", "ec2:ResourceTag/Environment": "dev"}}
}
```

策略变量 `${aws:PrincipalTag/Team}` 取的是主体身上的团队标签，它和资源标签相等才放行。数据边界不靠这类策略，而是交给 KMS 密钥策略：能解密 PCI、PHI 密钥的只有数据管道的角色。

**预防之外还要有检测。** 上面三层都是预防性的，有没有人绕过去，交给 Config 的三条规则事后验证：`mfa-enabled-for-iam-console-access`、`root-account-mfa-enabled`、`iam-user-mfa-enabled`。

管理员还有一条规矩：生产环境不设常备管理员。平时把只读权限放大到足够排障，写权限走 JIT 临时提权，审批链不可用时才动用封存的 break-glass 通道，用了即广播、事后强制复盘。

机器身份同理：云上的工作负载用角色，本地数据中心的工作负载用 IAM Roles Anywhere，拿 X.509 证书换临时凭证。

### 1.3 这套设计靠什么维持

ABAC 依赖标签治理，所以标签规范要写进 Terraform module 的默认值，结合AWS Tag Policy Compliance，缺标签的资源在流水线就被拦下。权限还要定期收缩：PCI DSS 7.2.4 要求至少每六个月复核一次所有账号和访问权限，我们用 IAM Access Analyzer 的未使用权限发现当作每次复核的输入。

## 二、加密与密钥：KMS 按数据域分密钥，TLS 1.3 分三条链路落实

### 2.1 先看清 KMS 在哪一层

AWS KMS 里存的是主密钥（KMS key），对称密钥用 AES-256-GCM ，密钥材料放在通过 FIPS 140-3 Security Level 3 认证的 HSM 里。真正的数据不经过 KMS 加密，走的是信封加密：KMS 生成数据密钥，数据密钥加密数据，KMS 的主密钥再加密数据密钥。

信封加密带来一个很有用的副产品：**密钥就是数据的边界**。谁能调用 `kms:Decrypt`，谁才能读到明文。所以我们的核心设计是按数据域分密钥。

### 2.2 静态加密：一个数据域一把密钥

密钥按“数据域 × 环境”划分：`alias/apex/pci-prod`、`alias/apex/phi-prod`、`alias/apex/pii-prod`、`alias/apex/logs`、`alias/apex/backup`。好处有三个。一是最小权限：分析师的角色拿不到 PCI 和 PHI 密钥的解密权，就只能读脱敏数据集。二是爆炸半径：一把密钥被泄露或被禁用，只影响一个数据域。三是审计清晰：每个数据域的加解密记录在 CloudTrail 里是分开的。

各类存储默认接 KMS。EBS 和 RDS、Aurora 开启存储加密，算法都是 AES-256 。账号层面再打开 EBS 默认加密，新建的卷和快照副本自动加密，不会因为漏配而裸奔。EKS 从 Kubernetes 1.28 起默认对所有 Kubernetes API 数据做信封加密，可以把默认的 AWS 拥有密钥换成自己的客户管理密钥。S3 把桶默认加密设成 SSE-KMS，指向对应数据域的密钥。

密钥策略上做两件事。第一，管理和使用分开：密钥管理员是安全账号里的一个专用角色，只有创建密钥、修改密钥策略这类管理权限；使用者只有解密和生成数据密钥的权限。第二，用 `kms:ViaService` 限定密钥只能经指定服务调用，比如只允许 `s3.eu-central-1.amazonaws.com`，这样即使有人拿到了角色凭证，也没法在自己的笔记本上直接解密。

**轮换是自动的。** 打开 `enable_key_rotation`，AWS KMS 默认每年生成新的密钥材料，周期可以在 90 到 2560 天之间配置。旧材料继续保留，所以旧密文照样能解，应用不用重新加密。有一条限制要记住：自动轮换只支持 AWS KMS 自己生成密钥材料的对称密钥，CloudHSM 和外部密钥库里的密钥只能手动轮换。

```hcl
resource "aws_kms_key" "phi" {
  description             = "Apex PHI data domain (prod)"
  enable_key_rotation     = true
  rotation_period_in_days = 365
  deletion_window_in_days = 30
  policy                  = data.aws_iam_policy_document.phi_key.json
}
```

这段 Terraform 建出 PHI 数据域的主密钥：开自动轮换，周期 365 天，删除等待期取 30 天。等待期是最后一道保险，误删密钥等于丢数据，7 到 30 天内可以取消删除。SCP 里已经禁止了成员账号调度删除密钥。

S3 这里还有一个取舍。S3 Bucket Key 能把 S3 到 KMS 的请求费用最多降 99%，但后续请求不再逐条产生 KMS 的 CloudTrail 事件。所以非敏感桶开 Bucket Key，PCI 和 PHI 的桶不开，保住“谁解密了哪个对象”的完整审计链。

本地数据中心那边的静态数据，迁移完成前沿用本地数据库的 TDE 和存储层加密，算法同样是 AES-256，主密钥由本地 HSM 管理；数据迁进 AWS 时，在对应数据域的 KMS 密钥下重新加密。

### 2.3 传输加密：TLS 1.3 分三条链路

“传输中用 TLS 1.3”落到混合云，其实是三条不同的链路，各有各的做法。

**链路一，客户端到 AWS 入口。** 所有外部流量先到 CloudFront，再进 ALB。ALB 监听器显式指定安全策略 `ELBSecurityPolicy-TLS13-1-3-2021-06`，它只接受 TLS 1.3 ；CloudFront 用 `TLSv1.3_2025` 策略 。证书放在 AWS Certificate Manager，由它负责续期。这里有个容易漏的点：API Gateway 的 HTTP API 自定义域名目前只能用 TLS 1.2 策略，REST API 才有只接受 1.3 的 `SecurityPolicy_TLS13_1_3_2025_09`，所以 HTTP API 要藏在 CloudFront 后面。S3 的桶策略里再拒绝所有 `aws:SecureTransport` 为 false 的请求，直连 S3 的流量也必须走 TLS。

```hcl
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.public.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-3-2021-06"
  certificate_arn   = aws_acm_certificate.public.arn
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

`ssl_policy` 必须显式写出来，因为 `aws_lb_listener` 的默认值是旧的 `ELBSecurityPolicy-2016-08`。

**链路二，本地数据中心到 AWS。** 这一段不是 TLS 的地盘，用的是链路层加密。主链路用 Direct Connect 加 MACsec，它在二层做点到点加密，10 Gbps 连接用 GCM-AES-256。备链路用 Site-to-Site VPN。有个合规细节：Site-to-Site VPN 不在 HIPAA eligible 服务清单里，所以承载 PHI 的流量只能走 Direct Connect，VPN 留给非 PHI 的管理流量。

**链路三，服务之间。** 微服务之间考虑用 Istio 的 mTLS，`PeerAuthentication` 设成 `STRICT`，证书由 Istio 自动签发和轮换。TLS 版本在 MeshConfig 里收紧：

```yaml
meshConfig:
  meshMTLS:
    minProtocolVersion: TLSV1_3
```

Istio 默认的下限是 TLS 1.2，上限是 TLS 1.3，这段配置把下限提到 1.3。落地时先用 PERMISSIVE 模式过渡，等所有服务都进了网格再切 STRICT。

## 三、合规自动化：Config 做检查，合规包做基线

### 3.1 三个法规分别要什么

合规自动化要先知道“自动检查什么”。把三个法规拆到技术控制域上，是这样一张表：

| 控制域 | GDPR | HIPAA | PCI DSS v4.0.1 |
|---|---|---|---|
| 访问控制与认证 | 完整性与保密性 | 访问控制、身份认证 | 访问控制模型；进入 CDE 的非控制台访问要 MFA |
| 静态加密 | 个人数据的假名化和加密 | 加密与解密 | PAN 存储时不可读 |
| 传输加密 | 个人数据的假名化和加密 | 传输安全 | 传输中的 PAN 用强加密保护 |
| 日志与保留 | 存储限制 | 审计控制 | 日志防篡改；保留 12 个月 |
| 事件响应 | 72 小时内通报 | — | 响应计划；每年演练 |

### 3.2 设计：三层规则，再加一条流水线

**第一层是 AWS Config 的托管规则。** Config 持续记录资源的配置变化，并拿这些配置去对照规则，产出合规判定。我们选的规则按控制域分组：

| 控制域 | Config 托管规则 |
|---|---|
| MFA 与身份 | `mfa-enabled-for-iam-console-access`、`root-account-mfa-enabled`、`iam-user-mfa-enabled`、`iam-user-no-policies-check`、`iam-policy-no-statements-with-admin-access` |
| 加密 | `encrypted-volumes`、`rds-storage-encrypted`、`s3-default-encryption-kms`、`dynamodb-table-encrypted-kms`、`cmk-backing-key-rotation-enabled`、`kms-cmk-not-scheduled-for-deletion`、`s3-bucket-ssl-requests-only` |
| 日志与保留 | `multi-region-cloudtrail-enabled`、`cloud-trail-encryption-enabled`、`cloud-trail-log-file-validation-enabled`、`cloudtrail-s3-dataevents-enabled`、`s3-bucket-default-lock-enabled` |
| 数据保护 | `s3-bucket-public-read-prohibited`、`guardduty-enabled-centralized`、`securityhub-enabled` |

这些都是 AWS 现成的托管规则。聚合器（aggregator）放在安全账号，所有账号、所有区域的合规数据收拢到一处。

**第二层是合规包（conformance pack）。** 合规包是一组 Config 规则加补救动作，可以作为一个整体部署到整个组织。Config 自带 HIPAA Security 和 PCI DSS 4.0 的样例模板，我们在它的基础上裁剪。有一点要清醒：AWS 自己声明这些样例模板并不保证你符合某个具体标准。Security Hub 这边没有 HIPAA 标准，PCI DSS 标准同时支持 v3.2.1 和 v4.0.1，所以 HIPAA 的证据要靠 Config 加流程文档来攒。我们给每个合规包的合规分数设一条告警线，跌破就通知合规负责人。

**第三层是自定义规则，补托管规则覆盖不到的 GDPR 和 HIPAA 检查。** 举三个例子。

- **日志保留够不够久。** 现成规则只确认桶开了 Object Lock，不校验保留天数。我们写一个 Lambda 规则，读日志归档桶的 Object Lock 配置，保留期不足 2555 天（7 年）就判不合规。
- **个人数据有没有进错区域。** 检查带 `DataClass=PII` 或 `PHI` 标签的资源是否落在获批的欧洲区域，对应 GDPR 的数据驻留。
- **存个人数据的资源有没有打数据分级标签。** 没有标签的资源没法被其他规则识别，直接判不合规。

自定义规则把评估结果用 `PutEvaluations` 交回 Config：

```hcl
resource "aws_config_config_rule" "encrypted_volumes" {
  name = "encrypted-volumes"
  source {
    owner             = "AWS"
    source_identifier = "ENCRYPTED_VOLUMES"
  }
  scope {
    compliance_resource_types = ["AWS::EC2::Volume"]
  }
}

resource "aws_config_config_rule" "log_retention" {
  name = "apex-log-retention-7y"
  source {
    owner             = "CUSTOM_LAMBDA"
    source_identifier = aws_lambda_function.config_log_retention.arn
  }
  depends_on = [aws_lambda_permission.allow_config]
}

resource "aws_config_remediation_configuration" "ebs" {
  config_rule_name = aws_config_config_rule.encrypted_volumes.name
  target_id        = var.encrypt_volume_document
  target_type      = "SSM_DOCUMENT"
  automatic        = true
}
```

第一段是托管规则的写法，`source_identifier` 用大写标识符。第二段把一个 Lambda 挂成规则。第三段给规则配自动修复，`target_id` 填 SSM Automation 文档名，Config 的修复动作靠这些文档执行，默认最多重试 5 次。我们只对低风险项开自动修复，高风险项只告警。

**流水线是预防性的那一半。** Config 是事后发现，问题最好在合并前就拦住。我们用 Checkov 或 OPA 扫 Terraform plan，不合规的合并直接拒绝。

### 3.3 日志保留：一个策略同时照顾三个法规

审计日志的保留期是三个法规差别最大的地方。PCI DSS 10.5.1 要求审计日志至少保留 12 个月，最近 3 个月必须随时可查。HIPAA 要求文档保存 6 年，但没有给审计日志规定具体期限，6 年是我们对“文档”最稳妥的覆盖。GDPR 没有规定任何日志保留期，只有存储限制原则：个人数据的保存不能超过处理目的所需。

我们的策略是保留 7 年，也就是 2555 天，理由是覆盖最长的那个要求，再给取证留余量。落地方式有四步。组织级 CloudTrail 把所有账号的事件写到日志归档账号的 S3 桶；桶开 Object Lock 的 compliance 模式，锁定期内任何用户包括 root 都删不掉；CloudTrail 开启日志文件校验，用 SHA-256 加 RSA 签名防止篡改；桶用 `alias/apex/logs` 这把密钥做 SSE-KMS 加密。生命周期分三层：最近 90 天留在 S3 Standard，满足 PCI 的“3 个月随时可查”；之后转入低频存储；一年以后转归档。

另外，我们是这么处理GDPR 的存储限制，审计日志里会有用户 ID、IP 这类个人数据，保留 7 年的依据是 PCI 和 HIPAA 带来的义务，写进处理活动记录。前提是日志里不能出现 PHI 和卡数据的明文，这一点需要靠应用侧的日志脱敏保证，再用 Amazon Macie 定期扫描 S3 里的敏感数据。

## 四、威胁检测与响应：GuardDuty 负责发现，Lambda 负责第一个动作

### 4.1 SIEM、SOAR 和 GuardDuty 的分工

先明确三个词的职责。SIEM 负责看：收集、聚合、分析各处的安全数据，做关联和异常检测。SOAR 负责做：把人对告警的处置动作编排成自动化流程。GuardDuty 是数据源加检测引擎：它分析 CloudTrail 管理事件、VPC Flow Logs 和 DNS 日志，另外按保护计划开启 S3 数据事件、EKS 审计日志、运行时监控、EBS 恶意软件扫描、RDS 登录活动和 Lambda 网络活动的分析。基础保护不需要部署任何安全软件或基础设施。

我们的分层是这样的：

```mermaid
flowchart LR
    GD["GuardDuty<br/>检测引擎"] --> EB["EventBridge<br/>按严重度分流"]
    EB -->|"High / Critical"| L["Lambda<br/>第一个动作"]
    EB -->|"Medium / Low"| T["工单 / IM"]
    L --> SH["Security Hub<br/>聚合"]
    GD --> SH
    SH --> AT["Athena<br/>SQL 调查"]
```

这张图想说的是：GuardDuty 的 finding 只有一个出口 EventBridge，往下分两条路，高严重度的走 Lambda 做处置，其余的走工单；最后全部汇到 Security Hub 和 Athena，调查的时候只有一处要看。

### 4.2 设计：从 finding 到动作

**GuardDuty 用组织级部署。** 安全账号作为 delegated administrator，统一管理所有成员账号，新账号自动纳入监控。

**EventBridge 按严重度分流。** GuardDuty 把每条 finding 作为事件发到 EventBridge，`source` 是 `aws.guardduty`，`detail-type` 是 `GuardDuty Finding`。同一类型的 finding 在默认 6 小时的窗口内会聚合成一条事件，不会刷屏。finding 的严重度是 1.0 到 10.0 的数值：Low 到 3.9，Medium 到 6.9，High 到 8.9，Critical 到 10.0。我们定三档：Low 只入 Security Hub 和 Athena，每周复盘；Medium 建工单、发 IM，当天处理；High 和 Critical 电话值班，同时让 Lambda 执行遏制。

```hcl
resource "aws_cloudwatch_event_rule" "gd_high" {
  name = "guardduty-high-severity"
  event_pattern = jsonencode({
    source      = ["aws.guardduty"]
    detail-type = ["GuardDuty Finding"]
    detail      = { severity = [{ numeric = [">=", 7] }] }
  })
}

resource "aws_cloudwatch_event_target" "contain" {
  rule = aws_cloudwatch_event_rule.gd_high.name
  arn  = aws_lambda_function.contain.arn
  retry_policy {
    maximum_retry_attempts       = 2
    maximum_event_age_in_seconds = 3600
  }
  dead_letter_config {
    arn = aws_sqs_queue.contain_dlq.arn
  }
}
```

规则匹配的是 `detail.severity` 大于等于 7 的事件。目标配了重试和死信队列：Lambda 执行失败先重试，还不行就进 SQS，由人来看，事件不会悄悄丢掉。另外，S3 的外泄检测依赖 CloudTrail 的 S3 数据事件，所以第三节的 `cloudtrail-s3-dataevents-enabled` 规则必须保持合规，否则这类 finding 根本不会产生。

**Lambda 的第一个动作永远是隔离，不是终止。** 这样做是为了保留取证证据。AWS 对被入侵 EC2 的处置指引是：建一个专门的隔离安全组，把实例原有的安全组全部换掉。我们的响应手册：

| finding 类型 | 例子 | 自动动作 |
|---|---|---|
| EC2 被入侵 | `CryptoCurrency:EC2/BitcoinTool.B`、`Backdoor:EC2/C&CActivity.B` | 换到隔离安全组，打开终止保护 |
| 凭证外泄 | `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` | 给 IAM 用户挂 Deny-all 内联策略，删除 Access Key |
| 数据外泄 | `Exfiltration:S3/MaliciousIPCaller` | 开事件单，通知数据保护负责人，启动 72 小时通报计时 |

表里的类型都是 GuardDuty 现行的 finding 类型。多阶段攻击另有一类 Extended Threat Detection 的 finding，它把跨数据源的攻击序列识别出来，严重度一律是 Critical。

```python
import json
import os

import boto3

ec2 = boto3.client("ec2")
iam = boto3.client("iam")
ISOLATION_SG = os.environ["ISOLATION_SG"]
DENY_ALL = json.dumps({
    "Version": "2012-10-17",
    "Statement": [{"Effect": "Deny", "Action": "*", "Resource": "*"}],
})


def handler(event, context):
    finding = event["detail"]
    resource = finding["resource"]
    if resource.get("instanceDetails"):
        instance_id = resource["instanceDetails"]["instanceId"]
        ec2.modify_instance_attribute(InstanceId=instance_id, Groups=[ISOLATION_SG])
        ec2.modify_instance_attribute(InstanceId=instance_id, DisableApiTermination={"Value": True})
        instance = ec2.describe_instances(InstanceIds=[instance_id])["Reservations"][0]["Instances"][0]
        if [g["GroupId"] for g in instance["SecurityGroups"]] != [ISOLATION_SG]:
            raise RuntimeError(f"{instance_id} is not isolated")
        return {"finding": finding["id"], "action": "isolated", "instance": instance_id}
    if resource.get("accessKeyDetails"):
        key = resource["accessKeyDetails"]
        iam.put_user_policy(UserName=key["userName"], PolicyName="ApexQuarantine", PolicyDocument=DENY_ALL)
        iam.delete_access_key(UserName=key["userName"], AccessKeyId=key["accessKeyId"])
        return {"finding": finding["id"], "action": "quarantined", "user": key["userName"]}
    raise KeyError(f"no containment playbook for finding {finding['id']}")
```

在上述 demo 代码的 finding 的结构里，实例 ID 在 `resource.instanceDetails.instanceId`，IAM 用户名在 `resource.accessKeyDetails.userName`。不认识的资源类型直接抛错，不猜测、不兜底，事件重试失败后进死信队列等人处理。Lambda 的执行角色只有四个动作的权限：`ec2:ModifyInstanceAttribute`、`ec2:DescribeInstances`、`iam:PutUserPolicy`、`iam:DeleteAccessKey`。如果泄露的是角色凭证，做法是给角色挂一条 `AWSRevokeOlderSessions` 内联策略，之前签发的会话和之后大约 30 秒内的会话全部失效。

**自动动作要有刹车。** 我们设定了告警自动化的三道防线：白名单、限流、熔断。白名单是只对上表三类 finding 自动执行，带 `AutoContain=disabled` 标签的核心交易实例永不自动隔离。限流是同一个资源在冷却期内只处置一次。熔断是连续失败就暂停自动处置并告警。

**异常检测分三层。** 行为层的异常交给 GuardDuty 的机器学习模型，比如 IAM 用户的异常行为会出 `PrivilegeEscalation:IAMUser/AnomalousBehavior` 这类 finding。指标层的异常用 CloudWatch Anomaly Detection，它对指标的历史数据建模，自动划出正常区间，我们给它输入控制台登录失败次数、KMS 解密调用量这类指标。规则层的异常用 CloudWatch Logs 的指标过滤器，写一条确定性规则，比如这条匹配控制台登录失败的事件，配上阈值就是一条告警：

```
{ ($.eventName = ConsoleLogin) && ($.errorMessage = "Failed authentication") }
```

**SIEM 层做聚合和调查。** GuardDuty 和 Security Hub 在同一账号同一区域开启后，finding 会自动送进 Security Hub，通常在五分钟内。Security Hub 的自动化规则按条件给新进的 finding 批量改严重度、改工作流状态、加备注，最多 100 条规则。深度调查用 Athena 对 S3 上的 CloudTrail 日志写 SQL，安全事件的时间线靠它拉出来。本地数据中心那边的堡垒机、VPN 设备和 auditd 日志也送进同一个日志归档账号，因为攻击路径经常跨过云的边界。

## Reference


> [1] **AWS: Allows MFA-authenticated IAM users to manage their own credentials on the Security credentials page**: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_my-sec-creds-self-manage.html
>
> [2] **Security best practices in IAM**: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
>
> [3]**Conformance Pack Sample Templates for AWS Config**: https://docs.aws.amazon.com/config/latest/developerguide/conformancepack-sample-templates.html
>
> [4] **Integrating with AWS Security Hub CSPM**: https://docs.aws.amazon.com/guardduty/latest/ug/securityhub-integration.html
