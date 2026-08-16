# Bug reproduction

## Bug

角色继承更新中途失败后父角色已改变，但授权边没有完整更新。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestRoleInheritanceFailureRollsBack$ -count=1
```

## Error

目标测试稳定失败，关键断言为 `partial commit`；失败返回后父角色状态/版本已改变，而继承边对应的次状态没有提交。Go 1.24 容器内连续运行 20 次均可复现。
