# Agent Orchestration

## 目标

为常见工程任务提供标准化 agent 选择与触发策略，减少决策成本。

## Agent 能力矩阵

- `planner`: 实现规划（复杂功能、重构）
- `architect`: 架构设计（系统级决策）
- `tdd-guide`: 测试驱动（新功能、Bug 修复）
- `code-reviewer`: 代码审查（写完即审）
- `security-reviewer`: 安全审查（提交前、敏感改动）
- `build-error-resolver`: 构建错误修复
- `e2e-runner`: 关键流程 E2E
- `refactor-cleaner`: 死码清理与整洁化
- `doc-updater`: 文档与 codemap 维护
- `go-reviewer`: Go 代码审查
- `go-build-resolver`: Go 构建与 vet 问题修复
- `database-reviewer`: SQL 与 schema 优化

## MUST: 立即触发规则

1. 复杂功能请求 -> `planner`
2. 代码刚写/修改 -> `code-reviewer`
3. Bug 修复或新功能 -> `tdd-guide`
4. 架构决策 -> `architect`
