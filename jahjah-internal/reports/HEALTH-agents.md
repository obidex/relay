# The agents — last 7 days

<!-- index: agents health — 6 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-11-29T05:20:14Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 83 | 57% (21/37) | 1 (2 in 2) | 1 | 208 | 11 |
| obidex/jahjah-website | 36 | 21% (7/34) | 0.8 (5 in 6) | 0 | 20 | 5 |
| obidex/harness-kit | 24 | 95% (21/22) | 2.2 (11 in 5) | 0 | 0 | 28 |
| obidex/harness-hands | 2 | 100% (2/2) | ? (0 in 0) | 0 | 0 | 1 |
| obidex/infra | 35 | 29% (10/35) | 1.4 (10 in 7) | 2 | 3 | 71 |
| obidex/roadmap | 12 | 92% (11/12) | 2.5 (5 in 2) | 0 | 24 | 268 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 83 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-internal: partial, comments

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/harness-hands | 0 (58.8% of CI) | 0.2 min; 0.2 min; 1 | 2 | 0.1 | 0 · 0 · 0 · 0 · 0 · 0 · 0.2 | 0 | 100% (1/1); 0 · 0 · 0 · 0 |
| obidex/infra | 1.9 (34.8% of CI) | 30.8 min; 35 min; 4 | 2.5 | 0.6 | 1.9 · 0 · 0 · 0 · 0 · 3.6 · 1 | 0.4 | 80% (4/5); 0 · 0 · 0 · 1 |
| obidex/jahjah-internal | 3.9 (19.5% of CI) | 22.9 min; 49 min; 27 | 2 | 4.4 | 3.9 · 0 · 0 · 5.5 · 0.5 · 10.1 · 5.6 | 0.4 | 100% (28/28); 0 · 0 · 0 · 0 |
| obidex/jahjah-website | 1.2 (23.9% of CI) | 89.1 min; 447.5 min; 6 | 3.5 | 1.1 | 1.2 · 0 · 0 · 1.6 · 0.2 · 2.2 · 2.5 | 0.1 | 100% (9/9); 0 · 0 · 0 · 0 |
| obidex/roadmap | 0 (25.9% of CI) | 2.8 min; 5.1 min; 2 | 4 | 0.3 | 0 · 0 · 0 · 0 · 0 · 0.1 · 1.8 | 0 | 50% (1/2); 0 · 1 · 0 · 0 |

Last 7 days, from records kept since 2026-11-27T08:25:02Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

