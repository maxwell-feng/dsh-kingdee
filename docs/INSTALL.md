# Installation

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/INSTALL.zh.md)

Install **dsh-kingdee** 0.24.0 (DSH baseline 0.2.3-alpha.4) in a DeepSeek Harness profile.

## Prerequisites

- DeepSeek Harness with the web GUI and the `tools` and `credentials` services.
- Node.js `^24.22.3 || >=26.13.1`. DSH 0.2.3 requires 24.22.3 or newer on the 24.x line, or 26.13.1 or newer.
- Kingdee Cloud Starry Sky V9.1 Enterprise Edition (compatible with V9.0 and V8.x) with the classic WebAPI and a valid account. OpenAPI-only tenants are not supported.
- `baseUrl` must use `http:` or `https:` and pass the host filter. See [CONFIG.md](./CONFIG.md#network-and-host-filter).

## 1. Add the bundle

```sh
dsh plugin --profile web add dsh-kingdee
```

`--profile <name>` must come before the subcommand.

## 2. Configure the connection

Use **Plugins → Kingdee Cloud Starry Sky**, or a `config:` block in `cordis.yml` or `cordis.patch.yml`. Set `baseUrl`, `acctId` and `authMode`. For `app` mode, also set `appId`, `appSecretRef` and `userNameRef` (the integration user). All fields and defaults are in [CONFIG.md](./CONFIG.md).

`authMode: "app"` is required on public-cloud tenants on V8.1+ opened after 2022-11-29, where Kingdee refuses account-password login.

## 3. Provide the secrets

Set these environment variables, or store the values under `refs:` in `$DSH_HOME/.credentials.yaml`:

```sh
# Linux, macOS
export DSH_KINGDEE_USER=your_username        # app mode: integration user
export DSH_KINGDEE_PASSWORD=your_password    # user mode only
export DSH_KINGDEE_APP_SECRET=your_app_secret
```

```powershell
# Windows PowerShell, current session
$env:DSH_KINGDEE_USER = "your_username"
$env:DSH_KINGDEE_PASSWORD = "your_password"
$env:DSH_KINGDEE_APP_SECRET = "your_app_secret"
```

The defaults are `DSH_KINGDEE_USER`, `DSH_KINGDEE_PASSWORD` and `DSH_KINGDEE_APP_SECRET`. Change them with `userNameRef`, `passwordRef` and `appSecretRef`.

## 4. Verify

Ask the agent to query a known form:

```
Query Kingdee Cloud sales orders (SAL_SaleOrder) with FBillNo starting with SO-202607.
```

Success returns normalized rows; failure returns a typed `kd/*` error. The bundled `kingdee-bos` skill is not registered automatically. Copy `skills/kingdee-bos` to `$DSH_HOME/skills/kingdee-bos` to add it to the catalog.

## Optional: offline mock

Set `mock: true` to use canned Kingdee envelopes without a tenant. The settings page does not expose this field.

## Troubleshooting

- **`kd/auth-failed`**: check `acctId`, `appId`, `appSecretRef` and the integration user; confirm the WebAPI is enabled. On a V8.1+ public-cloud tenant opened after 2022-11-29, use `authMode: "app"`. OpenAPI-only tenants cannot be used.
- **`kd/network` or `kd/invalid-config`**: confirm `baseUrl` is reachable, valid and not localhost, loopback or a private address.
- **`kd/business-error`**: the tenant rejected the call; read `message` for the missing field or blocking status.
- **A query returns no rows instead of an error**: a missing query permission can look like an empty result. Probe each `FormId` and whitelist the host's egress IP.
