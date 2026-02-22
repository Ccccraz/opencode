---
name: commit
description: 分析暂存区变更并创建规范的 conventional commit（带 gitmoji），包含分支安全检查
user-invokable: true
---

# Conventional Commit with Gitmoji and Branch Guard

此技能用于生成规范的 Conventional Commit（含 gitmoji），并在提交前执行分支安全检查。

## TL;DR

1. 先检查当前分支：`git branch --show-current`
2. 在 `main/master` 上不直接提交，先建议并确认新分支
3. 仅基于已暂存变更生成 commit message（不使用 `git add .`）
4. 使用格式 `<type>(<scope>): <gitmoji> <subject>` 提交
5. 最后用 `git log -1 --stat` 验证

## MUST Rules

- Commit message 必须为英文（`type/scope/subject/body`）
- 提交前必须检查当前分支
- 若当前为 `main/master`，必须先询问用户是否切换到建议分支
- 不得使用 `git add .` 进行全量暂存
- 非平凡变更应在 body 中用 `-` 列出关键点

## Commit Message Format

```text
<type>(<scope>): <gitmoji> <subject>

[optional body]
```

- `subject`: imperative, lowercase, no trailing period
- `body`: use bullet points for meaningful changes

示例（正确）：
`feat(auth): :sparkles: add JWT token validation`

示例（错误，含中文）：
`feat(认证): :sparkles: 添加 JWT 令牌验证`

## Branch Guard

提交前执行：

1. 运行 `git branch --show-current`
2. 若是 `main/master`：
   - 暂停提交
   - 根据变更建议分支名（如 `feat/add-login-api`, `fix/memory-leak`）
   - 询问用户是否切换到建议分支后再提交
   - 等待用户确认后再执行后续动作
3. 其他分支：继续提交流程

## Commit Types and Default Gitmoji

| Type       | Description                      | Default Gitmoji       |
| ---------- | -------------------------------- | --------------------- |
| `feat`     | New feature                      | :sparkles:            |
| `fix`      | Bug fix                          | :bug:                 |
| `docs`     | Documentation                    | :memo:                |
| `style`    | Formatting only                  | :art:                 |
| `refactor` | Code refactoring                 | :recycle:             |
| `perf`     | Performance improvement          | :zap:                 |
| `test`     | Add or update tests             | :white_check_mark:    |
| `build`    | Build system or uv dependencies | :package:             |
| `ci`       | CI/CD configuration              | :construction_worker: |
| `chore`    | Tooling or maintenance           | :wrench:              |

Special cases: `:fire:` for removals, `:truck:` for moves, `:lock:` for security fixes.

## Execution Workflow

1. Safety check: branch validation with guard logic
2. Change check: run `git status -s` and `git diff --cached`
3. If staged changes are empty:
   - stop commit
   - suggest specific files to stage
   - do not run `git add .`
4. Analyze staged diff and decide `type/scope/gitmoji/subject`
5. Commit using HEREDOC:

```bash
git commit -m "$(cat <<'EOF'
<type>(<scope>): <gitmoji> <subject>

- <detail_1>
- <detail_2>
EOF
)"
```

6. Verify with `git log -1 --stat`

## Example Prompts

Branch guard prompt:

> 检测到当前分支为 `main`。根据改动建议分支 `fix/uv-deps-conflict`。是否先为你创建并切换到该分支后再提交？

Standard commit output:

`refactor(core): :recycle: simplify uv environment resolution`
