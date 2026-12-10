# CRITICAL ALERT — 1 committed secret(s) found

<!-- index: CRITICAL — gitleaks found 1 committed secret(s) on 2026-12-10 -->

**When (UTC):** 2026-12-10T01:27:09Z
**Found by:** `jahjah-scan-gitleaks` on the VPS work engine

A secret appears in the history of a repository belonging to this project.

## Do these in order

1. **Rotate the credential now.** Assume it is compromised. A private repo is not a
   safe place for a secret, and the relay repo is public outright.
2. **Then** read the value on the box to understand what it was:
   `git show <commit>:<file>` — the table below has both.
3. **Then** clean the history, and force-push only after the rotation is done.
4. Check `docs/pitfalls/docs-mirror.md` if the file is one the app serves publicly.

## The hits

The secret value is deliberately not printed — this file is public.

| Repository | Rule | File | Line | Commit | Committed |
|---|---|---|---|---|---|
| jahjah-internal (ERP, private) | `generic-api-key` | `src/app/(app)/assembly/actions.test.ts` | 53 | `93c2662c9` | 2026-11-21 |

Full scan detail: `SCAN-gitleaks.md` next to this file.
