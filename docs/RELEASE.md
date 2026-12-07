# Release notes — v0.24.0

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/RELEASE.zh.md)

Release date: 2026-12-07

dsh-kingdee 0.24.0 targets DeepSeek Harness `0.2.3-alpha.4` (released 2026-12-05). This is a dependency and documentation release. The plugin API, configuration fields and tenant behavior do not change.

## Changes

- Move every `@deepseek-ai/dsh-*` devDependency from `0.2.3-alpha.3` to `0.2.3-alpha.4`.
- Move `@deepseek-ai/cordis` to `4.2.0-alpha.3` and `@deepseek-ai/schemastery` to `3.20.0-alpha.3`.
- Keep `engines.dsh` at `>=0.1.7-alpha.2 <0.3.0` and `engines.node` at `^24.22.3 || >=26.13.1`.
- Refresh the lockfile and workspace supply-chain exemptions for the new package set.

## Documentation

- Update every current-version and DSH-baseline reference to `0.24.0` / `0.2.3-alpha.4`.
- Rewrite all English and Chinese guides in plain, direct language and cut repetition.
- Update the tool descriptions in README and USAGE; fix the document-status wording in the `kingdee-bos` skill.

## Verification

- `pnpm typecheck` passes.
- `pnpm build` passes, including the browser bundle.
- `pnpm test` passes (15 tests).
- `node scripts/check-docs-language.ts` reports no problems.
- No live profile boot and no live Kingdee tenant verification were performed.

## Upgrade

```sh
dsh plugin --profile web add dsh-kingdee@0.24.0
```

The API, configuration keys and tenant behavior are unchanged. A host on DSH 0.2.3-alpha.3 can stay on 0.23.0.
