---
description: Go 测试驱动开发 - 表驱动测试，80%+ 覆盖率
agent: tdd-guide
subtask: true
---

请使用 TDD 方法实现 Go 代码：

$ARGUMENTS

请遵循以下流程：

1. **定义接口**
先写出函数签名和类型定义。

2. **编写表驱动测试（RED）**
```go
func TestFunction(t *testing.T) {
    tests := []struct {
        name     string
        input    InputType
        want     OutputType
        wantErr  bool
    }{
        {"case 1", input1, want1, false},
        {"case 2", input2, want2, true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := Function(tt.input)
            // assertions
        })
    }
}
```

3. **运行测试 - 验证失败**
!`go test ./... 2>&1`

4. **实现最小代码（GREEN）**
编写最少的代码让测试通过。

5. **运行测试 - 验证通过**
!`go test ./... -v 2>&1`

6. **检查覆盖率**
!`go test -cover ./... 2>&1`

确保 80%+ 测试覆盖率。
