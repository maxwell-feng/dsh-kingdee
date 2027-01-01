# Configuration

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/CONFIG.zh.md)

Config for `dsh-kingdee` 0.27.0 on DeepSeek Harness (DSH) 0.4.1-alpha.2. Configuration is live: each operation reads the current values, so saved edits apply without a restart. The profile row id is normally `kingdee`.

## Fields

| Field | Type | Default | Sensitivity | Description |
|---|---|---|---|---|
| `baseUrl` | `string` | `""` | normal | WebAPI base URL, for example `https://erp.example.com/K3Cloud`. Must use `http:` or `https:`. |
| `acctId` | `string` | `""` | normal | Kingdee account-set or data-center id. |
| `authMode` | `user` / `app` | `"user"` | normal | `user` logs in with a username and password through `AuthService.ValidateUser`; `app` logs in through `AuthService.LoginByAppSecret` and requires `appId`, `appSecretRef` and `userNameRef`. |
| `appId` | `string` | `""` | normal | Application id, used by `app` mode. |
| `appSecretRef` | `string` | `"DSH_KINGDEE_APP_SECRET"` | credential-ref | Credential reference holding the app secret. |
| `userNameRef` | `string` | `"DSH_KINGDEE_USER"` | credential-ref | Credential reference holding the account-set username, or the integration user in `app` mode. Required in both modes. |
| `passwordRef` | `string` | `"DSH_KINGDEE_PASSWORD"` | credential-ref | Credential reference holding the account-set password. Used by `user` mode only. |
| `lcid` | `number` | `2052` | normal | Locale id sent to both login services. `2052` is zh-CN. |
| `organization` | `string` | `undefined` | normal | Reserved for a default organization id or FNumber. The current version ignores it; query tools use only the per-call `organization` argument. |
| `timeoutMs` | `number` | `30000` | normal | Request timeout in milliseconds, range 0 to 300000. |
| `mock` | `boolean` | `false` | normal | Use the local mock transport instead of a real Kingdee server. |
| `serviceEndpoints` | `object` | `undefined` | advanced | Optional overrides for WebAPI service names. |

### Service endpoint overrides

| Override | Default |
|---|---|
| `loginService` | `Kingdee.BOS.WebApi.ServicesStub.AuthService.ValidateUser` |
| `loginByAppSecretService` | `Kingdee.BOS.WebApi.ServicesStub.AuthService.LoginByAppSecret` |
| `logOutService` | `Kingdee.BOS.WebApi.ServicesStub.AuthService.LogOut` |
| `dynamicFormService` | `Kingdee.BOS.WebApi.ServicesStub.DynamicFormService` (prefix, no operation name) |
| `listDataCenterService` | `Kingdee.BOS.WebApi.ServicesStub.DataCenterService.List` |
| `stubSuffix` | `.common.kdsvc` |

If a tool reports an unknown service, override its name and confirm the endpoint under Common Settings → Dynamic Service Definition → WebAPI.

## Network and host filter

Requests are validated before they are sent. Only the literal hostname or IP is checked; DNS is not resolved, so a public hostname that resolves to a private address is not blocked.

1. Only `http:` and `https:` are allowed.
2. These targets are refused:
   - `localhost`, `*.localhost`, `*.local`, `*.internal`, `*.lan`, `*.corp` and `0.0.0.0`
   - IPv4 loopback (`127.0.0.0/8`) and IPv6 loopback (`::1`)
   - RFC 1918 private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)
   - Link-local (`169.254.0.0/16`, `fe80::/10`)
   - Carrier-grade NAT (`100.64.0.0/10`)
   - IPv6 unique-local (`fc00::/7`)
   - Multicast, broadcast and reserved ranges
3. Use a trusted enterprise domain or an authorized gateway with egress controls.

## Credentials

Do not store passwords or app secrets in the config. `user` mode needs `DSH_KINGDEE_USER` and `DSH_KINGDEE_PASSWORD`; `app` mode needs `DSH_KINGDEE_APP_SECRET`, with `DSH_KINGDEE_USER` holding the integration username. Set the values in the environment or under `refs:` in `$DSH_HOME/.credentials.yaml`. References resolve per operation, so rotation needs no restart.

Both login stubs return `{"LoginResultType": 1}` rather than the business envelope; any other value raises `kd/auth-failed`.

## Profile configuration

Most fields are editable in **Plugins → Kingdee Cloud Starry Sky**; `mock` and `serviceEndpoints` are config-only. Example for `user` mode:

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

For `app` mode, set `authMode: "app"`, `appId`, `appSecretRef` and `userNameRef`. Target version and tenant notes are in [README.md](../README.md#kingdee-v91-notes).
