# 发行说明 — v0.24.0

[英文](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/RELEASE.md) | 中文

发布日期：2026-12-07

dsh-kingdee 0.24.0 适配 DeepSeek Harness `0.2.3-alpha.4`（2026-12-05 发布）。本版只更新依赖与文档，插件 API、配置字段和账套行为不变。

## 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.3-alpha.3` 升至 `0.2.3-alpha.4`。
- `@deepseek-ai/cordis` 升至 `4.2.0-alpha.3`，`@deepseek-ai/schemastery` 升至 `3.20.0-alpha.3`。
- `engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，`engines.node` 保持 `^24.22.3 || >=26.13.1`。
- 重新生成锁文件，并按新包集合刷新工作区供应链豁免。

## 文档

- 当前版本与 DSH 基线引用统一更新为 `0.24.0` / `0.2.3-alpha.4`。
- 中英文指南全部改用平实、直接的说法，删去重复内容。
- 更新 README 与 USAGE 的工具说明；修正 `kingdee-bos` 技能中的单据状态说明。

## 验证

- `pnpm typecheck` 通过。
- `pnpm build` 通过，含浏览器 bundle。
- `pnpm test` 通过（15 项测试）。
- `node scripts/check-docs-language.ts` 无问题。
- 未启动真实 profile，也未做真实金蝶账套联调。

## 升级

```sh
dsh plugin --profile web add dsh-kingdee@0.24.0
```

API、配置键和账套行为不变。仍在使用 DSH 0.2.3-alpha.3 的宿主可以继续用 0.23.0。
