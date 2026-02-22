---
description: Go 代码审查 - 惯用模式、并发安全、错误处理
agent: go-reviewer
subtask: true
---

请对 Go 代码进行全面审查：

1. **识别 Go 变更**
!`git diff --name-only HEAD | grep '\.go$'`

2. **运行静态分析**
!`go vet ./... 2>&1`
!`staticcheck ./... 2>&1 || echo "staticcheck not installed"`

3. **检查类别**

CRITICAL（必须修复）：
- SQL/命令注入漏洞
- 竞态条件 (Race Conditions)
- Goroutine 泄漏
- 硬编码凭证
- 不安全指针使用

HIGH（应该修复）：
- 缺少错误上下文包装
- Panic 而非错误返回
- Context 未传递
- 未缓冲通道导致死锁

MEDIUM（考虑）：
- 非惯用代码模式
- 缺少导出函数的 godoc 注释
- 字符串拼接效率低

4. **生成报告**
按严重程度分组问题，提供修复建议。

请对已修改的 Go 文件进行全面审查。
