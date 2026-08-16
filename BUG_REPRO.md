# Bug reproduction

## Bug

同一个刷新令牌并发换取访问令牌时能够成功多次。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestRefreshTokenConsumedOnce$ -count=1
```

## Error

目标测试稳定失败，关键断言为 `idempotent requests returned different IDs`，同一刷新凭据的并发请求产生多个结果。Go 1.24 容器内加 `-race` 连续运行 20 次均失败。
