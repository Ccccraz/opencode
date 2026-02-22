---
description: 修复 Go 构建错误、go vet 警告和 linter 问题
agent: go-build-resolver
subtask: true
---

请增量修复 Go 构建错误：

1. **运行诊断**
!`go build ./... 2>&1`
!`go vet ./... 2>&1`
!`go mod verify 2>&1`

2. **按严重程度分组错误**
- 构建错误优先
- Vet 警告其次
- Lint 警告第三

3. **增量修复循环**
对于每个错误：
1. 读取错误上下文
2. 诊断根本原因
3. 最小化修复
4. 重新运行构建验证

4. **常见错误修复**

| 错误 | 典型修复 |
|------|----------|
| undefined: X | 添加导入或修复拼写 |
| cannot use X as Y | 类型转换 |
| missing return | 添加返回语句 |
| X does not implement Y | 添加缺失方法 |
| import cycle | 重组包 |
| cannot find package | go get 或 go mod tidy |

5. **停止条件**
- 同一错误尝试 3 次后仍失败
- 修复引入了更多错误
- 需要架构更改

请生成修复报告：
```
Go 构建解决
─────────────
修复: X 个构建错误
     Y 个 vet 警告
修改: Z 个文件
剩余: N 个问题
─────────────
状态: ✅ 成功 / ❌ 失败
```
