# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-06T05:20:03Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 42 | 18% (7/39) | 1 (2 in 2) | 2 | 68 | 23 |
| obidex/jahjah-website | 86 | 23% (9/39) | 1.3 (5 in 4) | 2 | 30 | 286 |
| obidex/control-center | 76 | 26% (10/38) | 1.2 (7 in 6) | 2 | 4 | 45 |
| obidex/harness-kit | 19 | 72% (13/18) | 0 (0 in 1) | 0 | 0 | 12 |
| obidex/harness-hands | 1 | 100% (1/1) | ? (0 in 0) | 0 | 0 | 3 |
| obidex/infra | 47 | 44% (17/39) | 1.8 (9 in 5) | 1 | 3 | 60 |
| obidex/roadmap | 7 | 57% (4/7) | ? (0 in 0) | 0 | 27 | 211 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 42 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-website: partial, agent PRs (40 of 86 read)
- obidex/jahjah-website: partial, issue events
- obidex/control-center: partial, agent PRs (40 of 76 read)
- obidex/infra: partial, agent PRs (40 of 47 read)

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 1.3 (26.7% of CI) | 4.5 min; 7.6 min; 61 | 2 | 11 | 1.3 · 0 · 0 · 0.1 · 0.1 · 3.5 · 7.8 | 0.7 | 93.8% (30/32); 0 · 0 · 0 · 2 |
| obidex/harness-hands | 0 (40.7% of CI) | 0.2 min; 0.2 min; 14 | 2 | 2 | 0 · 0 · 0 · 0 · 0 · 0 · 0.9 | 0 | 93.8% (15/16); 1 · 0 · 0 · 0 |
| obidex/infra | 14.6 (26.7% of CI) | 39.6 min; 93.7 min; 54 | 3 | 7.9 | 14.6 · 0.7 · 0 · 4.3 · 5.6 · 29.6 · 26.2 | 17.1 | 88.9% (40/45); 2 · 2 · 0 · 1 |
| obidex/jahjah-internal | 17.6 (13.8% of CI) | 133.9 min; 708 min; 29 | 3 | 5.4 | 17.6 · 4.3 · 0 · 42.2 · 1.1 · 62.3 · 17.3 | 12.6 | 56.3% (67/119); 19 · 7 · 0 · 26 |
| obidex/jahjah-website | 27.8 (24.3% of CI) | 103.3 min; 528.7 min; 86 | 4 | 12.7 | 27.8 · 2.4 · 0 · 42.6 · 1.1 · 40.6 · 29.8 | 3.4 | 76.5% (78/102); 21 · 1 · 0 · 2 |
| obidex/roadmap | 0.1 (25.4% of CI) | 1.5 min; 5.5 min; 9 | 4 | 1.3 | 0.1 · 0.1 · 0 · 0 · 0 · 0.3 · 10 | 0 | 71.4% (5/7); 0 · 2 · 0 · 0 |

Last 7 days, from records kept since 2026-11-27T08:25:02Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

