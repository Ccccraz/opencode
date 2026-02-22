| name | description |
|------|-------------|
| cloud-infrastructure-security | 部署到云平台、配置基础设施、管理 IAM 策略、设置日志/监控或实现 CI/CD 管道时使用此技能。提供符合最佳实践的云安全检查清单。|

# 云与基础设施安全技能 (Cloud & Infrastructure Security Skill)

此技能确保云基础设施、CI/CD 管道和部署配置遵循安全最佳实践并符合行业标准。

## 何时激活 (When to Activate)

- 部署应用程序到云平台（AWS、Vercel、Railway、Cloudflare）
- 配置 IAM 角色和权限
- 设置 CI/CD 管道
- 实现基础设施即代码（Terraform、CloudFormation）
- 配置日志和监控
- 管理云环境中的密钥
- 设置 CDN 和边缘安全
- 实现灾难恢复和备份策略

## 云安全检查清单 (Cloud Security Checklist)

### 1. IAM 与访问控制 (IAM & Access Control)

#### 最小权限原则 (Principle of Least Privilege)

```yaml
# ✅ 正确：最小权限
iam_role:
  permissions:
    - s3:GetObject  # Only read access
    - s3:ListBucket
  resources:
    - arn:aws:s3:::my-bucket/*  # Specific bucket only

# ❌ 错误：过于宽泛的权限
iam_role:
  permissions:
    - s3:*  # All S3 actions
  resources:
    - "*"  # All resources
```

#### 多因素认证 (MFA - Multi-Factor Authentication)

```bash
# ALWAYS enable MFA for root/admin accounts
aws iam enable-mfa-device \
  --user-name admin \
  --serial-number arn:aws:iam::123456789:mfa/admin \
  --authentication-code1 123456 \
  --authentication-code2 789012
```

#### 验证步骤 (Verification Steps)

- [ ] 生产环境不使用 root 账户
- [ ] 所有特权账户启用 MFA
- [ ] 服务账户使用角色，而非长期凭据
- [ ] IAM 策略遵循最小权限
- [ ] 定期进行访问审查
- [ ] 轮换或删除未使用的凭据

### 2. 密钥管理 (Secrets Management)

#### 云密钥管理器 (Cloud Secrets Managers)

```typescript
// ✅ 正确：使用云密钥管理器
import { SecretsManager } from '@aws-sdk/client-secrets-manager';

const client = new SecretsManager({ region: 'us-east-1' });
const secret = await client.getSecretValue({ SecretId: 'prod/api-key' });
const apiKey = JSON.parse(secret.SecretString).key;

// ❌ 错误：硬编码或仅使用环境变量
const apiKey = process.env.API_KEY; // Not rotated, not audited
```

#### 密钥轮换 (Secrets Rotation)

```bash
# Set up automatic rotation for database credentials
aws secretsmanager rotate-secret \
  --secret-id prod/db-password \
  --rotation-lambda-arn arn:aws:lambda:region:account:function:rotate \
  --rotation-rules AutomaticallyAfterDays=30
```

#### 验证步骤 (Verification Steps)

- [ ] 所有密钥存储在云密钥管理器中（AWS Secrets Manager、Vercel Secrets）
- [ ] 数据库凭据启用自动轮换
- [ ] API 密钥至少每季度轮换
- [ ] 代码、日志或错误消息中没有密钥
- [ ] 密钥访问启用审计日志

### 3. 网络安全 (Network Security)

#### VPC 和防火墙配置 (VPC and Firewall Configuration)

```terraform
# ✅ 正确：受限的安全组
resource "aws_security_group" "app" {
  name = "app-sg"
  
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]  # Internal VPC only
  }
  
  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # Only HTTPS outbound
  }
}

# ❌ 错误：对互联网开放
resource "aws_security_group" "bad" {
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # All ports, all IPs!
  }
}
```

#### 验证步骤 (Verification Steps)

- [ ] 数据库不可公开访问
- [ ] SSH/RDP 端口仅限于 VPN/堡垒机
- [ ] 安全组遵循最小权限
- [ ] 配置了网络 ACL
- [ ] 启用 VPC 流日志

### 4. 日志与监控 (Logging & Monitoring)

#### CloudWatch/日志配置 (CloudWatch/Logging Configuration)

```typescript
// ✅ 正确：全面日志记录
import { CloudWatchLogsClient, CreateLogStreamCommand } from '@aws-sdk/client-cloudwatch-logs';

const logSecurityEvent = async (event: SecurityEvent) => {
  await cloudwatch.putLogEvents({
    logGroupName: '/aws/security/events',
    logStreamName: 'authentication',
    logEvents: [{
      timestamp: Date.now(),
      message: JSON.stringify({
        type: event.type,
        userId: event.userId,
        ip: event.ip,
        result: event.result,
        // Never log sensitive data
      })
    }]
  });
};
```

#### 验证步骤 (Verification Steps)

- [ ] 所有服务启用 CloudWatch/日志
- [ ] 记录失败的身份验证尝试
- [ ] 审计管理员操作
- [ ] 配置日志保留（合规要求 90+ 天）
- [ ] 配置可疑活动警报
- [ ] 日志集中且防篡改

### 5. CI/CD 管道安全 (CI/CD Pipeline Security)

#### 安全管道配置 (Secure Pipeline Configuration)

```yaml
# ✅ 正确：安全的 GitHub Actions 工作流
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read  # Minimal permissions
      
    steps:
      - uses: actions/checkout@v4
      
      # Scan for secrets
      - name: Secret scanning
        uses: trufflesecurity/trufflehog@main
        
      # Dependency audit
      - name: Audit dependencies
        run: npm audit --audit-level=high
        
      # Use OIDC, not long-lived tokens
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
          aws-region: us-east-1
```

#### 供应链安全 (Supply Chain Security)

```json
// package.json - Use lock files and integrity checks
{
  "scripts": {
    "install": "npm ci",  // Use ci for reproducible builds
    "audit": "npm audit --audit-level=moderate",
    "check": "npm outdated"
  }
}
```

#### 验证步骤 (Verification Steps)

- [ ] 使用 OIDC 而非长期凭据
- [ ] 管道中扫描密钥
- [ ] 依赖漏洞扫描
- [ ] 容器镜像扫描（如适用）
- [ ] 强制执行分支保护规则
- [ ] 合并前需要代码审查
- [ ] 强制签名提交

### 6. Cloudflare 与 CDN 安全 (Cloudflare & CDN Security)

#### Cloudflare 安全配置 (Cloudflare Security Configuration)

```typescript
// ✅ 正确：带安全头的 Cloudflare Workers
export default {
  async fetch(request: Request): Promise<Response> {
    const response = await fetch(request);
    
    // Add security headers
    const headers = new Headers(response.headers);
    headers.set('X-Frame-Options', 'DENY');
    headers.set('X-Content-Type-Options', 'nosniff');
    headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
    headers.set('Permissions-Policy', 'geolocation=(), microphone=()');
    
    return new Response(response.body, {
      status: response.status,
      headers
    });
  }
};
```

#### WAF 规则 (WAF Rules)

```bash
# Enable Cloudflare WAF managed rules
# - OWASP Core Ruleset
# - Cloudflare Managed Ruleset
# - Rate limiting rules
# - Bot protection
```

#### 验证步骤 (Verification Steps)

- [ ] 启用带 OWASP 规则的 WAF
- [ ] 配置速率限制
- [ ] 激活 Bot 保护
- [ ] 启用 DDoS 保护
- [ ] 配置安全头
- [ ] 启用 SSL/TLS 严格模式

### 7. 备份与灾难恢复 (Backup & Disaster Recovery)

#### 自动备份 (Automated Backups)

```terraform
# ✅ 正确：自动 RDS 备份
resource "aws_db_instance" "main" {
  allocated_storage     = 20
  engine               = "postgres"
  
  backup_retention_period = 30  # 30 days retention
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"
  
  enabled_cloudwatch_logs_exports = ["postgresql"]
  
  deletion_protection = true  # Prevent accidental deletion
}
```

#### 验证步骤 (Verification Steps)

- [ ] 配置自动每日备份
- [ ] 备份保留满足合规要求
- [ ] 启用时间点恢复
- [ ] 每季度执行备份测试
- [ ] 灾难恢复计划已文档化
- [ ] 定义并测试 RPO 和 RTO

## 部署前云安全检查清单 (Pre-Deployment Cloud Security Checklist)

在任何生产云部署之前：

- [ ] **IAM**：不使用 root 账户，启用 MFA，最小权限策略
- [ ] **Secrets**：所有密钥在云密钥管理器中并启用轮换
- [ ] **Network**：安全组受限，无公共数据库
- [ ] **Logging**：启用 CloudWatch/日志并设置保留
- [ ] **Monitoring**：配置异常警报
- [ ] **CI/CD**：OIDC 认证，密钥扫描，依赖审计
- [ ] **CDN/WAF**：启用带 OWASP 规则的 Cloudflare WAF
- [ ] **Encryption**：静态和传输中数据加密
- [ ] **Backups**：自动备份并测试恢复
- [ ] **Compliance**：满足 GDPR/HIPAA 要求（如适用）
- [ ] **Documentation**：基础设施已文档化，运行手册已创建
- [ ] **Incident Response**：安全事件计划已就位

## 常见云安全错误配置 (Common Cloud Security Misconfigurations)

### S3 存储桶暴露 (S3 Bucket Exposure)

```bash
# ❌ 错误：公共存储桶
aws s3api put-bucket-acl --bucket my-bucket --acl public-read

# ✅ 正确：带特定访问的私有存储桶
aws s3api put-bucket-acl --bucket my-bucket --acl private
aws s3api put-bucket-policy --bucket my-bucket --policy file://policy.json
```

### RDS 公共访问 (RDS Public Access)

```terraform
# ❌ 错误
resource "aws_db_instance" "bad" {
  publicly_accessible = true  # NEVER do this!
}

# ✅ 正确
resource "aws_db_instance" "good" {
  publicly_accessible = false
  vpc_security_group_ids = [aws_security_group.db.id]
}
```

## 资源 (Resources)

- [AWS Security Best Practices](https://aws.amazon.com/security/best-practices/)
- [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services)
- [Cloudflare Security Documentation](https://developers.cloudflare.com/security/)
- [OWASP Cloud Security](https://owasp.org/www-project-cloud-security/)
- [Terraform Security Best Practices](https://www.terraform.io/docs/cloud/guides/recommended-practices/)

**记住**：云错误配置是数据泄露的主要原因。一个暴露的 S3 存储桶或过于宽松的 IAM 策略可能危及整个基础设施。始终遵循最小权限原则和纵深防御。
