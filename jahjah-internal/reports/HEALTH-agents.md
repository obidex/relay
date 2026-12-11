# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-11T05:20:10Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 88 | 8% (3/38) | ? (0 in 0) | 0 | 104 | 9 |
| obidex/jahjah-website | 104 | 21% (8/39) | 0 (0 in 3) | 7 | 19 | 365 |
| obidex/control-center | 35 | 26% (9/35) | 1 (5 in 5) | 2 | 1 | 32 |
| obidex/harness-kit | 22 | 76% (16/21) | ? (0 in 0) | 0 | 0 | 11 |
| obidex/harness-hands | 3 | 100% (3/3) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/infra | 36 | 47% (17/36) | 1.5 (3 in 2) | 2 | 1 | 52 |
| obidex/roadmap | 5 | 60% (3/5) | ? (0 in 0) | 0 | 22 | 131 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 88 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-website: partial, agent PRs (40 of 104 read)
- obidex/jahjah-website: partial, issue events
- obidex/jahjah-website: partial, comments

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 0.9 (29.3% of CI) | 3.9 min; 9.8 min; 37 | 2 | 6.3 | 0.9 · 0 · 0 · 0.1 · 0 · 2.2 · 5.3 | 0.4 | 100% (18/18); 0 · 0 · 0 · 0 |
| obidex/harness-hands | 0 (33.9% of CI) | 0.2 min; 0.4 min; 15 | 2 | 2.1 | 0 · 0 · 0 · 0 · 0 · 0.1 · 1.5 | 0 | 100% (15/15); 0 · 0 · 0 · 0 |
| obidex/infra | 18.6 (26.9% of CI) | 41.5 min; 72 min; 44 | 2 | 6.3 | 18.6 · 0.8 · 0 · 1.9 · 8.2 · 39.6 · 15.6 | 4.8 | 79.4% (27/34); 3 · 4 · 0 · 0 |
| obidex/jahjah-internal | 34.9 (19.5% of CI) | 118.6 min; 810.5 min; 64 | 3 | 11.1 | 34.9 · 3.1 · 0 · 73.7 · 3.7 · 63.5 · 22.3 | 9.2 | 26.7% (35/131); 56 · 12 · 0 · 28 |
| obidex/jahjah-website | 40.4 (25.1% of CI) | 110 min; 492 min; 110 | 5 | 16.6 | 40.4 · 2.3 · 0 · 70.3 · 2.6 · 45.1 · 29.3 | 6.2 | 66.7% (80/120); 33 · 0 · 0 · 7 |
| obidex/roadmap | 0.1 (22.9% of CI) | 2.1 min; 5.5 min; 5 | 4 | 0.7 | 0.1 · 0 · 0 · 0 · 0 · 0.2 · 11.5 | 0 | 66.7% (2/3); 0 · 1 · 0 · 0 |

Last 7 days, from records kept since 2026-12-01T05:20:27Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

