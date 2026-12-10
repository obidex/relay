# Weekly dependency + image scan (trivy)

<!-- index: weekly trivy scan — NO known vulnerabilities found -->

**Generated (UTC):** 2026-12-10T03:47:20Z · **trivy 0.74.0** · **1 target(s)** (1 repo + 0 image(s))

Overwritten in place each week. Git history is the archive.

## Verdict

**No known vulnerabilities were found in any target.** Explicitly: zero findings, at every
severity, across the repo's dependencies and every docker image on the box.

## By target

| Target | Critical | High | Medium | Low | Unknown |
|---|---|---|---|---|---|
| `repo: jahjah-internal (npm, main bc28006)` | 0 | 0 | 0 | 0 | 0 |

## Top items (critical and high only)

None. **No critical or high finding exists in any target.**

## What was scanned

- `trivy fs --scanners vuln` over the ERP's `package-lock.json` on main (bc2800657e3d607bd955fbc3654e0c53ca8574c9) — the npm dependency tree.
- `trivy image --scanners vuln` over every image in the local docker store.
- Only the vulnerability scanner runs. The secret scanner is deliberately off here —
  secrets are covered by `SCAN-gitleaks.md`, which is built to publish a hit without
  publishing the secret.
