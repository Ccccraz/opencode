---
name: ecc-security-review
description: 添加身份验证、处理用户输入、使用密钥、创建 API 端点或实现支付/敏感功能时使用此技能。提供全面的安全检查清单和模式。(Use this skill when adding authentication, handling user input, working with secrets, creating API endpoints, or implementing payment/sensitive features. Provides comprehensive security checklist and patterns.)
---

# Security Review Skill (安全审查技能)

此技能确保所有代码遵循安全最佳实践并识别潜在漏洞。This skill ensures all code follows security best practices and identifies potential vulnerabilities.

## When to Activate (何时激活)

- 实现身份验证或授权 (Implementing authentication or authorization)
- 处理用户输入或文件上传 (Handling user input or file uploads)
- 创建新的 API 端点 (Creating new API endpoints)
- 使用密钥或凭据 (Working with secrets or credentials)
- 实现支付功能 (Implementing payment features)
- 存储或传输敏感数据 (Storing or transmitting sensitive data)
- 集成第三方 API (Integrating third-party APIs)

## Security Checklist (安全检查清单)

### 1. Secrets Management (密钥管理)

#### ❌ NEVER Do This (禁止这样做)
```typescript
const apiKey = "sk-proj-xxxxx"  // Hardcoded secret
const dbPassword = "password123" // In source code
```

#### ✅ ALWAYS Do This (应该这样做)
```typescript
const apiKey = process.env.OPENAI_API_KEY
const dbUrl = process.env.DATABASE_URL

// Verify secrets exist
if (!apiKey) {
  throw new Error('OPENAI_API_KEY not configured')
}
```

#### Verification Steps (验证步骤)
- [ ] No hardcoded API keys, tokens, or passwords (无硬编码的 API 密钥、令牌或密码)
- [ ] All secrets in environment variables (所有密钥在环境变量中)
- [ ] `.env.local` in .gitignore (.env.local 在 .gitignore 中)
- [ ] No secrets in git history (git 历史中无密钥)
- [ ] Production secrets in hosting platform (Vercel, Railway) (生产环境密钥在托管平台)

### 2. Input Validation (输入验证)

#### Always Validate User Input (始终验证用户输入)
```typescript
import { z } from 'zod'

// Define validation schema
const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150)
})

// Validate before processing
export async function createUser(input: unknown) {
  try {
    const validated = CreateUserSchema.parse(input)
    return await db.users.create(validated)
  } catch (error) {
    if (error instanceof z.ZodError) {
      return { success: false, errors: error.errors }
    }
    throw error
  }
}
```

#### File Upload Validation (文件上传验证)
```typescript
function validateFileUpload(file: File) {
  // Size check (5MB max)
  const maxSize = 5 * 1024 * 1024
  if (file.size > maxSize) {
    throw new Error('File too large (max 5MB)')
  }

  // Type check
  const allowedTypes = ['image/jpeg', 'image/png', 'image/gif']
  if (!allowedTypes.includes(file.type)) {
    throw new Error('Invalid file type')
  }

  // Extension check
  const allowedExtensions = ['.jpg', '.jpeg', '.png', '.gif']
  const extension = file.name.toLowerCase().match(/\.[^.]+$/)?.[0]
  if (!extension || !allowedExtensions.includes(extension)) {
    throw new Error('Invalid file extension')
  }

  return true
}
```

#### Verification Steps (验证步骤)
- [ ] All user inputs validated with schemas (所有用户输入使用模式验证)
- [ ] File uploads restricted (size, type, extension) (文件上传受限（大小、类型、扩展名）)
- [ ] No direct use of user input in queries (查询中不直接使用用户输入)
- [ ] Whitelist validation (not blacklist) (白名单验证（非黑名单）)
- [ ] Error messages don't leak sensitive info (错误消息不泄露敏感信息)

### 3. SQL Injection Prevention (SQL 注入防护)

#### ❌ NEVER Concatenate SQL (禁止拼接 SQL)
```typescript
// DANGEROUS - SQL Injection vulnerability
const query = `SELECT * FROM users WHERE email = '${userEmail}'`
await db.query(query)
```

#### ✅ ALWAYS Use Parameterized Queries (始终使用参数化查询)
```typescript
// Safe - parameterized query
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('email', userEmail)

// Or with raw SQL
await db.query(
  'SELECT * FROM users WHERE email = $1',
  [userEmail]
)
```

#### Verification Steps (验证步骤)
- [ ] All database queries use parameterized queries (所有数据库查询使用参数化查询)
- [ ] No string concatenation in SQL (SQL 中无字符串拼接)
- [ ] ORM/query builder used correctly (正确使用 ORM/查询构建器)
- [ ] Supabase queries properly sanitized (Supabase 查询正确清理)

### 4. Authentication & Authorization (身份验证与授权)

#### JWT Token Handling (JWT 令牌处理)
```typescript
// ❌ WRONG: localStorage (vulnerable to XSS)
localStorage.setItem('token', token)

// ✅ CORRECT: httpOnly cookies
res.setHeader('Set-Cookie',
  `token=${token}; HttpOnly; Secure; SameSite=Strict; Max-Age=3600`)
```

#### Authorization Checks (授权检查)
```typescript
export async function deleteUser(userId: string, requesterId: string) {
  // ALWAYS verify authorization first
  const requester = await db.users.findUnique({
    where: { id: requesterId }
  })

  if (requester.role !== 'admin') {
    return NextResponse.json(
      { error: 'Unauthorized' },
      { status: 403 }
    )
  }

  // Proceed with deletion
  await db.users.delete({ where: { id: userId } })
}
```

#### Row Level Security (Supabase) (行级安全（Supabase）)
```sql
-- Enable RLS on all tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Users can only view their own data
CREATE POLICY "Users view own data"
  ON users FOR SELECT
  USING (auth.uid() = id);

-- Users can only update their own data
CREATE POLICY "Users update own data"
  ON users FOR UPDATE
  USING (auth.uid() = id);
```

#### Verification Steps (验证步骤)
- [ ] Tokens stored in httpOnly cookies (not localStorage) (令牌存储在 httpOnly cookies 中（非 localStorage）)
- [ ] Authorization checks before sensitive operations (敏感操作前进行授权检查)
- [ ] Row Level Security enabled in Supabase (Supabase 启用行级安全)
- [ ] Role-based access control implemented (实现基于角色的访问控制)
- [ ] Session management secure (会话管理安全)

### 5. XSS Prevention (XSS 防护)

#### Sanitize HTML (清理 HTML)
```typescript
import DOMPurify from 'isomorphic-dompurify'

// ALWAYS sanitize user-provided HTML
function renderUserContent(html: string) {
  const clean = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p'],
    ALLOWED_ATTR: []
  })
  return <div dangerouslySetInnerHTML={{ __html: clean }} />
}
```

#### Content Security Policy (内容安全策略)
```typescript
// next.config.js
const securityHeaders = [
  {
    key: 'Content-Security-Policy',
    value: `
      default-src 'self';
      script-src 'self' 'unsafe-eval' 'unsafe-inline';
      style-src 'self' 'unsafe-inline';
      img-src 'self' data: https:;
      font-src 'self';
      connect-src 'self' https://api.example.com;
    `.replace(/\s{2,}/g, ' ').trim()
  }
]
```

#### Verification Steps (验证步骤)
- [ ] User-provided HTML sanitized (用户提供的 HTML 已清理)
- [ ] CSP headers configured (配置 CSP 头)
- [ ] No unvalidated dynamic content rendering (无未验证的动态内容渲染)
- [ ] React's built-in XSS protection used (使用 React 内置 XSS 防护)

### 6. CSRF Protection (CSRF 防护)

#### CSRF Tokens (CSRF 令牌)
```typescript
import { csrf } from '@/lib/csrf'

export async function POST(request: Request) {
  const token = request.headers.get('X-CSRF-Token')

  if (!csrf.verify(token)) {
    return NextResponse.json(
      { error: 'Invalid CSRF token' },
      { status: 403 }
    )
  }

  // Process request
}
```

#### SameSite Cookies (SameSite Cookies)
```typescript
res.setHeader('Set-Cookie',
  `session=${sessionId}; HttpOnly; Secure; SameSite=Strict`)
```

#### Verification Steps (验证步骤)
- [ ] CSRF tokens on state-changing operations (状态变更操作使用 CSRF 令牌)
- [ ] SameSite=Strict on all cookies (所有 cookies 使用 SameSite=Strict)
- [ ] Double-submit cookie pattern implemented (实现双重提交 cookie 模式)

### 7. Rate Limiting (速率限制)

#### API Rate Limiting (API 速率限制)
```typescript
import rateLimit from 'express-rate-limit'

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many requests'
})

// Apply to routes
app.use('/api/', limiter)
```

#### Expensive Operations (昂贵操作)
```typescript
// Aggressive rate limiting for searches
const searchLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 10, // 10 requests per minute
  message: 'Too many search requests'
})

app.use('/api/search', searchLimiter)
```

#### Verification Steps (验证步骤)
- [ ] Rate limiting on all API endpoints (所有 API 端点启用速率限制)
- [ ] Stricter limits on expensive operations (对昂贵操作设置更严格限制)
- [ ] IP-based rate limiting (基于 IP 的速率限制)
- [ ] User-based rate limiting (authenticated) (基于用户的速率限制（已认证）)

### 8. Sensitive Data Exposure (敏感数据泄露)

#### Logging (日志记录)
```typescript
// ❌ WRONG: Logging sensitive data
console.log('User login:', { email, password })
console.log('Payment:', { cardNumber, cvv })

// ✅ CORRECT: Redact sensitive data
console.log('User login:', { email, userId })
console.log('Payment:', { last4: card.last4, userId })
```

#### Error Messages (错误消息)
```typescript
// ❌ WRONG: Exposing internal details
catch (error) {
  return NextResponse.json(
    { error: error.message, stack: error.stack },
    { status: 500 }
  )
}

// ✅ CORRECT: Generic error messages
catch (error) {
  console.error('Internal error:', error)
  return NextResponse.json(
    { error: 'An error occurred. Please try again.' },
    { status: 500 }
  )
}
```

#### Verification Steps (验证步骤)
- [ ] No passwords, tokens, or secrets in logs (日志中无密码、令牌或密钥)
- [ ] Error messages generic for users (用户看到的错误消息是通用的)
- [ ] Detailed errors only in server logs (详细错误仅在服务器日志中)
- [ ] No stack traces exposed to users (不向用户暴露堆栈跟踪)

### 9. Blockchain Security (Solana) (区块链安全（Solana）)

#### Wallet Verification (钱包验证)
```typescript
import { verify } from '@solana/web3.js'

async function verifyWalletOwnership(
  publicKey: string,
  signature: string,
  message: string
) {
  try {
    const isValid = verify(
      Buffer.from(message),
      Buffer.from(signature, 'base64'),
      Buffer.from(publicKey, 'base64')
    )
    return isValid
  } catch (error) {
    return false
  }
}
```

#### Transaction Verification (交易验证)
```typescript
async function verifyTransaction(transaction: Transaction) {
  // Verify recipient
  if (transaction.to !== expectedRecipient) {
    throw new Error('Invalid recipient')
  }

  // Verify amount
  if (transaction.amount > maxAmount) {
    throw new Error('Amount exceeds limit')
  }

  // Verify user has sufficient balance
  const balance = await getBalance(transaction.from)
  if (balance < transaction.amount) {
    throw new Error('Insufficient balance')
  }

  return true
}
```

#### Verification Steps (验证步骤)
- [ ] Wallet signatures verified (钱包签名已验证)
- [ ] Transaction details validated (交易详情已验证)
- [ ] Balance checks before transactions (交易前进行余额检查)
- [ ] No blind transaction signing (无盲目交易签名)

### 10. Dependency Security (依赖安全)

#### Regular Updates (定期更新)
```bash
# Check for vulnerabilities
npm audit

# Fix automatically fixable issues
npm audit fix

# Update dependencies
npm update

# Check for outdated packages
npm outdated
```

#### Lock Files (锁文件)
```bash
# ALWAYS commit lock files
git add package-lock.json

# Use in CI/CD for reproducible builds
npm ci  # Instead of npm install
```

#### Verification Steps (验证步骤)
- [ ] Dependencies up to date (依赖是最新的)
- [ ] No known vulnerabilities (npm audit clean) (无已知漏洞（npm audit clean）)
- [ ] Lock files committed (锁文件已提交)
- [ ] Dependabot enabled on GitHub (GitHub 启用 Dependabot)
- [ ] Regular security updates (定期安全更新)

## Security Testing (安全测试)

### Automated Security Tests (自动化安全测试)
```typescript
// Test authentication
test('requires authentication', async () => {
  const response = await fetch('/api/protected')
  expect(response.status).toBe(401)
})

// Test authorization
test('requires admin role', async () => {
  const response = await fetch('/api/admin', {
    headers: { Authorization: `Bearer ${userToken}` }
  })
  expect(response.status).toBe(403)
})

// Test input validation
test('rejects invalid input', async () => {
  const response = await fetch('/api/users', {
    method: 'POST',
    body: JSON.stringify({ email: 'not-an-email' })
  })
  expect(response.status).toBe(400)
})

// Test rate limiting
test('enforces rate limits', async () => {
  const requests = Array(101).fill(null).map(() =>
    fetch('/api/endpoint')
  )

  const responses = await Promise.all(requests)
  const tooManyRequests = responses.filter(r => r.status === 429)

  expect(tooManyRequests.length).toBeGreaterThan(0)
})
```

## Pre-Deployment Security Checklist (部署前安全检查清单)

Before ANY production deployment (在任何生产部署之前):

- [ ] **Secrets**: No hardcoded secrets, all in env vars (密钥: 无硬编码密钥，全部在环境变量中)
- [ ] **Input Validation**: All user inputs validated (输入验证: 所有用户输入已验证)
- [ ] **SQL Injection**: All queries parameterized (SQL 注入: 所有查询已参数化)
- [ ] **XSS**: User content sanitized (XSS: 用户内容已清理)
- [ ] **CSRF**: Protection enabled (CSRF: 防护已启用)
- [ ] **Authentication**: Proper token handling (身份验证: 正确的令牌处理)
- [ ] **Authorization**: Role checks in place (授权: 角色检查已到位)
- [ ] **Rate Limiting**: Enabled on all endpoints (速率限制: 所有端点已启用)
- [ ] **HTTPS**: Enforced in production (HTTPS: 生产环境强制使用)
- [ ] **Security Headers**: CSP, X-Frame-Options configured (安全头: CSP、X-Frame-Options 已配置)
- [ ] **Error Handling**: No sensitive data in errors (错误处理: 错误中无敏感数据)
- [ ] **Logging**: No sensitive data logged (日志记录: 无敏感数据记录)
- [ ] **Dependencies**: Up to date, no vulnerabilities (依赖: 最新，无漏洞)
- [ ] **Row Level Security**: Enabled in Supabase (行级安全: Supabase 已启用)
- [ ] **CORS**: Properly configured (CORS: 正确配置)
- [ ] **File Uploads**: Validated (size, type) (文件上传: 已验证（大小、类型）)
- [ ] **Wallet Signatures**: Verified (if blockchain) (钱包签名: 已验证（如果是区块链）)

## Resources (资源)

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Next.js Security](https://nextjs.org/docs/security)
- [Supabase Security](https://supabase.com/docs/guides/auth)
- [Web Security Academy](https://portswigger.net/web-security)

---

**Remember**: Security is not optional. One vulnerability can compromise the entire platform. When in doubt, err on the side of caution. (记住: 安全不是可选的。一个漏洞可能危及整个平台。如有疑问，请谨慎行事。)
