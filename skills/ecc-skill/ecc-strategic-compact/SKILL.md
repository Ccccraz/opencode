---
name: ecc-strategic-compact
description: 建议在逻辑间隔手动进行上下文压缩，以在任务阶段之间保留上下文，而非依赖任意自动压缩
---

# 策略性压缩技能 (Strategic Compact Skill)

建议在工作流程中的策略性时刻手动执行 `/compact`，而非依赖任意的自动压缩。

## 何时激活 (When to Activate)

- 运行接近上下文限制的长会话（200K+ tokens）
- 处理多阶段任务（研究 → 计划 → 实现 → 测试）
- 在同一会话中切换不相关任务
- 完成主要里程碑后开始新工作时
- 当响应变慢或变得不连贯时（上下文压力）

## 为什么需要策略性压缩？ (Why Strategic Compaction?)

Auto-compaction triggers at arbitrary points:
- 通常在任务中间，丢失重要上下文
- 不感知逻辑任务边界
- 可能中断复杂的多步骤操作

在逻辑边界的策略性压缩：
- **探索后，执行前** — 压缩研究上下文，保留实现计划
- **完成里程碑后** — 为下一阶段干净开始
- **主要上下文切换前** — 在不同任务前清理探索上下文

## 工作原理 (How It Works)

The `suggest-compact.js` script runs on PreToolUse (Edit/Write) and:

1. **Tracks tool calls** — 统计会话中的工具调用
2. **Threshold detection** — 在可配置阈值（默认：50 次调用）时建议
3. **Periodic reminders** — 阈值后每 25 次调用提醒一次

## Hook 设置 (Hook Setup)

Add to your `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      },
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      }
    ]
  }
}
```

## 配置 (Configuration)

Environment variables:
- `COMPACT_THRESHOLD` — 第一次建议前的工具调用次数（默认：50）

## 压缩决策指南 (Compaction Decision Guide)

Use this table to decide when to compact:

| 阶段转换 | 是否压缩？ | 原因 |
|-----------------|----------|-----|
| Research → Planning | 是 | 研究上下文庞大；计划是提炼后的输出 |
| Planning → Implementation | 是 | 计划在 TodoWrite 或文件中；释放上下文给代码 |
| Implementation → Testing | 也许 | 如果测试引用最近代码则保留；切换焦点则压缩 |
| Debugging → Next feature | 是 | 调试痕迹会污染不相关工作的上下文 |
| Mid-implementation | 否 | 丢失变量名、文件路径和部分状态代价很高 |
| After a failed approach | 是 | 在尝试新方法前清理死胡同推理 |

## 压缩后保留什么 (What Survives Compaction)

理解什么会持续存在有助于你自信地压缩：

| 保留 | 丢失 |
|----------|------|
| CLAUDE.md 指令 | 中间推理和分析 |
| TodoWrite 任务列表 | 之前读取的文件内容 |
| Memory 文件 (`~/.claude/memory/`) | 多步对话上下文 |
| Git 状态（提交、分支） | 工具调用历史和计数 |
| 磁盘上的文件 | 口头表达的细微用户偏好 |

## 最佳实践 (Best Practices)

1. **计划后压缩** — 一旦计划在 TodoWrite 中确定，压缩以干净开始
2. **调试后压缩** — 在继续之前清理错误解决上下文
3. **不要在实现中间压缩** — 保留相关更改的上下文
4. **阅读建议** — Hook 告诉你*何时*，你决定*是否*
5. **压缩前先写入** — 在压缩前将重要上下文保存到文件或内存
6. **使用带摘要的 `/compact`** — 添加自定义消息：`/compact Focus on implementing auth middleware next`

## 相关资源 (Related)

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) — Token optimization section
- Memory persistence hooks — For state that survives compaction
- `continuous-learning` skill — Extracts patterns before session ends
