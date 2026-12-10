# Weekly committed-secret scan (gitleaks)

<!-- index: weekly gitleaks scan — ZERO secrets found in either repo history -->

**Generated (UTC):** 2026-12-10T03:35:03Z · **gitleaks 8.30.1** · **full history of 2 repositories**

Overwritten in place each week. Git history is the archive.

## Verdict

**ZERO secrets found.** Explicitly: gitleaks read every commit in the full history of both
the ERP repo and the public relay repo — 3768 commits in total — and found no key, token,
password or connection string in any of them.

## By repository

| Repository | Result | History read |
|---|---|---|
| jahjah-internal (ERP, private) | clean | 1462 commits, every branch, main `bc28006` |
| relay (public) | clean | 2306 commits |

## Findings

None.

## What was scanned

- `gitleaks git` over the FULL history of the ERP (every branch and tag, fetched from GitHub at the
  start of this run into the job's own mirror) and of `/opt/jahjah/relay`.
- With the same pinned config as the pull-request gate: gitleaks' default rules with their path
  allowlists cut, never a config file from the scanned repository.
- 1 known finding(s) skipped by exact fingerprint (commit, file, rule, line), each triaged as not a
  secret; the list lives in infra (`scan-gitleaks.sh`, I199), never in a scanned repository.
- Full history, not the working tree: a secret removed in a later commit is still in the
  repository and still has to be rotated.
- The same scanner runs as a blocking gate on every pull request, so a new secret is
  caught at the PR rather than waiting for this weekly pass.
