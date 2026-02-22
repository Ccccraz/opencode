---
description: 增量修复构建和类型错误
agent: build-error-resolver
subtask: true
---

请增量修复构建错误，一次只修复一个错误。

首先运行构建命令检测错误：
!`npm run build 2>&1 || npx tsc --noEmit 2>&1 || echo "No build command found"`

然后按以下流程修复：
1. 一次只修复一个错误
2. 修复后重新运行构建验证
3. 确保修复不引入新错误
4. 记录已修复和剩余的错误

如果遇到以下情况请停止：
- 修复引入了更多错误
- 同一错误尝试 3 次后仍失败
- 需要架构更改而非简单的构建修复
