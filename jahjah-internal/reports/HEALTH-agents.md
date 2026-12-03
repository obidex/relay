# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-03T05:20:09Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 62 | 58% (21/36) | 1 (2 in 2) | 1 | 118 | 26 |
| obidex/jahjah-website | 26 | 27% (7/26) | 1.3 (4 in 3) | 0 | 17 | 42 |
| obidex/control-center | 46 | 3% (1/39) | 1.7 (5 in 3) | 2 | 2 | 19 |
| obidex/harness-kit | 17 | 88% (14/16) | 2.3 (9 in 4) | 0 | 0 | 11 |
| obidex/harness-hands | 0 | ? (0/0) | ? (0 in 0) | 0 | 0 | 0 |
| obidex/infra | 34 | 32% (11/34) | 1.2 (11 in 9) | 2 | 1 | 49 |
| obidex/roadmap | 7 | 71% (5/7) | 1 (1 in 1) | 0 | 16 | 225 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 62 read)
- obidex/jahjah-internal: partial, issue events
- obidex/control-center: partial, agent PRs (40 of 46 read)

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 0.3 (26.6% of CI) | 2.4 min; 8.1 min; 9 | 2 | 3 | 0.3 · 0 · 0 · 0.1 · 0 · 0.7 · 3.7 | 0 | 57.1% (4/7); 0 · 0 · 0 · 3 |
| obidex/harness-hands | 0 (35.2% of CI) | 0.2 min; 0.2 min; 2 | 1.5 | 0.6 | 0 · 0 · 0 · 0 · 0 · 0 · 0.4 | 0 | 75% (3/4); 1 · 0 · 0 · 0 |
| obidex/infra | 5.1 (26.8% of CI) | 7.3 min; 35 min; 12 | 1 | 2.6 | 5.1 · 0 · 0 · 1.1 · 2.4 · 10.5 · 5.7 | 4.4 | 69.2% (9/13); 1 · 1 · 0 · 2 |
| obidex/jahjah-internal | 4.8 (11.4% of CI) | 21.7 min; 49 min; 28 | 2 | 4.7 | 4.8 · 0.1 · 0 · 5.6 · 0.8 · 30.8 · 12.9 | 1.4 | 96.4% (54/56); 2 · 0 · 0 · 0 |
| obidex/jahjah-website | 3 (20.7% of CI) | 15.5 min; 203.7 min; 15 | 3 | 2.4 | 3 · 0 · 0 · 3.9 · 0.3 · 7.1 · 8.1 | 0.5 | 89.3% (25/28); 3 · 0 · 0 · 0 |
| obidex/roadmap | 0.1 (27.9% of CI) | 0.6 min; 5.1 min; 3 | 2 | 0.9 | 0.1 · 0.1 · 0 · 0 · 0 · 0.2 · 3.6 | 0 | 33.3% (1/3); 0 · 2 · 0 · 0 |

Last 7 days, from records kept since 2026-11-27T08:25:02Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

