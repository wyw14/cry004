# Bug reproduction

## Bug

权限策略更新后旧缓存仍继续放行，直到服务重启才恢复。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestPolicyCacheInvalidatesOnUpdate$ -count=1
```

## Error

目标测试稳定失败，关键断言为 `bad replay`；策略更新后的事件流没有同时保留最新运行事件与 completed 终态。Go 1.24 容器内连续运行 20 次均失败。
