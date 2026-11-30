# 发行说明 — v0.23.0

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/RELEASE.md) | 中文

发布日期：2026-12-01

dsh-kingdee 0.23.0 适配 DeepSeek Harness `0.2.3-alpha.3`（2026-11-28 发布）。本版只更新依赖与文档，插件 API、配置字段和账套行为不变。

## 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.3-alpha.2` 升至 `0.2.3-alpha.3`。
- `@deepseek-ai/cordis` 升至 `4.2.0-alpha.2`，`@deepseek-ai/schemastery` 升至 `3.20.0-alpha.2`。
- `@deepseek-ai/dsh-client-ui-slots` 的类型引用改用 `/client` 入口，符合 DSH 0.2.3 的建议。
- `engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，`engines.node` 保持 `^24.22.3 || >=26.13.1`。
- 重新生成锁文件，并按新包集合刷新工作区供应链豁免。

## 文档

- 中英文指南全部改为简洁、平实的写法。
- 当前版本与 DSH 基线引用统一更新为 `0.23.0` / `0.2.3-alpha.3`。
- 修正列表顺序、表格对齐与中文语序。

## 验证

- `pnpm typecheck` 通过。
- `pnpm build` 通过，含浏览器 bundle。
- `pnpm test` 通过（15 项测试）。
- `node scripts/check-docs-language.ts` 无问题。
- 未启动真实 profile，也未做真实金蝶账套联调。

## 升级

```sh
dsh plugin --profile web add dsh-kingdee@0.23.0
```

API、配置键和账套行为不变。仍在使用 DSH 0.2.3-alpha.2 的宿主可以继续用 0.22.0。
