---
description: 从源码同步文档
---

请从源码同步文档：

1. **识别真实来源 (Source of Truth)**

| 来源 | 生成 |
|------|------|
| package.json 脚本 | 可用命令参考 |
| .env.example | 环境变量文档 |
| 路由文件 | API 端点参考 |
| 源码导出 | 公共 API 文档 |
| Dockerfile | 基础设施设置文档 |

2. **生成脚本参考**
!`cat package.json | grep -A 20 '"scripts"'`

3. **生成环境文档**
!`cat .env.example 2>/dev/null || cat .env.template 2>/dev/null || echo "No env template found"`

4. **更新贡献指南**
生成或更新 docs/CONTRIBUTING.md：
- 开发环境设置
- 可用脚本
- 测试流程
- 代码风格

5. **更新运维手册**
生成或更新 docs/RUNBOOK.md：
- 部署步骤
- 健康检查端点
- 常见问题
- 回滚流程

6. **过时检查**
查找 90+ 天未修改的文档文件，与最近代码变更交叉引用。

请生成文档更新报告：
```
文档更新
─────────────
更新: X 个文件
标记: Y 个文件可能过时
跳过: Z 个文件（无变更）
─────────────
```
