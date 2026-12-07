# 配置指南

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/CONFIG.md) | 中文

`dsh-kingdee` 0.24.0 在 DeepSeek Harness（DSH）0.2.3-alpha.4 上的配置。配置即时生效：每次操作读取当前值，保存修改后无需重启。Profile 行 id 通常为 `kingdee`。

## 配置字段

| 字段 | 类型 | 默认值 | 敏感级别 | 说明 |
|---|---|---|---|---|
| `baseUrl` | `string` | `""` | 普通 | WebAPI 基址，例如 `https://erp.example.com/K3Cloud`。必须使用 `http:` 或 `https:`。 |
| `acctId` | `string` | `""` | 普通 | 金蝶账套或数据中心 id。 |
| `authMode` | `user` / `app` | `"user"` | 普通 | `user` 以用户名和密码经 `AuthService.ValidateUser` 登录；`app` 经 `AuthService.LoginByAppSecret` 登录，需要 `appId`、`appSecretRef` 和 `userNameRef`。 |
| `appId` | `string` | `""` | 普通 | 应用 id，`app` 模式使用。 |
| `appSecretRef` | `string` | `"DSH_KINGDEE_APP_SECRET"` | 凭据引用 | 保存应用密钥的凭据引用。 |
| `userNameRef` | `string` | `"DSH_KINGDEE_USER"` | 凭据引用 | 保存账套用户名的凭据引用；`app` 模式下为集成用户。两种模式都必填。 |
| `passwordRef` | `string` | `"DSH_KINGDEE_PASSWORD"` | 凭据引用 | 保存账套密码的凭据引用，仅 `user` 模式使用。 |
| `lcid` | `number` | `2052` | 普通 | 发送给两个登录服务的区域 id。`2052` 即 zh-CN。 |
| `organization` | `string` | `undefined` | 普通 | 预留的默认组织 id 或 FNumber。当前版本忽略此字段；查询工具只使用每次调用传入的 `organization`。 |
| `timeoutMs` | `number` | `30000` | 普通 | 请求超时（毫秒），范围 0 至 300000。 |
| `mock` | `boolean` | `false` | 普通 | 使用本地 mock 传输，不连接真实金蝶服务器。 |
| `serviceEndpoints` | `object` | `undefined` | 高级 | 可选的 WebAPI 服务名覆盖。 |

### 服务端点覆盖

| 覆盖项 | 默认值 |
|---|---|
| `loginService` | `Kingdee.BOS.WebApi.ServicesStub.AuthService.ValidateUser` |
| `loginByAppSecretService` | `Kingdee.BOS.WebApi.ServicesStub.AuthService.LoginByAppSecret` |
| `logOutService` | `Kingdee.BOS.WebApi.ServicesStub.AuthService.LogOut` |
| `dynamicFormService` | `Kingdee.BOS.WebApi.ServicesStub.DynamicFormService`（前缀，不含操作名） |
| `listDataCenterService` | `Kingdee.BOS.WebApi.ServicesStub.DataCenterService.List` |
| `stubSuffix` | `.common.kdsvc` |

若工具报告未知服务，请覆盖对应名称，并在「公共设置 → 动态服务定义 → WebAPI」中核实端点。

## 网络与主机过滤

请求发送前会校验目标地址。检查只针对 URL 中的字面量主机名或 IP，不解析 DNS，因此解析到私网地址的公网域名不会被拦截。

1. 仅允许 `http:` 与 `https:`。
2. 以下目标会被拒绝：
   - `localhost`、`*.localhost`、`*.local`、`*.internal`、`*.lan`、`*.corp` 和 `0.0.0.0`
   - IPv4 环回（`127.0.0.0/8`）与 IPv6 环回（`::1`）
   - RFC 1918 私网（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）
   - 链路本地（`169.254.0.0/16`、`fe80::/10`）
   - 运营商级 NAT（`100.64.0.0/10`）
   - IPv6 唯一本地地址（`fc00::/7`）
   - 组播、广播与保留网段
3. 请使用可信的企业域名或授权网关，并落实出口管控。

## 凭据

不要把密码或应用密钥写进配置。`user` 模式需要 `DSH_KINGDEE_USER` 和 `DSH_KINGDEE_PASSWORD`；`app` 模式需要 `DSH_KINGDEE_APP_SECRET`，`DSH_KINGDEE_USER` 保存集成用户。可放在环境变量中，或放在 `$DSH_HOME/.credentials.yaml` 的 `refs:` 下。凭据按引用在每次操作时解析，轮换无需重启。

两个登录 stub 返回 `{"LoginResultType": 1}`，不是业务信封；其他值会抛 `kd/auth-failed`。

## Profile 配置

大多数字段可在 **插件 → 金蝶云·星空** 页面编辑；`mock` 和 `serviceEndpoints` 只能在配置文件中设置。`user` 模式示例：

```yaml
- insert:
    - id: kingdee
      name: dsh-kingdee
      enabled: true
      config:
        baseUrl: "https://erp.example.com/K3Cloud"
        acctId: "YOUR_ACCT_ID"
        authMode: "user"
        userNameRef: "DSH_KINGDEE_USER"
        passwordRef: "DSH_KINGDEE_PASSWORD"
        lcid: 2052
        timeoutMs: 30000
```

`app` 模式另设 `authMode: "app"`、`appId`、`appSecretRef` 和 `userNameRef`。目标版本与账套注意事项见 [README.zh.md](../README.zh.md#金蝶-v91-注意事项)。
