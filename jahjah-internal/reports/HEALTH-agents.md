# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-14T05:20:05Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 82 | 19% (7/36) | 0 (0 in 1) | 2 | 113 | 3 |
| obidex/jahjah-website | 81 | 13% (5/38) | ? (0 in 0) | 4 | 21 | 267 |
| obidex/control-center | 20 | 15% (3/20) | ? (0 in 0) | 0 | 3 | 36 |
| obidex/harness-kit | 14 | 64% (9/14) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/harness-hands | 2 | 100% (2/2) | ? (0 in 0) | 0 | 0 | 2 |
| obidex/infra | 29 | 24% (7/29) | 1.5 (3 in 2) | 1 | 2 | 28 |
| obidex/roadmap | 0 | ? (0/0) | ? (0 in 0) | 0 | 13 | 28 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 82 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-website: partial, agent PRs (40 of 81 read)
- obidex/jahjah-website: partial, issue events
- obidex/jahjah-website: partial, comments

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 0.6 (28% of CI) | 3.7 min; 9.7 min; 23 | 2 | 4.1 | 0.6 · 0 · 0 · 0.1 · 0 · 1.3 · 3.6 | 0.1 | 100% (16/16); 0 · 0 · 0 · 0 |
| obidex/harness-hands | 0 (34.8% of CI) | 0.2 min; 0.4 min; 14 | 2 | 2 | 0 · 0 · 0 · 0 · 0 · 0.1 · 1.9 | 0 | 100% (14/14); 0 · 0 · 0 · 0 |
| obidex/infra | 19.7 (28% of CI) | 43.7 min; 92.2 min; 36 | 3 | 5.1 | 19.7 · 1.6 · 0 · 1.4 · 6.5 · 41.1 · 5.2 | 2.7 | 74.2% (23/31); 4 · 4 · 0 · 0 |
| obidex/jahjah-internal | 29.7 (18.3% of CI) | 60 min; 418 min; 63 | 3 | 11 | 29.7 · 1.8 · 0 · 59.5 · 4.8 · 66.3 · 22.8 | 5.8 | 42.9% (42/98); 44 · 12 · 0 · 0 |
| obidex/jahjah-website | 41.5 (24.6% of CI) | 246.4 min; 788.1 min; 96 | 5 | 14.7 | 41.5 · 4.4 · 0 · 89 · 4.2 · 29.3 · 25.9 | 10 | 58.8% (67/114); 34 · 4 · 0 · 9 |
| obidex/roadmap | 0 (?% of CI) | ? min; ? min; 0 | ? | 0 | 0 · 0 · 0 · 0 · 0 · 0 · 8.5 | 0 | - |

Last 7 days, from records kept since 2026-12-04T04:39:24Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

