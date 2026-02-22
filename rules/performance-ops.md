# Performance Ops

## 目标

在保证质量的前提下控制开发成本、推理效率与排障速度。

## SHOULD: 模型选择策略

- `Haiku`: 高频轻量任务与 worker agents
- `Sonnet`: 主开发与多 agent 编排
- `Opus`: 深度架构推理与复杂研究

## MUST: 上下文窗口管理

- 避免在最后 20% 上下文窗口执行高复杂任务
- 高复杂任务包括: 大规模重构、跨文件功能实现、复杂交互 Debug

## WORKFLOW: 构建排障

1. 使用 `build-error-resolver`
2. 基于报错定位根因
3. 小步修复并逐步验证
4. 每次修复后立即回归检查
