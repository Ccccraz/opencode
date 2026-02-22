---
name: ecc-api-design
description: REST API 设计模式，包括资源命名、状态码、分页、过滤、错误响应、版本控制和生产 API 速率限制
---

# API 设计模式 (API Design Patterns)

设计一致、开发者友好 REST API 的约定和最佳实践。

## 何时激活 (When to Activate)

- 设计新的 API 端点
- 审查现有 API 合约
- 添加分页、过滤或排序
- 实现 API 错误处理
- 规划 API 版本控制策略
- 构建面向公众或合作伙伴的 API

## 资源设计 (Resource Design)

### URL 结构 (URL Structure)

```
# Resources are nouns, plural, lowercase, kebab-case
GET    /api/v1/users
GET    /api/v1/users/:id
POST   /api/v1/users
PUT    /api/v1/users/:id
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id

# Sub-resources for relationships
GET    /api/v1/users/:id/orders
POST   /api/v1/users/:id/orders

# Actions that don't map to CRUD (use verbs sparingly)
POST   /api/v1/orders/:id/cancel
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
```

### 命名规则 (Naming Rules)

```
# 正确
/api/v1/team-members          # kebab-case for multi-word resources
/api/v1/orders?status=active  # query params for filtering
/api/v1/users/123/orders      # nested resources for ownership

# 错误
/api/v1/getUsers              # URL 中使用动词
/api/v1/user                  # 单数（使用复数）
/api/v1/team_members          # URL 中使用 snake_case
/api/v1/users/123/getOrders   # 嵌套资源中使用动词
```

## HTTP 方法和状态码 (HTTP Methods and Status Codes)

### 方法语义 (Method Semantics)

| Method | 幂等 (Idempotent) | 安全 (Safe) | 用途 |
|--------|-----------|------|---------|
| GET | Yes | Yes | 检索资源 |
| POST | No | No | 创建资源，触发操作 |
| PUT | Yes | No | 完全替换资源 |
| PATCH | No* | No | 部分更新资源 |
| DELETE | Yes | No | 删除资源 |

*PATCH 可以通过正确实现变为幂等

### 状态码参考 (Status Code Reference)

```
# 成功 (Success)
200 OK                    — GET, PUT, PATCH (with response body)
201 Created               — POST (include Location header)
204 No Content            — DELETE, PUT (no response body)

# 客户端错误 (Client Errors)
400 Bad Request           — 验证失败，格式错误的 JSON
401 Unauthorized          — 缺少或无效的身份验证
403 Forbidden             — 已认证但未授权
404 Not Found             — 资源不存在
409 Conflict              — 重复条目，状态冲突
422 Unprocessable Entity  — 语义无效（有效 JSON，错误数据）
429 Too Many Requests     — 超出速率限制

# 服务器错误 (Server Errors)
500 Internal Server Error — 意外失败（永不暴露详情）
502 Bad Gateway           — 上游服务失败
503 Service Unavailable   — 临时过载，包含 Retry-After
```

### 常见错误 (Common Mistakes)

```
# 错误：所有情况都返回 200
{ "status": 200, "success": false, "error": "Not found" }

# 正确：语义化使用 HTTP 状态码
HTTP/1.1 404 Not Found
{ "error": { "code": "not_found", "message": "User not found" } }

# 错误：验证错误返回 500
# 正确：使用 400 或 422 并带字段级详情

# 错误：创建资源返回 200
# 正确：返回 201 并带 Location header
HTTP/1.1 201 Created
Location: /api/v1/users/abc-123
```

## 响应格式 (Response Format)

### 成功响应 (Success Response)

```json
{
  "data": {
    "id": "abc-123",
    "email": "alice@example.com",
    "name": "Alice",
    "created_at": "2025-01-15T10:30:00Z"
  }
}
```

### 集合响应（带分页）(Collection Response with Pagination)

```json
{
  "data": [
    { "id": "abc-123", "name": "Alice" },
    { "id": "def-456", "name": "Bob" }
  ],
  "meta": {
    "total": 142,
    "page": 1,
    "per_page": 20,
    "total_pages": 8
  },
  "links": {
    "self": "/api/v1/users?page=1&per_page=20",
    "next": "/api/v1/users?page=2&per_page=20",
    "last": "/api/v1/users?page=8&per_page=20"
  }
}
```

### 错误响应 (Error Response)

```json
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address",
        "code": "invalid_format"
      },
      {
        "field": "age",
        "message": "Must be between 0 and 150",
        "code": "out_of_range"
      }
    ]
  }
}
```

### 响应信封变体 (Response Envelope Variants)

```typescript
// Option A: 带数据包装的信封（推荐用于公共 API）
interface ApiResponse<T> {
  data: T;
  meta?: PaginationMeta;
  links?: PaginationLinks;
}

interface ApiError {
  error: {
    code: string;
    message: string;
    details?: FieldError[];
  };
}

// Option B: 扁平响应（更简单，常用于内部 API）
// 成功：直接返回资源
// 错误：返回错误对象
// 通过 HTTP 状态码区分
```

## 分页 (Pagination)

### 基于偏移量（简单）(Offset-Based)

```
GET /api/v1/users?page=2&per_page=20

# Implementation
SELECT * FROM users
ORDER BY created_at DESC
LIMIT 20 OFFSET 20;
```

**优点：** 易于实现，支持"跳转到第 N 页"
**缺点：** 大偏移量时慢（OFFSET 100000），并发插入时不一致

### 基于游标（可扩展）(Cursor-Based)

```
GET /api/v1/users?cursor=eyJpZCI6MTIzfQ&limit=20

# Implementation
SELECT * FROM users
WHERE id > :cursor_id
ORDER BY id ASC
LIMIT 21;  -- fetch one extra to determine has_next
```

```json
{
  "data": [...],
  "meta": {
    "has_next": true,
    "next_cursor": "eyJpZCI6MTQzfQ"
  }
}
```

**优点：** 无论位置如何性能一致，并发插入时稳定
**缺点：** 无法跳转到任意页面，游标不透明

### 何时使用哪种 (When to Use Which)

| 用例 | 分页类型 |
|----------|----------------|
| 管理仪表板，小数据集（<10K） | Offset |
| 无限滚动，feeds，大数据集 | Cursor |
| 公共 API | Cursor（默认）带 offset（可选） |
| 搜索结果 | Offset（用户期望页码） |

## 过滤、排序和搜索 (Filtering, Sorting, and Search)

### 过滤 (Filtering)

```
# 简单相等
GET /api/v1/orders?status=active&customer_id=abc-123

# 比较运算符（使用括号表示法）
GET /api/v1/products?price[gte]=10&price[lte]=100
GET /api/v1/orders?created_at[after]=2025-01-01

# 多个值（逗号分隔）
GET /api/v1/products?category=electronics,clothing

# 嵌套字段（点表示法）
GET /api/v1/orders?customer.country=US
```

### 排序 (Sorting)

```
# 单字段（前缀 - 表示降序）
GET /api/v1/products?sort=-created_at

# 多字段（逗号分隔）
GET /api/v1/products?sort=-featured,price,-created_at
```

### 全文搜索 (Full-Text Search)

```
# 搜索查询参数
GET /api/v1/products?q=wireless+headphones

# 字段特定搜索
GET /api/v1/users?email=alice
```

### 稀疏字段集 (Sparse Fieldsets)

```
# 仅返回指定字段（减少负载）
GET /api/v1/users?fields=id,name,email
GET /api/v1/orders?fields=id,total,status&include=customer.name
```

## 认证与授权 (Authentication and Authorization)

### 基于令牌的认证 (Token-Based Auth)

```
# Bearer token in Authorization header
GET /api/v1/users
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

# API key (for server-to-server)
GET /api/v1/data
X-API-Key: sk_live_abc123
```

### 授权模式 (Authorization Patterns)

```typescript
// 资源级别：检查所有权
app.get("/api/v1/orders/:id", async (req, res) => {
  const order = await Order.findById(req.params.id);
  if (!order) return res.status(404).json({ error: { code: "not_found" } });
  if (order.userId !== req.user.id) return res.status(403).json({ error: { code: "forbidden" } });
  return res.json({ data: order });
});

// 基于角色：检查权限
app.delete("/api/v1/users/:id", requireRole("admin"), async (req, res) => {
  await User.delete(req.params.id);
  return res.status(204).send();
});
```

## 速率限制 (Rate Limiting)

### Headers

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000

# When exceeded
HTTP/1.1 429 Too Many Requests
Retry-After: 60
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Try again in 60 seconds."
  }
}
```

### 速率限制层级 (Rate Limit Tiers)

| 层级 | 限制 | 窗口 | 用例 |
|------|-------|--------|----------|
| Anonymous | 30/min | Per IP | 公共端点 |
| Authenticated | 100/min | Per user | 标准 API 访问 |
| Premium | 1000/min | Per API key | 付费 API 计划 |
| Internal | 10000/min | Per service | 服务间调用 |

## 版本控制 (Versioning)

### URL 路径版本控制（推荐）

```
/api/v1/users
/api/v2/users
```

**优点：** 明确，易于路由，可缓存
**缺点：** 版本间 URL 变化

### Header 版本控制

```
GET /api/users
Accept: application/vnd.myapp.v2+json
```

**优点：** 干净的 URL
**缺点：** 更难测试，容易忘记

### 版本控制策略 (Versioning Strategy)

```
1. Start with /api/v1/ — don't version until you need to
2. Maintain at most 2 active versions (current + previous)
3. Deprecation timeline:
   - Announce deprecation (6 months notice for public APIs)
   - Add Sunset header: Sunset: Sat, 01 Jan 2026 00:00:00 GMT
   - Return 410 Gone after sunset date
4. Non-breaking changes don't need a new version:
   - Adding new fields to responses
   - Adding new optional query parameters
   - Adding new endpoints
5. Breaking changes require a new version:
   - Removing or renaming fields
   - Changing field types
   - Changing URL structure
   - Changing authentication method
```

## 实现模式 (Implementation Patterns)

### TypeScript (Next.js API Route)

```typescript
import { z } from "zod";
import { NextRequest, NextResponse } from "next/server";

const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
});

export async function POST(req: NextRequest) {
  const body = await req.json();
  const parsed = createUserSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({
      error: {
        code: "validation_error",
        message: "Request validation failed",
        details: parsed.error.issues.map(i => ({
          field: i.path.join("."),
          message: i.message,
          code: i.code,
        })),
      },
    }, { status: 422 });
  }

  const user = await createUser(parsed.data);

  return NextResponse.json(
    { data: user },
    {
      status: 201,
      headers: { Location: `/api/v1/users/${user.id}` },
    },
  );
}
```

### Python (Django REST Framework)

```python
from rest_framework import serializers, viewsets, status
from rest_framework.response import Response

class CreateUserSerializer(serializers.Serializer):
    email = serializers.EmailField()
    name = serializers.CharField(max_length=100)

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["id", "email", "name", "created_at"]

class UserViewSet(viewsets.ModelViewSet):
    serializer_class = UserSerializer
    permission_classes = [IsAuthenticated]

    def get_serializer_class(self):
        if self.action == "create":
            return CreateUserSerializer
        return UserSerializer

    def create(self, request):
        serializer = CreateUserSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = UserService.create(**serializer.validated_data)
        return Response(
            {"data": UserSerializer(user).data},
            status=status.HTTP_201_CREATED,
            headers={"Location": f"/api/v1/users/{user.id}"},
        )
```

### Go (net/http)

```go
func (h *UserHandler) CreateUser(w http.ResponseWriter, r *http.Request) {
    var req CreateUserRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        writeError(w, http.StatusBadRequest, "invalid_json", "Invalid request body")
        return
    }

    if err := req.Validate(); err != nil {
        writeError(w, http.StatusUnprocessableEntity, "validation_error", err.Error())
        return
    }

    user, err := h.service.Create(r.Context(), req)
    if err != nil {
        switch {
        case errors.Is(err, domain.ErrEmailTaken):
            writeError(w, http.StatusConflict, "email_taken", "Email already registered")
        default:
            writeError(w, http.StatusInternalServerError, "internal_error", "Internal error")
        }
        return
    }

    w.Header().Set("Location", fmt.Sprintf("/api/v1/users/%s", user.ID))
    writeJSON(w, http.StatusCreated, map[string]any{"data": user})
}
```

## API 设计检查清单 (API Design Checklist)

Before shipping a new endpoint:

- [ ] 资源 URL 遵循命名约定（复数、kebab-case、无动词）
- [ ] 使用正确的 HTTP 方法（GET 用于读取，POST 用于创建等）
- [ ] 返回适当的状态码（不是所有情况都返回 200）
- [ ] 使用 schema 验证输入（Zod, Pydantic, Bean Validation）
- [ ] 错误响应遵循标准格式，包含代码和消息
- [ ] 列表端点实现分页（游标或偏移）
- [ ] 需要认证（或明确标记为公共）
- [ ] 检查授权（用户只能访问自己的资源）
- [ ] 配置速率限制
- [ ] 响应不泄露内部详情（堆栈跟踪、SQL 错误）
- [ ] 与现有端点命名一致（camelCase vs snake_case）
- [ ] 已文档化（OpenAPI/Swagger spec 已更新）
