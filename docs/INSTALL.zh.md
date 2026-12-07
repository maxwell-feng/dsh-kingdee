# 安装说明

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/INSTALL.md) | 中文

在 DeepSeek Harness（DSH）profile 中安装 **dsh-kingdee** 0.24.0（DSH 基线 0.2.3-alpha.4）。

## 前置条件

- 已安装带 Web GUI 的 DeepSeek Harness，并具备 `tools` 与 `credentials` 服务。
- Node.js `^24.22.3 || >=26.13.1`。DSH 0.2.3 要求 24.x 系列不低于 24.22.3，或 26.13.1 及以上。
- 可访问、已启用经典 WebAPI 的金蝶云·星空 V9.1 企业版实例（兼容 V9.0 和 V8.x），以及有效账套账号。仅提供 OpenAPI 网关的账套不受支持。
- `baseUrl` 必须使用 `http:` 或 `https:`，并通过主机过滤。规则见 [CONFIG.zh.md](./CONFIG.zh.md#网络与主机过滤)。

## 1. 添加 bundle

```sh
dsh plugin --profile web add dsh-kingdee
```

`--profile <name>` 必须放在子命令之前。

## 2. 配置连接

在 **插件 → 金蝶云·星空** 页面配置，或在 `cordis.yml` / `cordis.patch.yml` 中写 `config:` 块。设置 `baseUrl`、`acctId` 和 `authMode`。`app` 模式另需 `appId`、`appSecretRef` 和 `userNameRef`（集成用户）。全部字段和默认值见 [CONFIG.zh.md](./CONFIG.zh.md)。

2022-11-29 之后开通、产品版本为 V8.1+ 的公有云账套必须使用 `authMode: "app"`，因为金蝶拒绝账号密码登录。

## 3. 提供密钥

设置以下环境变量，或把值存到 `$DSH_HOME/.credentials.yaml` 的 `refs:` 下：

```sh
# Linux、macOS
export DSH_KINGDEE_USER=your_username        # app 模式为集成用户
export DSH_KINGDEE_PASSWORD=your_password    # 仅 user 模式
export DSH_KINGDEE_APP_SECRET=your_app_secret
```

```powershell
# Windows PowerShell，当前会话
$env:DSH_KINGDEE_USER = "your_username"
$env:DSH_KINGDEE_PASSWORD = "your_password"
$env:DSH_KINGDEE_APP_SECRET = "your_app_secret"
```

默认引用为 `DSH_KINGDEE_USER`、`DSH_KINGDEE_PASSWORD` 和 `DSH_KINGDEE_APP_SECRET`，可用 `userNameRef`、`passwordRef` 和 `appSecretRef` 更改。

## 4. 验证

让智能体查询已知单据：

```
查询金蝶云·星空销售订单（SAL_SaleOrder），单据编号以 SO-202607 开头。
```

成功返回规范化行，失败返回类型化 `kd/*` 错误。随附的 `kingdee-bos` 技能不会自动注册。把 `skills/kingdee-bos` 复制到 `$DSH_HOME/skills/kingdee-bos` 后，它才会进入技能目录。

## 可选：离线 mock

设置 `mock: true` 后，插件使用固化的金蝶信封，无需真实账套。设置页面不暴露该字段。

## 常见问题排查

- **`kd/auth-failed`**：检查 `acctId`、`appId`、`appSecretRef` 和集成用户，确认 WebAPI 已启用。2022-11-29 之后开通、产品版本为 V8.1+ 的公有云账套需改用 `authMode: "app"`。仅开放 OpenAPI 网关的账套无法使用。
- **`kd/network` 或 `kd/invalid-config`**：确认 `baseUrl` 可达、合法，且不是 localhost、环回或私网地址。
- **`kd/business-error`**：账套拒绝了调用；查看 `message` 中的缺失字段或阻止操作的单据状态。
- **查询无结果且不报错**：可能缺少查询权限。请对每个 `FormId` 做一次探针查询，并把宿主出口 IP 加入限流白名单。
