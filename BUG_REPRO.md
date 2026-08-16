# Bug reproduction

## Bug

租户管理员查询授权结果时会看到其他租户的策略命中记录。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestTenantPoliciesDoNotLeak$ -count=1
```

## Error

目标测试稳定失败，关键断言为 `scope leak`；授权查询同时返回 `Scope: alpha` 与 `Scope: beta`，而调用方只属于 alpha 租户。Go 1.24 容器内连续运行 20 次均失败。
