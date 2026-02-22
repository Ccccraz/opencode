# OpenCode Runtime

## 目标

定义 OpenCode 环境下需要人工补齐的执行动作与标准命令入口。

## MUST: 编写/修改代码后

- [ ] 运行 `prettier --write <file>` 格式化 JS/TS 文件
- [ ] 运行 `npx tsc --noEmit` 检查 TypeScript 错误
- [ ] 检查并移除 `console.log`

## MUST: 提交前

- [ ] 手动执行安全检查
- [ ] 确认无密钥泄露
- [ ] 运行完整测试套件

## 可用命令

- `/plan`: Create implementation plan
- `/tdd`: Enforce TDD workflow
- `/code-review`: Review code changes
- `/security`: Run security review
- `/build-fix`: Fix build errors
- `/e2e`: Generate E2E tests
- `/refactor-clean`: Remove dead code
- `/orchestrate`: Multi-agent workflow
