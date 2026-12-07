# Usage

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/USAGE.zh.md)

Reference for all `kingdee_*` tools in `dsh-kingdee` 0.24.0 (DSH baseline 0.2.3-alpha.4).

## Conventions

- Every tool returns normalized JSON (`type: 'json'`).
- A Kingdee `IsSuccess=false` response becomes `kd/business-error`; a login refusal becomes `kd/auth-failed`; client-side failures use `kd/invalid-config`, `kd/network`, `kd/timeout` or `kd/unknown`.
- Credentials resolve per operation, so a rotation reaches the next call without a restart.
- Business calls log in automatically and send `kdservice-sessionid` as both a header and a cookie. `kingdee_list_datacenters` calls the data-center service directly and needs no session.
- `formId` is the Kingdee form id, for example `SAL_SaleOrder`. Workflow tools accept `ids` or `numbers`; `kingdee_view` accepts `id` or `number`.

## Tool reference

| Tool | Purpose | Parameters |
|---|---|---|
| `kingdee_query` | Query bills and base data (`ExecuteBillQuery`) | `formId`, `fieldKeys[]`, `filter?`, `orderString?`, `topCount?`, `limit?`, `startRow?`, `organization?` |
| `kingdee_query_business_data` | Structured query (`QueryBusinessData`) | Same as `kingdee_query` |
| `kingdee_save` | Save a bill or base record | `formId`, `data`, `interaction?`, `isAutoSubmitAndAudit?` |
| `kingdee_batch_save` | Batch-save several records | `formId`, `records[]`, `interaction?`, `isAutoSubmitAndAudit?` |
| `kingdee_submit` | Submit records | `formId`, `ids[]` or `numbers[]` |
| `kingdee_unsubmit` | Un-submit records | `formId`, `ids[]` or `numbers[]` |
| `kingdee_audit` | Audit records | `formId`, `ids[]` or `numbers[]` |
| `kingdee_unaudit` | Un-audit records | `formId`, `ids[]` or `numbers[]` |
| `kingdee_view` | View one record | `formId`, `id` or `number` |
| `kingdee_delete` | Delete records | `formId`, `ids[]` or `numbers[]` |
| `kingdee_delete_draft` | Delete draft records (`FDocumentStatus` `Z`) | `formId`, `ids[]` or `numbers[]` |
| `kingdee_invoke` | Invoke a BOS custom service | `serviceName`, `payload?`, `formId?` |
| `kingdee_logout` | Log out and clear the stored cookie | none |
| `kingdee_list_datacenters` | List data centers at the base URL | none |

Notes:

- `interaction: true` skips platform (form plugin) validation. `isAutoSubmitAndAudit: true` submits and audits the record on save.
- `serviceName` uses `{namespace}.{class}.{method},{assembly}`; `.common.kdsvc` is appended automatically.
- `kingdee_unsubmit` may vary by version and cannot be overridden through `serviceEndpoints`.

## Example

```json
{
  "formId": "SAL_SaleOrder",
  "fieldKeys": ["FBillNo", "FDocumentStatus", "FDate"],
  "filter": "FDate >= '2026-01-01'",
  "orderString": "FDate DESC",
  "limit": 50,
  "startRow": 0
}
```

## Typical flow

To edit already-audited bills (`C`):

```text
kingdee_unaudit → kingdee_save → kingdee_submit → kingdee_audit
```

To edit bills that are submitted or in audit (`B`):

```text
kingdee_unsubmit → kingdee_save → kingdee_submit
```

To try this without a tenant, set `mock: true`; see [CONFIG.md](./CONFIG.md).
