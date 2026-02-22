---
description: 分析代码库结构生成架构文档
---

请分析代码库结构并生成架构文档：

1. **扫描项目结构**
- 识别项目类型（monorepo、单应用、库、微服务）
- 查找所有源码目录（src/, lib/, app/, packages/）
- 找到入口点（main.ts, index.ts, app.py, main.go 等）

2. **生成 Codemaps**
创建或更新以下文件（放在 docs/CODEMAPS/ 或 .reports/codemaps/）：

| 文件 | 内容 |
|------|------|
| architecture.md | 高层系统图、服务边界、数据流 |
| backend.md | API 路由、中间件链、service→repository 映射 |
| frontend.md | 页面树、组件层级、状态管理流 |
| data.md | 数据库表、关系、迁移历史 |
| dependencies.md | 外部服务、第三方集成、共享库 |

3. **格式要求**
- 每个 codemap 保持精简（<1000 tokens）
- 优先文件路径和函数签名
- 使用 ASCII 图表示数据流

4. **添加元数据**
在每个 codemap 顶部添加：
```
<!-- Generated: YYYY-MM-DD | Files scanned: N | Token estimate: ~XXX -->
```

请生成代码库的架构文档。
