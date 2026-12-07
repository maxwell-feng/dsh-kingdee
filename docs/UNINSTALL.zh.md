# 卸载说明

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/UNINSTALL.md) | 中文

从 DSH profile 中移除 **dsh-kingdee** 0.24.0。

## 1. 移除 bundle

```sh
dsh plugin --profile web remove dsh-kingdee
```

该命令移除 npm 包、组合层以及 `dsh.profile.bundles` 中的条目，无需额外禁用。`--profile <name>` 必须放在 `remove` 之前。下次启动 profile 时不再加载该插件，`kingdee_*` 工具随之消失。

## 2. 删除配置

连接设置存放在 `cordis.yml` 或 `cordis.patch.yml` 的 `kingdee` 覆盖项中。请删除该行及所有 `kingdee.*` 键。只设置过 `enabled: false` 的行可以直接删除。

## 3. 删除密钥

密钥存放在插件之外：环境变量，或 `$DSH_HOME/.credentials.yaml` 的 `refs:` 下。请删除：

```sh
# Linux、macOS
unset DSH_KINGDEE_USER DSH_KINGDEE_PASSWORD DSH_KINGDEE_APP_SECRET
```

```powershell
# Windows PowerShell
Remove-Item Env:\DSH_KINGDEE_USER -ErrorAction SilentlyContinue
Remove-Item Env:\DSH_KINGDEE_PASSWORD -ErrorAction SilentlyContinue
Remove-Item Env:\DSH_KINGDEE_APP_SECRET -ErrorAction SilentlyContinue
```

```bat
REM Windows 命令提示符
set DSH_KINGDEE_USER=
set DSH_KINGDEE_PASSWORD=
set DSH_KINGDEE_APP_SECRET=
```

如果值在 DSH 凭据库中，请从 `$DSH_HOME/.credentials.yaml` 删除同名引用；凭据库没有 CLI 子命令。

## 4. 重启

停止并重新启动 DSH 进程（重启应用或宿主）。没有 restart 子命令。重启后 `kingdee_*` 工具从智能体工具集中消失。

## 会留下的内容

日志和缓存会话可能仍记录过往调用；若安全策略要求，请清理。若从 Git 检出安装，完成后删除仓库目录（例如 `dsh-kingdee/`）；删除文件夹不会改动 DSH profile。
