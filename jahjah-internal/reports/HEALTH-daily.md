# Daily health — `germany-vpn`

<!-- index: daily health — NEEDS ATTENTION (3 item(s)) -->

**Generated (UTC):** 2026-12-07T05:00:04Z · **Verdict:** **NEEDS ATTENTION — 3 item(s)**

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
| `jahjah-agents` | enabled | 23h 31m ago | success | 0 / 3 | 2026-12-07 05:20 | ok: published HEALTH-agents.md — 7 repositories, 0 with a "?" |
| `jahjah-backup` | enabled | 2h 59m ago | success | 0 / 3 | 2026-12-08 02:00 | ok: 8.7M in 8s, 187 tables, 7 kept, 1 rotated out |
| `jahjah-cleanup` | enabled | 29m ago | success | 0 / 2 | 2026-12-07 05:30 | ok: nothing to do — 10.2 GB free on /, at or above 10 GB |
| `jahjah-gh-app-token` | enabled | 17m ago | success | 0 / 3 | 2026-12-07 05:03 | — |
| `jahjah-health` | enabled | running now | success | 0 / 3 | (running now) | ok: published HEALTH-daily.md — 2 attention item(s), 13 job(s) in the ledger |
| `jahjah-retention` | enabled | 22h 59m ago | success | 0 / 3 | 2026-12-13 06:00 | ok: 2 folder(s), 0 pruned · branches: 0 deleted |
| `jahjah-runner-watchdog` | enabled | running now | success | 0 / 2 | (running now) | ok: no runner stalled |
| `jahjah-scan-gitleaks` | enabled | 59m ago | success | 0 / 3 | 2026-12-14 04:00 | ok: published SCAN-gitleaks.md — 0 hit(s) across 2703 commits |
| `jahjah-scan-trivy` | enabled | 1h 59m ago | success | 0 / 3 | 2026-12-14 03:00 | ok: published SCAN-trivy.md — 1 targets, 0 critical, 0 high, 0 medium, 0 low |
| `jahjah-sql-live` | disabled | never | success | 3 / 3 | **NOT ARMED** | FAILED (cap tripped): 3 of 158 suite(s) did not pass against live: record_numbers_cs_rc_dn |
| `jahjah-web-backup-check` | enabled | 1h 29m ago | success | 0 / 3 | 2026-12-14 03:30 | ok: OK — sanity-production-20261207-023008.tar.gz (1h old): product=8 ok; brand=4 ok; ca |
| `jahjah-web-backup` | enabled | 2h 29m ago | success | 0 / 3 | 2026-12-08 02:30 | ok: 250K in 3s, 25 documents, 7 kept, 1 rotated out |
| `jahjah-web-truth` | enabled | 6d 23h ago | success | 0 / 3 | 2026-12-07 05:30 | ok: build **clean**, verify 0 FAIL · 0 WARN · 55 pages, 56 page(s), 3 live issue(s) |

A job disables its own timer when its consecutive failures reach the cap in its row
(**3** unless the row says otherwise) and publishes `ALERT-<job>-disabled.md` next to this file.

**Branch sweep:** 2026-11-29T06:00:14Z deleted 1 merged branch(es) on jahjah-internal.

**Disk cleanup:** 2026-12-07 — 8.6 GB → 10.1 GB free on /, 1.5 GB freed; skipped: gha-infra-chores (running a job).

## Database backup

| | |
|---|---|
| Newest dump | 2h 59m ago |
| Size | 8.7M |
| Tables in it | 187 |
| Last dump took | 8s |
| Dumps kept | 7 (7 nights) |
| Space used | 60M |

Dumps stay on the box in `/var/lib/jj-db/dumps` (mode 700) and are never published.

## Website catalogue backup

| | |
|---|---|
| Newest export | 2h 29m ago |
| Size | 250K |
| Documents in it | 25 |
| Exports kept | 7 (7 nights) |

The Sanity catalogue, exported nightly by `jahjah-web-backup` into `/root/backups/web`
(mode 700) and never published. **Older than 30h raises an attention item** — a unit whose
conditions fail is skipped rather than failed, so freshness is the only signal that sees it.

## Website backup integrity

| | |
|---|---|
| Verdict | **OK** |
| Last checked | 1h 29m ago |
| Detail | sanity-production-20261207-023008.tar.gz (1h old): product=8 ok; brand=4 ok; category=11 ok; 4 image reference(s), all present; 4 image file(s) in the archive; 25 documents total |

`jahjah-web-backup-check`, Mondays 03:30 UTC: it unpacks the newest archive and compares its
product, brand and category counts with the LIVE Sanity dataset, then checks that every image
the exported documents point at is actually inside the archive. **Freshness above says an
archive exists; this says it is a copy of the catalogue.** A mismatch is a finding, not a
failed job, so it never appears in the fleet table — only here.

## Host

| | |
|---|---|
| Disk `/` | 26G used of 38G (72%), 11G free |
| Memory | 1179 MB used of 3819 MB (30%), 2640 MB available |
| Swap | 286 MB used of 4095 MB (6%) |
| Load | 0.08, 0.14, 0.12 (over 2 cores) |
| Uptime | 1 week, 3 days, 3 hours, 54 minutes |

## SSH attack blocking (fail2ban — active)

| Jail | Banned in last 24h | Currently banned | Banned ever |
|---|---|---|---|
| `sshd` | 30 | 0 | 87 |

Counts only. Addresses are deliberately not published.

## VPN peers (wg0 — up)

10 peer(s) configured, 2 have never completed a handshake.

| Peer | Last handshake |
|---|---|
| peer 1 | never |
| peer 2 | 1m ago |
| peer 3 | 2d 20h ago |
| peer 4 | never |
| peer 5 | 8h 49m ago |
| peer 6 | 2h 39m ago |
| peer 7 | 15h 51m ago |
| peer 8 | 1d 9h ago |
| peer 9 | 15h 43m ago |
| peer 10 | 1m ago |

Peers are numbered, not named. Keys and endpoint addresses are deliberately not published.

## Containers (docker — up)

| Container | State | Status |
|---|---|---|
| `portainer` | running | Up 9 days |

## Database credential

| | |
|---|---|
| Credential precondition | OK |

One daily check that the box can still reach the database as configured (`D237`).
**Deliberately a bare token.** This page is world-readable; exactly what is checked, and
what a change would mean, is operational detail that belongs on the box. The attention list
and `docs/pitfalls/*` carry it. This row only says whether to go and look.
