# Daily health — `germany-vpn`

<!-- index: daily health — NEEDS ATTENTION (3 item(s)) -->

**Generated (UTC):** 2026-12-03T05:00:14Z · **Verdict:** **NEEDS ATTENTION — 3 item(s)**

Overwritten in place once a day. Git history is the archive — the previous days are in
this file's commit log, not in extra files. **If the timestamp above is more than ~26 hours
old, the health job itself has stopped and nothing here can be trusted as current.**

## Needs attention

- `jahjah-sql-live.timer` is not armed — it will never fire
- `jahjah-sql-live.timer` is `disabled`, not enabled
- `jahjah-sql-live` has 3 consecutive failure(s)

## The automation fleet

Every `jahjah-*` timer on the box. **Armed** is the one that catches the silent failure:
a timer can be `enabled` and still have no next elapse, in which case it never fires.

| Job | Enabled | Last run | Result | Consecutive failures | Next run (UTC) | Last run said |
|---|---|---|---|---|---|---|
| `jahjah-agents` | enabled | 23h 33m ago | success | 0 / 3 | 2026-12-03 05:20 | ok: published HEALTH-agents.md — 6 repositories, 0 with a "?" |
| `jahjah-backup` | enabled | 3h 0m ago | success | 0 / 3 | 2026-12-04 02:00 | ok: 8.6M in 7s, 183 tables, 7 kept, 1 rotated out |
| `jahjah-cleanup` | enabled | 29m ago | success | 0 / 2 | 2026-12-03 05:30 | ok: 7.3 GB → 8.3 GB free on /, 1.0 GB freed; skipped: gha-internal (running a job) gha-w |
| `jahjah-gh-app-token` | enabled | 1m ago | success | 0 / 3 | 2026-12-03 05:18 | — |
| `jahjah-health` | enabled | running now | success | 0 / 3 | (running now) | ok: published HEALTH-daily.md — 3 attention item(s), 13 job(s) in the ledger |
| `jahjah-retention` | enabled | 3d 22h ago | success | 0 / 3 | 2026-12-06 06:00 | ok: 2 folder(s), 0 pruned · branches: 1 deleted |
| `jahjah-runner-watchdog` | enabled | running now | success | 0 / 2 | (running now) | ok: no runner stalled |
| `jahjah-scan-gitleaks` | enabled | 3d 1h ago | success | 0 / 3 | 2026-12-07 04:00 | ok: published SCAN-gitleaks.md — 0 hit(s) across 2678 commits |
| `jahjah-scan-trivy` | enabled | 3d 1h ago | success | 0 / 3 | 2026-12-07 03:00 | ok: published SCAN-trivy.md — 1 targets, 0 critical, 0 high, 0 medium, 0 low |
| `jahjah-sql-live` | disabled | never | success | 3 / 3 | **NOT ARMED** | FAILED (cap tripped): 2 of 134 suite(s) did not pass against live: permission_system_tests |
| `jahjah-web-backup-check` | enabled | 3d 1h ago | success | 0 / 3 | 2026-12-07 03:30 | ok: OK — sanity-production-20261130-023012.tar.gz (1h old): product=8 ok; brand=4 ok; ca |
| `jahjah-web-backup` | enabled | 2h 30m ago | success | 0 / 3 | 2026-12-04 02:30 | ok: 8.9K in 6s, 24 documents, 7 kept, 1 rotated out |
| `jahjah-web-truth` | enabled | 2d 23h ago | success | 0 / 3 | 2026-12-07 05:30 | ok: build **clean**, verify 0 FAIL · 0 WARN · 55 pages, 56 page(s), 3 live issue(s) |

A job disables its own timer when its consecutive failures reach the cap in its row
(**3** unless the row says otherwise) and publishes `ALERT-<job>-disabled.md` next to this file.

**Branch sweep:** 2026-11-29T06:00:14Z deleted 1 merged branch(es) on jahjah-internal.

**Disk cleanup:** 2026-12-03 — 7.3 GB → 8.3 GB free on /, 1.0 GB freed; skipped: gha-internal (running a job) gha-website (running a job).

## Database backup

| | |
|---|---|
| Newest dump | 3h 0m ago |
| Size | 8.6M |
| Tables in it | 183 |
| Last dump took | 7s |
| Dumps kept | 7 (7 nights) |
| Space used | 60M |

Dumps stay on the box in `/var/lib/jj-db/dumps` (mode 700) and are never published.

## Website catalogue backup

| | |
|---|---|
| Newest export | 2h 30m ago |
| Size | 8.9K |
| Documents in it | 24 |
| Exports kept | 7 (7 nights) |

The Sanity catalogue, exported nightly by `jahjah-web-backup` into `/root/backups/web`
(mode 700) and never published. **Older than 30h raises an attention item** — a unit whose
conditions fail is skipped rather than failed, so freshness is the only signal that sees it.

## Website backup integrity

| | |
|---|---|
| Verdict | **OK** |
| Last checked | 3d 1h ago |
| Detail | sanity-production-20261130-023012.tar.gz (1h old): product=8 ok; brand=4 ok; category=11 ok; 0 image reference(s), all present; 0 image file(s) in the archive; 24 documents total |

`jahjah-web-backup-check`, Mondays 03:30 UTC: it unpacks the newest archive and compares its
product, brand and category counts with the LIVE Sanity dataset, then checks that every image
the exported documents point at is actually inside the archive. **Freshness above says an
archive exists; this says it is a copy of the catalogue.** A mismatch is a finding, not a
failed job, so it never appears in the fleet table — only here.

## Host

| | |
|---|---|
| Disk `/` | 28G used of 38G (79%), 7.9G free |
| Memory | 1325 MB used of 3819 MB (34%), 2494 MB available |
| Swap | 899 MB used of 4095 MB (21%) |
| Load | 3.66, 5.58, 5.75 (over 2 cores) |
| Uptime | 6 days, 3 hours, 55 minutes |

## SSH attack blocking (fail2ban — active)

| Jail | Banned in last 24h | Currently banned | Banned ever |
|---|---|---|---|
| `sshd` | 41 | 0 | 40 |

Counts only. Addresses are deliberately not published.

## VPN peers (wg0 — up)

9 peer(s) configured, 3 have never completed a handshake.

| Peer | Last handshake |
|---|---|
| peer 1 | never |
| peer 2 | 8h 6m ago |
| peer 3 | 1d 10h ago |
| peer 4 | never |
| peer 5 | never |
| peer 6 | 0m ago |
| peer 7 | 16h 24m ago |
| peer 8 | 3d 17h ago |
| peer 9 | 0m ago |

Peers are numbered, not named. Keys and endpoint addresses are deliberately not published.

## Containers (docker — up)

| Container | State | Status |
|---|---|---|
| `portainer` | running | Up 5 days |

## Database credential

| | |
|---|---|
| Credential precondition | OK |

One daily check that the box can still reach the database as configured (`D237`).
**Deliberately a bare token.** This page is world-readable; exactly what is checked, and
what a change would mean, is operational detail that belongs on the box. The attention list
and `docs/pitfalls/*` carry it. This row only says whether to go and look.
