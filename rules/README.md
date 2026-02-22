# Rules Hub

本目录用于聚合 OpenCode 的工程规范，并按功能模块组织，便于快速检索与执行。

## 快速导航

- [security-governance.md](security-governance.md): 安全治理、密钥管理、安全事件响应
- [code-quality.md](code-quality.md): 编码规范、不可变性、错误处理、输入验证
- [testing-strategy.md](testing-strategy.md): 测试分层、TDD、覆盖率与失败排查
- [delivery-workflow.md](delivery-workflow.md): 提交流程、PR 流程、功能实现流程
- [agent-orchestration.md](agent-orchestration.md): Agent 能力矩阵与触发规则
- [performance-ops.md](performance-ops.md): 模型选择、上下文管理、构建排障
- [architecture-patterns.md](architecture-patterns.md): API/Hook/Repository 等通用工程模式
- [opencode-runtime.md](opencode-runtime.md): OpenCode 运行约束、命令与检查动作
- [success-metrics.md](success-metrics.md): 最终验收标准与完成定义

## 按场景检索

### 新功能开发

1. 先看 [delivery-workflow.md](delivery-workflow.md)
2. 然后看 [testing-strategy.md](testing-strategy.md)
3. 编码过程参考 [code-quality.md](code-quality.md)
4. 涉及安全时补充 [security-governance.md](security-governance.md)

### Bug 修复

1. 先看 [testing-strategy.md](testing-strategy.md)
2. 再看 [delivery-workflow.md](delivery-workflow.md)
3. 必要时看 [agent-orchestration.md](agent-orchestration.md)

### 提交与 PR

1. [delivery-workflow.md](delivery-workflow.md)
2. [opencode-runtime.md](opencode-runtime.md)
3. [security-governance.md](security-governance.md)

### 构建失败或性能问题

1. [performance-ops.md](performance-ops.md)
2. [agent-orchestration.md](agent-orchestration.md)

### 发布前检查

1. [security-governance.md](security-governance.md)
2. [testing-strategy.md](testing-strategy.md)
3. [success-metrics.md](success-metrics.md)

## 维护约定

- 强制类规则使用 MUST 标记
- 推荐类规则使用 SHOULD 标记
- 模式类内容使用 PATTERN 标记
- 流程类内容使用 WORKFLOW 标记
- 所有变更需同步更新本 README 的导航与场景索引
