# Bug reproduction

## Bug

快照写入请求取消后仍会覆盖磁盘状态并追加审计。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestCanceledSnapshotWriteHasNoSideEffects$ -count=1
```

## Error

目标测试稳定失败，首先出现 `error=<nil>, want context.Canceled`；取消信号没有阻止延迟快照写入。Go 1.24 容器内连续运行 20 次均可复现。
