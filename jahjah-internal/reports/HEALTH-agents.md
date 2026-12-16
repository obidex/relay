# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-16T05:20:00Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 82 | 19% (7/36) | 0 (0 in 1) | 2 | 118 | 3 |
| obidex/jahjah-website | 81 | 13% (5/38) | ? (0 in 0) | 4 | 71 | 266 |
| obidex/control-center | 20 | 15% (3/20) | ? (0 in 0) | 0 | 3 | 36 |
| obidex/harness-kit | 14 | 64% (9/14) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/harness-hands | 2 | 100% (2/2) | ? (0 in 0) | 0 | 0 | 2 |
| obidex/infra | 29 | 24% (7/29) | 1.5 (3 in 2) | 1 | 2 | 28 |
| obidex/roadmap | 0 | ? (0/0) | ? (0 in 0) | 0 | 14 | 28 |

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
| obidex/control-center | 0.6 (28% of CI) | 3.7 min; 9.7 min; 22 | 2 | 4 | 0.6 · 0 · 0 · 0.1 · 0 · 1.3 · 3.7 | 0.1 | 100% (15/15); 0 · 0 · 0 · 0 |
| obidex/harness-hands | 0 (33.4% of CI) | 0.2 min; 0.4 min; 13 | 2 | 1.9 | 0 · 0 · 0 · 0 · 0 · 0.1 · 1.8 | 0 | 100% (13/13); 0 · 0 · 0 · 0 |
| obidex/infra | 19.2 (27.7% of CI) | 44.7 min; 92.2 min; 35 | 3 | 5 | 19.2 · 1.6 · 0 · 1.4 · 6.5 · 40.7 · 5.1 | 2.7 | 73.3% (22/30); 4 · 4 · 0 · 0 |
| obidex/jahjah-internal | 29.7 (18.3% of CI) | 47.2 min; 317 min; 63 | 3 | 11 | 29.7 · 1.8 · 0 · 59.5 · 4.8 · 66.3 · 22.1 | 5.8 | 42% (42/100); 46 · 12 · 0 · 0 |
| obidex/jahjah-website | 41.5 (24.6% of CI) | 248.5 min; 763.5 min; 100 | 5 | 14.7 | 41.5 · 4.4 · 0 · 89 · 4.2 · 29.3 · 26.2 | 10.5 | 60% (69/115); 33 · 4 · 0 · 9 |
| obidex/roadmap | 0 (?% of CI) | ? min; ? min; 0 | ? | 0 | 0 · 0 · 0 · 0 · 0 · 0 · 6.4 | 0 | - |

Last 7 days, from records kept since 2026-12-06T04:35:27Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

