# Release notes — v0.23.0

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/RELEASE.zh.md)

Release date: 2026-12-01

dsh-kingdee 0.23.0 targets DeepSeek Harness `0.2.3-alpha.3` (released 2026-11-28). This is a dependency and documentation release. The plugin API, configuration fields and tenant behavior do not change.

## Changes

- Move every `@deepseek-ai/dsh-*` devDependency from `0.2.3-alpha.2` to `0.2.3-alpha.3`.
- Move `@deepseek-ai/cordis` to `4.2.0-alpha.2` and `@deepseek-ai/schemastery` to `3.20.0-alpha.2`.
- Use the `/client` type specifier for `@deepseek-ai/dsh-client-ui-slots`, as DSH 0.2.3 recommends.
- Keep `engines.dsh` at `>=0.1.7-alpha.2 <0.3.0` and `engines.node` at `^24.22.3 || >=26.13.1`.
- Refresh the lockfile and workspace supply-chain exemptions for the new package set.

## Documentation

- Rewrite the English and Chinese guides in plain, concise language.
- Update all current-version and DSH-baseline references to `0.23.0` / `0.2.3-alpha.3`.
- Fix list order, table alignment and Chinese word order.

## Verification

- `pnpm typecheck` passes.
- `pnpm build` passes, including the browser bundle.
- `pnpm test` passes (15 tests).
- `node scripts/check-docs-language.ts` reports no problems.
- No live profile boot and no live Kingdee tenant verification were performed.

## Upgrade

```sh
dsh plugin --profile web add dsh-kingdee@0.23.0
```

The API, configuration keys and tenant behavior are unchanged. A host on DSH 0.2.3-alpha.2 can stay on 0.22.0.
