# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-08T05:20:05Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 65 | 13% (5/39) | 1 (2 in 2) | 1 | 135 | 20 |
| obidex/jahjah-website | 104 | 23% (9/40) | 0 (0 in 1) | 8 | 42 | 334 |
| obidex/control-center | 76 | 26% (10/38) | 1.2 (7 in 6) | 2 | 5 | 45 |
| obidex/harness-kit | 22 | 76% (16/21) | 0 (0 in 1) | 0 | 0 | 12 |
| obidex/harness-hands | 1 | 100% (1/1) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/infra | 47 | 44% (17/39) | 1.8 (9 in 5) | 1 | 5 | 62 |
| obidex/roadmap | 7 | 57% (4/7) | ? (0 in 0) | 0 | 35 | 224 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 65 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-internal: partial, comments
- obidex/jahjah-website: partial, agent PRs (40 of 104 read)
- obidex/jahjah-website: partial, issue events
- obidex/control-center: partial, agent PRs (40 of 76 read)
- obidex/infra: partial, agent PRs (40 of 47 read)

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 1.5 (27.1% of CI) | 4.3 min; 7.6 min; 62 | 2 | 11 | 1.5 · 0 · 0 · 0.1 · 0.1 · 3.8 · 8.6 | 0.7 | 96.9% (31/32); 0 · 0 · 0 · 1 |
| obidex/harness-hands | 0 (39.6% of CI) | 0.2 min; 0.2 min; 14 | 2 | 2 | 0 · 0 · 0 · 0 · 0 · 0 · 1.4 | 0.1 | 93.8% (15/16); 1 · 0 · 0 · 0 |
| obidex/infra | 18.7 (25.5% of CI) | 38.1 min; 93.7 min; 55 | 2.5 | 8 | 18.7 · 0.7 · 0 · 4.3 · 9.2 · 40.3 · 28.1 | 17.9 | 88.9% (40/45); 2 · 3 · 0 · 0 |
| obidex/jahjah-internal | 33.3 (16.6% of CI) | 89.4 min; 648.9 min; 52 | 3 | 8.7 | 33.3 · 5.6 · 0 · 67.6 · 2.6 · 91.4 · 23.8 | 15.1 | 48% (73/152); 41 · 10 · 0 · 28 |
| obidex/jahjah-website | 31.1 (24.5% of CI) | 84.7 min; 523.4 min; 94 | 4 | 14 | 31.1 · 2.4 · 0 · 47.1 · 1.8 · 44.5 · 31.7 | 3.6 | 71.7% (81/113); 25 · 1 · 0 · 6 |
| obidex/roadmap | 0.1 (25.4% of CI) | 1.5 min; 5.5 min; 9 | 4 | 1.3 | 0.1 · 0.1 · 0 · 0 · 0 · 0.3 · 12.4 | 0 | 71.4% (5/7); 0 · 2 · 0 · 0 |

Last 7 days, from records kept since 2026-11-28T05:15:25Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

