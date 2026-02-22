# Testing Strategy

## 目标

建立可持续的测试体系，确保变更可验证、可回归、可发布。

## MUST: 覆盖率门槛

- [ ] 最低覆盖率 80%

## MUST: 测试分层

- [ ] 单元测试（函数、utilities、components）
- [ ] 集成测试（API endpoints、database operations）
- [ ] E2E 测试（关键用户流程）

## WORKFLOW: TDD

1. 先写测试（RED）
2. 运行测试并确认失败
3. 写最小实现（GREEN）
4. 运行测试并确认通过
5. 重构（IMPROVE）
6. 复查覆盖率（80%+）

## WORKFLOW: 测试失败排查

1. 使用 `tdd-guide` agent
2. 检查测试隔离性
3. 校验 mocks 是否正确
4. 优先修实现而非修测试（除非测试本身有误）
