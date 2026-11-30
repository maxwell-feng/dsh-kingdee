# Upgrade

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/UPDATE.zh.md)

Upgrade **dsh-kingdee** in a DSH profile. The current release is 0.23.0 on DSH baseline 0.2.3-alpha.3.

## Before you upgrade

1. Read the target version's entry in [CHANGELOG.md](./CHANGELOG.md); breaking changes are marked there.
2. Back up connection settings in `cordis.yml` or the settings document. Secrets stay in the environment or credential store, outside plugin config.

## Upgrade steps

```sh
# Update the installed bundle (--profile comes before the subcommand)
dsh plugin --profile web update dsh-kingdee

# Or pin the exact version
dsh plugin --profile web add dsh-kingdee@0.23.0

# If you build the host half from source
pnpm install && pnpm run build
```

Restart DSH after updating: stop and start the process, or relaunch the app. There is no restart subcommand.

## What changed in 0.23.0

Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.3-alpha.2` to `0.2.3-alpha.3`; cordis moves to `4.2.0-alpha.2` and schemastery to `3.20.0-alpha.2`. The `@deepseek-ai/dsh-client-ui-slots` type reference now uses the `/client` entry. The lockfile and workspace supply-chain exemption are refreshed.

`engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0` and `engines.node` stays `^24.22.3 || >=26.13.1`. The plugin API, configuration fields and tenant behavior are unchanged. A host on DSH 0.2.3-alpha.2 can stay on 0.22.0.

## Verify

Typecheck, build and 15 tests pass against DSH 0.2.3-alpha.3. No live profile boot or Kingdee tenant verification was performed.

## Rollback

```sh
dsh plugin --profile web add dsh-kingdee@0.22.0
```

Restart the host and run a query to verify the connection. Older releases are in [CHANGELOG.md](./CHANGELOG.md).
