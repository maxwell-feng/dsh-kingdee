# dsh-kingdee

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/README.md) | 中文

DeepSeek Harness（DSH）的金蝶云·星空插件。它通过金蝶经典 WebAPI 提供类型化的 `kingdee_*` 工具，覆盖查询、保存、提交、审核、反审核、查看、删除、BOS 自定义服务调用等操作。配套的 `kingdee-bos` 技能说明字段、枚举和单据状态约定。

## 环境要求

- 插件 0.24.0；DSH 基线 0.2.3-alpha.4（2026-12-05 发布）。
- 金蝶云·星空 V9.1 企业版（补丁 PT-163015 → 9.1.0.20250807），兼容 V9.0 和 V8.x。仅支持经典 WebAPI，不支持 OpenAPI 网关。
- Node.js `^24.22.3 || >=26.13.1`。
- `engines.dsh`：`>=0.1.7-alpha.2 <0.3.0`。

## 安装

```sh
dsh plugin --profile web add dsh-kingdee
```

`--profile <name>` 必须放在子命令之前。

## 最小配置

在 **插件 → 金蝶云·星空** 页面设置连接，或在 `cordis.yml` 中写入：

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

在环境中设置 `DSH_KINGDEE_USER` 和 `DSH_KINGDEE_PASSWORD`，或在 `$DSH_HOME/.credentials.yaml` 的 `refs:` 下保存。`app` 模式、全部字段、凭据引用和主机规则见 [CONFIG.zh.md](docs/CONFIG.zh.md)。

## 工具

| 工具 | 作用 |
|---|---|
| `kingdee_query` | 查询单据和基础资料（`ExecuteBillQuery`） |
| `kingdee_query_business_data` | 结构化查询（`QueryBusinessData`） |
| `kingdee_save` | 保存单据或基础资料 |
| `kingdee_batch_save` | 批量保存多条记录 |
| `kingdee_submit` | 提交记录 |
| `kingdee_unsubmit` | 反提交记录 |
| `kingdee_audit` | 审核记录 |
| `kingdee_unaudit` | 反审核记录 |
| `kingdee_view` | 按 id 或单据编号查看单条记录 |
| `kingdee_delete` | 删除记录 |
| `kingdee_delete_draft` | 删除草稿 |
| `kingdee_invoke` | 调用 BOS 自定义服务 |
| `kingdee_logout` | 退出当前会话 |
| `kingdee_list_datacenters` | 列出基址下的数据中心 |

入参和示例见 [USAGE.zh.md](docs/USAGE.zh.md)。

## 金蝶 V9.1 注意事项

- `Delete` 返回正确的 `FNumber`；自 `9.1.0.20250807` 起可以直接信任 `SuccessEntitys[].Number`。
- 服务端会记录 WebAPI 请求报文。条件允许时优先使用 `app` 模式。
- 缺少查询权限可能表现为空结果。请先对每个 `FormId` 试查一次，再判断是否没有数据。
- 请把宿主出口 IP 加入 WebAPI 限流白名单。

## 文档

- [INSTALL.zh.md](docs/INSTALL.zh.md) — 安装与首次连接
- [CONFIG.zh.md](docs/CONFIG.zh.md) — 字段、认证模式、凭据与主机过滤
- [USAGE.zh.md](docs/USAGE.zh.md) — 工具说明
- [UPDATE.zh.md](docs/UPDATE.zh.md) — 升级
- [UNINSTALL.zh.md](docs/UNINSTALL.zh.md) — 卸载
- [CHANGELOG.zh.md](docs/CHANGELOG.zh.md) — 版本历史
- [docs/RELEASE.zh.md](./docs/RELEASE.zh.md) — 当前版本发行说明

## 许可证

MIT —— 见 [LICENSE](./LICENSE)。
