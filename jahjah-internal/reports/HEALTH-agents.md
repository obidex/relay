# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-13T05:20:00Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 100 | 19% (7/36) | 0 (0 in 1) | 2 | 107 | 3 |
| obidex/jahjah-website | 79 | 18% (7/38) | ? (0 in 0) | 6 | 11 | 317 |
| obidex/control-center | 20 | 15% (3/20) | ? (0 in 0) | 0 | 2 | 36 |
| obidex/harness-kit | 15 | 73% (11/15) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/harness-hands | 2 | 100% (2/2) | ? (0 in 0) | 0 | 0 | 2 |
| obidex/infra | 29 | 24% (7/29) | 1.5 (3 in 2) | 1 | 1 | 29 |
| obidex/roadmap | 0 | ? (0/0) | ? (0 in 0) | 0 | 11 | 40 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 100 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-website: partial, agent PRs (40 of 79 read)
- obidex/jahjah-website: partial, issue events
- obidex/jahjah-website: partial, comments

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 0.6 (28.3% of CI) | 3.7 min; 9.7 min; 22 | 2 | 4 | 0.6 · 0 · 0 · 0.1 · 0 · 1.3 · 3.7 | 0.1 | 100% (15/15); 0 · 0 · 0 · 0 |
| obidex/harness-hands | 0 (34.4% of CI) | 0.2 min; 0.4 min; 13 | 2 | 1.9 | 0 · 0 · 0 · 0 · 0 · 0.1 · 1.5 | 0 | 100% (13/13); 0 · 0 · 0 · 0 |
| obidex/infra | 19 (27.6% of CI) | 44.7 min; 92.2 min; 35 | 3 | 5 | 19 · 1.6 · 0 · 1.4 · 6.5 · 40.4 · 5.3 | 2.7 | 73.3% (22/30); 4 · 4 · 0 · 0 |
| obidex/jahjah-internal | 34.3 (18.1% of CI) | 59.5 min; 648.9 min; 79 | 3 | 13.6 | 34.3 · 2.1 · 0 · 71.2 · 5 · 76.3 · 25.5 | 5.9 | 37.7% (46/122); 63 · 13 · 0 · 0 |
| obidex/jahjah-website | 36.8 (23.4% of CI) | 220.8 min; 860.8 min; 87 | 5 | 13.1 | 36.8 · 3.7 · 0 · 82.9 · 4.3 · 29.9 · 21.8 | 10.1 | 54.9% (56/102); 30 · 3 · 0 · 13 |
| obidex/roadmap | 0 (?% of CI) | ? min; ? min; 0 | ? | 0 | 0 · 0 · 0 · 0 · 0 · 0 · 8.8 | 0 | - |

Last 7 days, from records kept since 2026-12-03T05:10:13Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

