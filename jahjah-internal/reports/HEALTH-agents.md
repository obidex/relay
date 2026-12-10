# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-10T05:20:10Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 75 | 5% (2/38) | ? (0 in 0) | 1 | 107 | 8 |
| obidex/jahjah-website | 109 | 18% (7/39) | 0 (0 in 3) | 7 | 21 | 380 |
| obidex/control-center | 75 | 29% (11/38) | 1 (5 in 5) | 2 | 2 | 49 |
| obidex/harness-kit | 22 | 71% (15/21) | 0 (0 in 1) | 0 | 0 | 12 |
| obidex/harness-hands | 1 | 100% (1/1) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/infra | 41 | 44% (17/39) | 2 (4 in 2) | 2 | 1 | 73 |
| obidex/roadmap | 5 | 60% (3/5) | ? (0 in 0) | 0 | 33 | 211 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 75 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-internal: partial, comments
- obidex/jahjah-website: partial, agent PRs (40 of 109 read)
- obidex/jahjah-website: partial, issue events
- obidex/control-center: partial, agent PRs (40 of 75 read)
- obidex/infra: partial, agent PRs (40 of 41 read)

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 1.5 (27.5% of CI) | 3.9 min; 7.6 min; 57 | 2 | 10.7 | 1.5 · 0 · 0 · 0.1 · 0.1 · 3.8 · 8 | 0.7 | 100% (29/29); 0 · 0 · 0 · 0 |
| obidex/harness-hands | 0 (43.6% of CI) | 0.2 min; 0.2 min; 13 | 2 | 2 | 0 · 0 · 0 · 0 · 0 · 0 · 1.6 | 0 | 100% (13/13); 0 · 0 · 0 · 0 |
| obidex/infra | 18.4 (25.7% of CI) | 37.2 min; 91.5 min; 49 | 2 | 7.1 | 18.4 · 0.8 · 0 · 3.3 · 7.9 · 41.2 · 24.9 | 14 | 87.5% (35/40); 1 · 4 · 0 · 0 |
| obidex/jahjah-internal | 35.8 (18.4% of CI) | 89.6 min; 708 min; 55 | 3 | 10 | 35.8 · 5.6 · 0 · 75.5 · 2.9 · 74.6 · 24.3 | 14.2 | 31.1% (41/132); 49 · 14 · 0 · 28 |
| obidex/jahjah-website | 34.5 (24.2% of CI) | 93.6 min; 493.2 min; 102 | 4 | 15.6 | 34.5 · 2.4 · 0 · 57.8 · 2 · 45.5 · 30.7 | 4.7 | 69% (80/116); 29 · 1 · 0 · 6 |
| obidex/roadmap | 0.1 (22.9% of CI) | 2.1 min; 5.5 min; 5 | 4 | 0.7 | 0.1 · 0 · 0 · 0 · 0 · 0.2 · 13.4 | 0 | 66.7% (2/3); 0 · 1 · 0 · 0 |

Last 7 days, from records kept since 2026-11-30T03:40:25Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

