# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-04T05:20:05Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 51 | 56% (20/36) | 0 (0 in 1) | 1 | 146 | 20 |
| obidex/jahjah-website | 47 | 18% (7/39) | 1.3 (5 in 4) | 1 | 18 | 124 |
| obidex/control-center | 63 | 13% (5/38) | 2 (2 in 1) | 1 | 6 | 38 |
| obidex/harness-kit | 19 | 84% (16/19) | 1.5 (3 in 2) | 0 | 0 | 12 |
| obidex/harness-hands | 0 | ? (0/0) | ? (0 in 0) | 0 | 0 | 0 |
| obidex/infra | 33 | 38% (12/32) | 1.7 (10 in 6) | 2 | 1 | 37 |
| obidex/roadmap | 6 | 67% (4/6) | 1 (1 in 1) | 0 | 22 | 204 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 51 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-internal: partial, comments
- obidex/jahjah-website: partial, agent PRs (40 of 47 read)
- obidex/jahjah-website: partial, issue events
- obidex/control-center: partial, agent PRs (40 of 63 read)

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 1 (27.8% of CI) | 4.6 min; 8.1 min; 44 | 2 | 8.1 | 1 · 0 · 0 · 0.1 · 0.1 · 2.4 · 6.9 | 0.4 | 83.3% (20/24); 0 · 0 · 0 · 4 |
| obidex/harness-hands | 0 (40.3% of CI) | 0.2 min; 0.2 min; 9 | 2 | 1.3 | 0 · 0 · 0 · 0 · 0 · 0 · 0.9 | 0 | 90.9% (10/11); 1 · 0 · 0 · 0 |
| obidex/infra | 10.4 (28% of CI) | 35 min; 94.4 min; 29 | 3 | 4.3 | 10.4 · 0.7 · 0 · 2.4 · 3.1 · 20.5 · 12.1 | 9.6 | 82.8% (24/29); 1 · 2 · 0 · 2 |
| obidex/jahjah-internal | 12.8 (13.8% of CI) | 23.9 min; 163 min; 38 | 2 | 6.6 | 12.8 · 3.2 · 0 · 22.8 · 1.2 · 52.5 · 19.3 | 7.4 | 88.6% (78/88); 6 · 4 · 0 · 0 |
| obidex/jahjah-website | 6.1 (17.8% of CI) | 73.9 min; 423.9 min; 24 | 3 | 4.7 | 6.1 · 0.4 · 0 · 14.1 · 0.6 · 12.9 · 14 | 1.5 | 81.6% (40/49); 9 · 0 · 0 · 0 |
| obidex/roadmap | 0.1 (27.9% of CI) | 1.5 min; 5.1 min; 6 | 3 | 0.9 | 0.1 · 0.1 · 0 · 0 · 0 · 0.2 · 6.7 | 0 | 66.7% (4/6); 0 · 2 · 0 · 0 |

Last 7 days, from records kept since 2026-11-27T08:25:02Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

