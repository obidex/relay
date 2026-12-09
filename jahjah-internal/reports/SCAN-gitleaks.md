# Weekly committed-secret scan (gitleaks)

<!-- index: weekly gitleaks scan — 1 HIT(S), see the alert -->

**Generated (UTC):** 2026-12-09T23:13:59Z · **gitleaks 8.30.1** · **full history of 2 repositories**

Overwritten in place each week. Git history is the archive.

## Verdict

# CRITICAL — 1 HIT(S)

A secret appears to have been committed. **Treat every hit as live and compromised until
proven otherwise** — rotate the credential first, clean history second. A secret in git
history is not removed by deleting it from the current files.

See `ALERT-gitleaks-2026-12-09.md` next to this file.

## By repository

| Repository | Result | History read |
|---|---|---|
| jahjah-internal (ERP, private) | **1 HIT(S)** | 1456 commits, every branch, main `cf360bb` |
| relay (public) | clean | 2301 commits |

## Findings

**The secret itself is deliberately not shown.** This file is public; printing the value
would publish the very thing the scan exists to catch. Read the value on the box with
`git show <commit>:<file>`.

| Repository | Rule | File | Line | Commit | Committed |
|---|---|---|---|---|---|
| jahjah-internal (ERP, private) | `generic-api-key` | `src/app/(app)/assembly/actions.test.ts` | 53 | `93c2662c9` | 2026-11-21 |

## What was scanned

- `gitleaks git` over the FULL history of the ERP (every branch and tag, fetched from GitHub at the
  start of this run into the job's own mirror) and of `/opt/jahjah/relay`.
- With the same pinned config as the pull-request gate: gitleaks' default rules with their path
  allowlists cut, never a config file from the scanned repository.
- Full history, not the working tree: a secret removed in a later commit is still in the
  repository and still has to be rotated.
- The same scanner runs as a blocking gate on every pull request, so a new secret is
  caught at the PR rather than waiting for this weekly pass.
