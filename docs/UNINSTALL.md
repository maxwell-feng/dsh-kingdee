# Uninstall

English | [Chinese](https://github.com/maxwell-feng/dsh-kingdee/blob/main/docs/UNINSTALL.zh.md)

Remove **dsh-kingdee** 0.24.0 from a DSH profile.

## 1. Remove the bundle

```sh
dsh plugin --profile web remove dsh-kingdee
```

This removes the npm package, its composition layer and its entry in `dsh.profile.bundles`; no separate disable step is needed. `--profile <name>` must come before `remove`. The next profile start no longer loads the plugin, so the `kingdee_*` tools are gone.

## 2. Remove your configuration

Connection settings live in `cordis.yml` or a `kingdee` override in `cordis.patch.yml`. Delete that row and any `kingdee.*` keys. A row that only set `enabled: false` can be deleted.

## 3. Remove the secrets

Secrets live outside the plugin: in environment variables, or under `refs:` in `$DSH_HOME/.credentials.yaml`. Remove them:

```sh
# Linux, macOS
unset DSH_KINGDEE_USER DSH_KINGDEE_PASSWORD DSH_KINGDEE_APP_SECRET
```

```powershell
# Windows PowerShell
Remove-Item Env:\DSH_KINGDEE_USER -ErrorAction SilentlyContinue
Remove-Item Env:\DSH_KINGDEE_PASSWORD -ErrorAction SilentlyContinue
Remove-Item Env:\DSH_KINGDEE_APP_SECRET -ErrorAction SilentlyContinue
```

```bat
REM Windows Command Prompt
set DSH_KINGDEE_USER=
set DSH_KINGDEE_PASSWORD=
set DSH_KINGDEE_APP_SECRET=
```

If the values are in the DSH credential store, delete the same reference names from `$DSH_HOME/.credentials.yaml`; the store has no CLI verb.

## 4. Restart

Stop and start the DSH process (relaunch the app or host). There is no restart subcommand. After the restart the `kingdee_*` tools are gone.

## What stays

Logs and cached sessions may still record past calls; remove them if policy requires. For a Git checkout, delete the repository directory (for example `dsh-kingdee/`) afterwards; this does not change the DSH profile.
