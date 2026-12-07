# Weekly dependency + image scan (trivy)

<!-- index: weekly trivy scan — NO known vulnerabilities found -->

**Generated (UTC):** 2026-12-07T03:00:06Z · **trivy 0.74.0** · **1 target(s)** (1 repo + 0 image(s))

Overwritten in place each week. Git history is the archive.

## Verdict

**No known vulnerabilities were found in any target.** Explicitly: zero findings, at every
severity, across the repo's dependencies and every docker image on the box.

## By target

| Target | Critical | High | Medium | Low | Unknown |
|---|---|---|---|---|---|
| `repo: jahjah-internal (npm, main c14df54)` | 0 | 0 | 0 | 0 | 0 |

## Top items (critical and high only)

None. **No critical or high finding exists in any target.**

## What was scanned

- `trivy fs --scanners vuln` over the ERP's `package-lock.json` on main (c14df54452b87d1fa810c71a958258810e0f4dfd) — the npm dependency tree.
- `trivy image --scanners vuln` over every image in the local docker store.
- Only the vulnerability scanner runs. The secret scanner is deliberately off here —
  secrets are covered by `SCAN-gitleaks.md`, which is built to publish a hit without
  publishing the secret.
