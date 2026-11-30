# 更新指南

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/UPDATE.md) | 中文

在 DSH profile 中升级 **dsh-kingdee**。当前版本为 0.23.0，DSH 基线为 0.2.3-alpha.3。

## 升级前

1. 查看目标版本在 [CHANGELOG.zh.md](./CHANGELOG.zh.md) 中的条目，破坏性变更会标注出来。
2. 备份 `cordis.yml` 或设置文档中的连接配置。密钥存放在环境变量或凭据库中，不属于插件配置。

## 升级步骤

```sh
# 更新已安装的 bundle（--profile 放在子命令之前）
dsh plugin --profile web update dsh-kingdee

# 或固定到确切版本
dsh plugin --profile web add dsh-kingdee@0.23.0

# 若从源码构建宿主侧
pnpm install && pnpm run build
```

更新后重启 DSH：停止并启动进程，或重新启动应用。没有 restart 子命令。

## 0.23.0 的变更

全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.3-alpha.2` 升至 `0.2.3-alpha.3`；cordis 升至 `4.2.0-alpha.2`，schemastery 升至 `3.20.0-alpha.2`。`@deepseek-ai/dsh-client-ui-slots` 的类型引用改用 `/client` 入口。锁文件和工作区供应链豁免已同步刷新。

`engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，`engines.node` 保持 `^24.22.3 || >=26.13.1`。插件 API、配置字段和账套行为不变。仍在使用 DSH 0.2.3-alpha.2 的宿主可以继续用 0.22.0。

## 验证

类型检查、构建和 15 项测试在 DSH 0.2.3-alpha.3 上均通过。未做真实 profile 启动或金蝶账套联调验证。

## 回滚

```sh
dsh plugin --profile web add dsh-kingdee@0.22.0
```

重启宿主并执行一次查询，确认连接正常。更早版本见 [CHANGELOG.zh.md](./CHANGELOG.zh.md)。
