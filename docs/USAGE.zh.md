# 使用说明

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/USAGE.md) | 中文

`dsh-kingdee` 0.27.0，已在 DSH 0.4.1-alpha.2 验证。全部 `kingdee_*` 工具参考。

## 调用约定

- 每个工具返回规范化 JSON（`type: 'json'`）。
- 金蝶 `IsSuccess=false` 的返回会转成 `kd/business-error`；登录被拒转成 `kd/auth-failed`；客户端侧失败使用 `kd/invalid-config`、`kd/network`、`kd/timeout` 或 `kd/unknown`。
- 凭据在每次操作时解析，轮换后下一次调用即生效，无需重启。
- 业务调用会自动登录，并同时以请求头和 Cookie 发送 `kdservice-sessionid`。`kingdee_list_datacenters` 直接调用数据中心服务，不需要会话。
- `formId` 是金蝶表单 id，例如 `SAL_SaleOrder`。工作流工具接受 `ids` 或 `numbers`；`kingdee_view` 接受 `id` 或 `number`。

## 工具参考

| 工具 | 作用 | 入参 |
|---|---|---|
| `kingdee_query` | 查询单据和基础资料（`ExecuteBillQuery`） | `formId`、`fieldKeys[]`、`filter?`、`orderString?`、`topCount?`、`limit?`、`startRow?`、`organization?` |
| `kingdee_query_business_data` | 结构化查询（`QueryBusinessData`） | 与 `kingdee_query` 相同 |
| `kingdee_save` | 保存单据或基础资料 | `formId`、`data`、`interaction?`、`isAutoSubmitAndAudit?` |
| `kingdee_batch_save` | 批量保存多条记录 | `formId`、`records[]`、`interaction?`、`isAutoSubmitAndAudit?` |
| `kingdee_submit` | 提交记录 | `formId`、`ids[]` 或 `numbers[]` |
| `kingdee_unsubmit` | 反提交记录 | `formId`、`ids[]` 或 `numbers[]` |
| `kingdee_audit` | 审核记录 | `formId`、`ids[]` 或 `numbers[]` |
| `kingdee_unaudit` | 反审核记录 | `formId`、`ids[]` 或 `numbers[]` |
| `kingdee_view` | 查看单条记录 | `formId`、`id` 或 `number` |
| `kingdee_delete` | 删除记录 | `formId`、`ids[]` 或 `numbers[]` |
| `kingdee_delete_draft` | 删除草稿（`FDocumentStatus` 为 `Z`） | `formId`、`ids[]` 或 `numbers[]` |
| `kingdee_invoke` | 调用 BOS 自定义服务 | `serviceName`、`payload?`、`formId?` |
| `kingdee_logout` | 退出登录并清除保存的 Cookie | 无 |
| `kingdee_list_datacenters` | 列出基址下的数据中心 | 无 |

说明：

- `interaction: true` 跳过平台（表单插件）校验。`isAutoSubmitAndAudit: true` 在保存后提交并审核。
- `serviceName` 使用 `{namespace}.{class}.{method},{assembly}` 格式，插件会自动追加 `.common.kdsvc`。
- `kingdee_unsubmit` 可能随版本而异，且无法通过 `serviceEndpoints` 覆盖。

## 示例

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

## 典型流程

修改已审核（`C`）的单据：

```text
kingdee_unaudit → kingdee_save → kingdee_submit → kingdee_audit
```

修改已提交或审核中（`B`）的单据：

```text
kingdee_unsubmit → kingdee_save → kingdee_submit
```

无真实账套时，可设 `mock: true`；见 [CONFIG.zh.md](./CONFIG.zh.md)。
