# Architecture Patterns

## 目标

统一常见工程模式，提升接口一致性与代码复用度。

## PATTERN: API Response

- 推荐统一响应结构: `success`, `data`, `error`, `meta`
- `meta` 用于分页和统计信息

## PATTERN: Custom Hooks

- 以 `useXxx` 命名
- 管理副作用时保证 cleanup
- 面向复用与隔离业务细节

## PATTERN: Repository

- 推荐抽象 `findAll/findById/create/update/delete`
- 通过接口隔离存储实现，降低业务层耦合

## 使用原则

- 优先选择与现有项目一致的模式
- 新模式引入需说明适用场景与替代方案
