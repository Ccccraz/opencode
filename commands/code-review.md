---
description: 代码质量与安全性审查
agent: code-reviewer
subtask: true
---

请对当前未提交的代码变更进行全面审查：

!`git diff --name-only HEAD`

请检查以下内容：

**安全性问题 (CRITICAL)**：
- 硬编码凭证、API 密钥、令牌
- SQL 注入、XSS 漏洞
- 缺少输入验证

**代码质量 (HIGH)**：
- 函数 > 50 行
- 文件 > 800 行
- 嵌套深度 > 4 层
- 缺少错误处理
- console.log 语句

**最佳实践 (MEDIUM)**：
- 直接修改模式（应使用不可变）
- 缺少新代码的测试

请按严重程度分组报告发现的问题，并提供修复建议。
