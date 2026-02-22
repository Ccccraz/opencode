# Delivery Workflow

## 目标

规范从开发到提交再到 PR 的交付路径，确保流程一致、信息完整。

## MUST: 使用 `commit` skill 执行提交

- [ ] 提交时必须使用 `commit` skill

## WORKFLOW: Pull Request

1. 分析完整提交历史（不只看最新提交）
2. 使用 `git diff [base-branch]...HEAD` 检查全量变更
3. 起草完整 PR 摘要
4. 添加测试计划与 TODOs
5. 新分支首次推送使用 `-u`

## WORKFLOW: 功能实现

1. 先规划: 使用 `planner` 识别依赖和风险并分阶段拆解
2. TDD 执行: 使用 `tdd-guide` 完成 RED/GREEN/IMPROVE
3. 代码审查: 使用 `code-reviewer`，先修 CRITICAL/HIGH
4. 提交推送: 使用 `commit` skill 完成提交并同步测试结果
