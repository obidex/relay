# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-05T05:20:03Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 24 | 23% (5/22) | ? (0 in 0) | 1 | 135 | 20 |
| obidex/jahjah-website | 67 | 26% (10/39) | 1.5 (9 in 6) | 1 | 19 | 231 |
| obidex/control-center | 71 | 24% (9/38) | 1.2 (7 in 6) | 2 | 8 | 42 |
| obidex/harness-kit | 11 | 82% (9/11) | 0 (0 in 1) | 0 | 1 | 6 |
| obidex/harness-hands | 0 | ? (0/0) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/infra | 37 | 44% (16/36) | 1.8 (9 in 5) | 0 | 1 | 41 |
| obidex/roadmap | 4 | 50% (2/4) | ? (0 in 0) | 0 | 22 | 183 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-website: partial, agent PRs (40 of 67 read)
- obidex/jahjah-website: partial, issue events
- obidex/control-center: partial, agent PRs (40 of 71 read)

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 1.3 (26.5% of CI) | 4.7 min; 8.7 min; 55 | 2 | 9.9 | 1.3 · 0 · 0 · 0.1 · 0.1 · 3.5 · 7.9 | 0.7 | 92.9% (26/28); 0 · 0 · 0 · 2 |
| obidex/harness-hands | 0 (40.7% of CI) | 0.2 min; 0.2 min; 10 | 2 | 1.4 | 0 · 0 · 0 · 0 · 0 · 0 · 0.9 | 0 | 91.7% (11/12); 1 · 0 · 0 · 0 |
| obidex/infra | 14.3 (28.2% of CI) | 39.6 min; 94.4 min; 38 | 3 | 5.6 | 14.3 · 0.7 · 0 · 4.3 · 4.6 · 26.8 · 25.9 | 17.1 | 84.8% (28/33); 2 · 2 · 0 · 1 |
| obidex/jahjah-internal | 12.5 (11.6% of CI) | 159.3 min; 742.8 min; 19 | 3 | 3.6 | 12.5 · 4.2 · 0 · 31.2 · 1.2 · 58.6 · 17 | 9.9 | 77.3% (58/75); 13 · 4 · 0 · 0 |
| obidex/jahjah-website | 12.1 (18.2% of CI) | 125.1 min; 545.9 min; 55 | 4 | 8.3 | 12.1 · 1.1 · 0 · 26.8 · 0.8 · 25.9 · 21.7 | 2.6 | 80% (60/75); 13 · 1 · 0 · 1 |
| obidex/roadmap | 0.1 (30.6% of CI) | 1.7 min; 3 min; 6 | 3 | 0.9 | 0.1 · 0.1 · 0 · 0 · 0 · 0.2 · 8 | 0 | 80% (4/5); 0 · 1 · 0 · 0 |

Last 7 days, from records kept since 2026-11-27T08:25:02Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

