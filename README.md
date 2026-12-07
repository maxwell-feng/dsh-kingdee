# dsh-kingdee

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/README.zh.md)

Kingdee Cloud Starry Sky plugin for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH). It adds typed `kingdee_*` tools over the Kingdee classic WebAPI: query, save, submit, audit, un-audit, view, delete, BOS custom services and related operations. The companion `kingdee-bos` skill covers fields, enums and document status conventions.

## Requirements

- Plugin 0.24.0; DSH baseline 0.2.3-alpha.4 (released 2026-12-05).
- Kingdee Cloud Starry Sky V9.1 Enterprise Edition (patch PT-163015 → 9.1.0.20250807), compatible with V9.0 and V8.x. Classic WebAPI only; the OpenAPI gateway is not supported.
- Node.js `^24.22.3 || >=26.13.1`.
- `engines.dsh`: `>=0.1.7-alpha.2 <0.3.0`.

## Install

```sh
dsh plugin --profile web add dsh-kingdee
```

`--profile <name>` must come before the subcommand.

## Minimal config

Set the connection in **Plugins → Kingdee Cloud Starry Sky**, or in `cordis.yml`:

```yaml
- insert:
    - id: kingdee
      name: dsh-kingdee
      enabled: true
      config:
        baseUrl: "https://erp.example.com/K3Cloud"
        acctId: "YOUR_ACCT_ID"
        authMode: "user"
```

Set `DSH_KINGDEE_USER` and `DSH_KINGDEE_PASSWORD` in the environment, or store them under `refs:` in `$DSH_HOME/.credentials.yaml`. See [CONFIG.md](docs/CONFIG.md) for app mode, all fields, credential references and host rules.

## Tools

| Tool | Purpose |
|---|---|
| `kingdee_query` | Query bills and base data (`ExecuteBillQuery`) |
| `kingdee_query_business_data` | Structured query (`QueryBusinessData`) |
| `kingdee_save` | Save a bill or base record |
| `kingdee_batch_save` | Batch-save several records |
| `kingdee_submit` | Submit records |
| `kingdee_unsubmit` | Un-submit records |
| `kingdee_audit` | Audit records |
| `kingdee_unaudit` | Un-audit records |
| `kingdee_view` | View one record by id or bill number |
| `kingdee_delete` | Delete records |
| `kingdee_delete_draft` | Delete draft records |
| `kingdee_invoke` | Invoke a BOS custom service |
| `kingdee_logout` | Log out of the current session |
| `kingdee_list_datacenters` | List data centers at the base URL |

Parameters and examples are in [USAGE.md](docs/USAGE.md).

## Kingdee V9.1 notes

- `Delete` returns a correct `FNumber`; `SuccessEntitys[].Number` can be trusted from `9.1.0.20250807` on.
- The server logs WebAPI request bodies. Prefer `app` mode where possible.
- A missing query permission can look like an empty result. Probe each `FormId` before trusting an empty set.
- Add the host's egress IP to the WebAPI rate-limit whitelist.

## Documentation

- [INSTALL.md](docs/INSTALL.md) — installation and first connection
- [CONFIG.md](docs/CONFIG.md) — fields, auth modes, credentials, host filter
- [USAGE.md](docs/USAGE.md) — tool reference
- [UPDATE.md](docs/UPDATE.md) — upgrading
- [UNINSTALL.md](docs/UNINSTALL.md) — removal
- [CHANGELOG.md](docs/CHANGELOG.md) — release history
- [docs/RELEASE.md](./docs/RELEASE.md) — current release notes

## License

MIT — see [LICENSE](./LICENSE).
