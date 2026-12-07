---
name: Setup or configuration problem
about: Report install, credential, network or SSRF problems before the first successful call.
title: "[Setup] "
labels: ["setup", "question"]
assignees: ""
---

## Summary
> Describe what fails during install, configuration or login.

## Where it fails
- [ ] Adding or enabling the plugin in the DSH profile
- [ ] Credential lookup (`dsh-credentials`)
- [ ] Login to the Kingdee tenant
- [ ] First tool call after a seemingly successful login
- [ ] Other (explain below)

## Steps to reproduce
1. …
2. …

## Expected vs actual
- **Expected:** …
- **Actual:** …

## Environment
- DSH version:
- Plugin version (v0.x.x / tag / commit):
- DSH profile name:
- Install method (`dsh plugin add` / npm / Git URL / local path):
- Node version:
- OS:
- Kingdee version & tenant:
- Tenant kind (public cloud / private cloud / on-premise):
- Auth mode (`user` / `app`), and whether the app secret is set:
- `mock` enabled (yes/no):
- `baseUrl` in use (redact the tenant id if needed):

## Error
> Paste the exact error text or `kd/*` code (redact secrets).

## Minimal config
```yaml
# The kingdee section of cordis.yml (redact secrets)
```

## What you already checked
- [ ] The credential reference in config matches the stored key
- [ ] The tenant host passes the literal-host filter (not localhost, loopback or a private literal; DNS is not resolved; see docs/CONFIG.md)
- [ ] `mock` mode works, so the plugin itself loads
- [ ] DNS and any proxy in front of DSH can reach the tenant host

## Logs
> Relevant log excerpts (redacted).

## Attachments
> Screenshots, packet captures, log files.
