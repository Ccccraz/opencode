---
description: 多 agent 顺序工作流
---

请执行多 agent 顺序工作流：

$ARGUMENTS

**可用工作流类型**：

1. **feature** - 完整功能实现
   planner → tdd-guide → code-reviewer

2. **bugfix** - Bug 修复
   planner → tdd-guide → code-reviewer

3. **refactor** - 重构
   code-reviewer → tdd-guide

4. **security** - 安全审查
   code-reviewer → build-error-resolver

**使用方式**：
```
/orchestrate feature "添加用户认证功能"
/orchestrate bugfix "修复登录失败的问题"
/orchestrate refactor "重构用户服务代码"
/orchestrate security "审查支付相关代码"
```

**工作流执行**：
1. 按顺序调用各个 agent
2. 每个 agent 的输出传递给下一个 agent
3. 汇总所有 agent 的结果
4. 生成最终报告

请选择工作流类型并提供任务描述。
