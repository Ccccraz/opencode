---
name: ecc-eval-harness
description: Claude Code 会话的正式评估框架，实现 eval-driven development (EDD) 原则
tools: Read, Write, Edit, Bash, Grep, Glob
---

# Eval Harness 技能 (Eval Harness Skill)

Claude Code 会话的正式评估框架，实现 eval-driven development (EDD) 原则。

## 何时激活 (When to Activate)

- 为 AI 辅助工作流设置 eval-driven development (EDD)
- 定义 Claude Code 任务完成的通过/失败标准
- 使用 pass@k 指标衡量 agent 可靠性
- 为 prompt 或 agent 变更创建回归测试套件
- 跨模型版本进行 agent 性能基准测试

## 理念 (Philosophy)

Eval-Driven Development 将 evals 视为"AI 开发的单元测试"：
- 在实现之前定义预期行为
- 在开发期间持续运行 evals
- 跟踪每次变更的回归
- 使用 pass@k 指标进行可靠性测量

## Eval 类型 (Eval Types)

### 能力 Evals (Capability Evals)
测试 Claude 是否能做以前做不到的事情：
```markdown
[CAPABILITY EVAL: feature-name]
Task: Claude 应该完成什么的描述
Success Criteria:
  - [ ] Criterion 1
  - [ ] Criterion 2
  - [ ] Criterion 3
Expected Output: 预期结果描述
```

### 回归 Evals (Regression Evals)
确保变更不会破坏现有功能：
```markdown
[REGRESSION EVAL: feature-name]
Baseline: SHA or checkpoint name
Tests:
  - existing-test-1: PASS/FAIL
  - existing-test-2: PASS/FAIL
  - existing-test-3: PASS/FAIL
Result: X/Y passed (previously Y/Y)
```

## 评分器类型 (Grader Types)

### 1. 基于代码的评分器 (Code-Based Grader)
使用代码进行确定性检查：
```bash
# Check if file contains expected pattern
grep -q "export function handleAuth" src/auth.ts && echo "PASS" || echo "FAIL"

# Check if tests pass
npm test -- --testPathPattern="auth" && echo "PASS" || echo "FAIL"

# Check if build succeeds
npm run build && echo "PASS" || echo "FAIL"
```

### 2. 基于模型的评分器 (Model-Based Grader)
使用 Claude 评估开放式输出：
```markdown
[MODEL GRADER PROMPT]
Evaluate the following code change:
1. Does it solve the stated problem?
2. Is it well-structured?
3. Are edge cases handled?
4. Is error handling appropriate?

Score: 1-5 (1=poor, 5=excellent)
Reasoning: [explanation]
```

### 3. 人工评分器 (Human Grader)
标记以供人工审查：
```markdown
[HUMAN REVIEW REQUIRED]
Change: 变更描述
Reason: 为什么需要人工审查
Risk Level: LOW/MEDIUM/HIGH
```

## 指标 (Metrics)

### pass@k
"k 次尝试中至少一次成功"
- pass@1: 第一次尝试成功率
- pass@3: 3 次尝试内成功
- 典型目标: pass@3 > 90%

### pass^k
"所有 k 次试验都成功"
- 更高的可靠性标准
- pass^3: 3 次连续成功
- 用于关键路径

## Eval 工作流 (Eval Workflow)

### 1. 定义 (Define - Before Coding)
```markdown
## EVAL DEFINITION: feature-xyz

### Capability Evals
1. Can create new user account
2. Can validate email format
3. Can hash password securely

### Regression Evals
1. Existing login still works
2. Session management unchanged
3. Logout flow intact

### Success Metrics
- pass@3 > 90% for capability evals
- pass^3 = 100% for regression evals
```

### 2. 实现 (Implement)
编写代码以通过定义的 evals。

### 3. 评估 (Evaluate)
```bash
# Run capability evals
[Run each capability eval, record PASS/FAIL]

# Run regression evals
npm test -- --testPathPattern="existing"

# Generate report
```

### 4. 报告 (Report)
```markdown
EVAL REPORT: feature-xyz
========================

Capability Evals:
  create-user:     PASS (pass@1)
  validate-email:  PASS (pass@2)
  hash-password:   PASS (pass@1)
  Overall:         3/3 passed

Regression Evals:
  login-flow:      PASS
  session-mgmt:    PASS
  logout-flow:     PASS
  Overall:         3/3 passed

Metrics:
  pass@1: 67% (2/3)
  pass@3: 100% (3/3)

Status: READY FOR REVIEW
```

## 集成模式 (Integration Patterns)

### 实现前 (Pre-Implementation)
```
/eval define feature-name
```
在 `.claude/evals/feature-name.md` 创建 eval 定义文件

### 实现期间 (During Implementation)
```
/eval check feature-name
```
运行当前 evals 并报告状态

### 实现后 (Post-Implementation)
```
/eval report feature-name
```
生成完整的 eval 报告

## Eval 存储 (Eval Storage)

在项目中存储 evals：
```
.claude/
  evals/
    feature-xyz.md      # Eval definition
    feature-xyz.log     # Eval run history
    baseline.json       # Regression baselines
```

## 最佳实践 (Best Practices)

1. **在编码前定义 evals** - 强制清晰思考成功标准
2. **频繁运行 evals** - 尽早发现回归
3. **随时间跟踪 pass@k** - 监控可靠性趋势
4. **尽可能使用代码评分器** - 确定性 > 概率性
5. **人工审查安全性** - 永远不要完全自动化安全检查
6. **保持 evals 快速** - 慢的 evals 不会被执行
7. **与代码一起版本化 evals** - Evals 是一等公民

## 示例：添加认证 (Example: Adding Authentication)

```markdown
## EVAL: add-authentication

### Phase 1: Define (10 min)
Capability Evals:
- [ ] User can register with email/password
- [ ] User can login with valid credentials
- [ ] Invalid credentials rejected with proper error
- [ ] Sessions persist across page reloads
- [ ] Logout clears session

Regression Evals:
- [ ] Public routes still accessible
- [ ] API responses unchanged
- [ ] Database schema compatible

### Phase 2: Implement (varies)
[Write code]

### Phase 3: Evaluate
Run: /eval check add-authentication

### Phase 4: Report
EVAL REPORT: add-authentication
==============================
Capability: 5/5 passed (pass@3: 100%)
Regression: 3/3 passed (pass^3: 100%)
Status: SHIP IT
```
