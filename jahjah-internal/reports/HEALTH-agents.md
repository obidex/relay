# The agents — last 7 days

<!-- index: agents health — 7 repositories, 0 with a number GitHub would not give -->

**Generated (UTC):** 2026-12-12T05:20:03Z · kit metrics.mjs at `ac3eaf4f2eae`

Overwritten in place once a day, after `HEALTH-daily.md`. **If the time above is more than ~26 hours
old, this job has stopped and nothing here is current.** Counts only: no titles, names or numbers
of issues. How each is counted: the kit's `.harness/metrics.md`.

| Repository | Agent PRs merged | First-pass CI green | Review BLOCKs per reviewed PR | False DONEs | Stalls now (idle > 24 h) | Owner touches a week (at most) |
|---|---|---|---|---|---|---|
| obidex/jahjah-internal | 100 | 19% (7/37) | ? (0 in 0) | 1 | 100 | 5 |
| obidex/jahjah-website | 85 | 21% (8/39) | ? (0 in 0) | 1 | 6 | 291 |
| obidex/control-center | 24 | 17% (4/24) | ? (0 in 0) | 0 | 1 | 38 |
| obidex/harness-kit | 21 | 70% (14/20) | ? (0 in 0) | 0 | 0 | 9 |
| obidex/harness-hands | 3 | 100% (3/3) | ? (0 in 0) | 0 | 0 | 0 |
| obidex/infra | 33 | 36% (12/33) | 2 (2 in 1) | 2 | 1 | 45 |
| obidex/roadmap | 3 | 67% (2/3) | ? (0 in 0) | 0 | 6 | 65 |

Last 7 days. Definitions: the kit's `.harness/metrics.md`. "?" means GitHub could not be read for it, never zero.

- obidex/jahjah-internal: partial, agent PRs (40 of 100 read)
- obidex/jahjah-internal: partial, issue events
- obidex/jahjah-website: partial, agent PRs (40 of 85 read)
- obidex/jahjah-website: partial, issue events
- obidex/jahjah-website: partial, comments

## Repeated CI runs (kit ci-repeats.mjs at `1b332805d5dc`)

From the job records the VPS's minutes count keeps (the private ones among the repositories above, every
job attempt once, on any runner). Numbers only. How each is counted: the kit's `.harness/metrics.md` §4.

| Repository | Avoidable runner-hours a week | Ready to green (median; p90; changes) | Check runs per merged change | Merged a day | Runner-hours: same · retry · bot · base · main · change · other | Cancelled hours (flag) | First pass (green of ready; failures by cause: product · unreliable test · infrastructure · old finding) |
|---|---|---|---|---|---|---|---|
| obidex/control-center | 0.7 (29.3% of CI) | 3.5 min; 9.7 min; 26 | 2 | 4.7 | 0.7 · 0 · 0 · 0.2 · 0.1 · 1.5 · 4.3 | 0.2 | 100% (17/17); 0 · 0 · 0 · 0 |
| obidex/harness-hands | 0 (33.2% of CI) | 0.2 min; 0.4 min; 15 | 2 | 2.1 | 0 · 0 · 0 · 0 · 0 · 0.1 · 1.5 | 0 | 100% (15/15); 0 · 0 · 0 · 0 |
| obidex/infra | 16.7 (24.6% of CI) | 38.4 min; 74.5 min; 39 | 2 | 5.6 | 16.7 · 1.6 · 0 · 0 · 8.5 · 41.2 · 6.3 | 2.7 | 78.8% (26/33); 2 · 5 · 0 · 0 |
| obidex/jahjah-internal | 35.3 (18.7% of CI) | 89.4 min; 648.9 min; 72 | 3 | 12.7 | 35.3 · 2.2 · 0 · 76.6 · 4.4 · 70.7 · 25 | 6.5 | 29.3% (43/147); 65 · 12 · 0 · 27 |
| obidex/jahjah-website | 38.9 (25.1% of CI) | 141.8 min; 556.7 min; 97 | 5 | 14.3 | 38.9 · 2.9 · 0 · 74.6 · 3.6 · 35.1 · 24.8 | 7.2 | 56.8% (63/111); 35 · 1 · 0 · 12 |
| obidex/roadmap | 0 (14.9% of CI) | 0.9 min; 5.5 min; 3 | 5 | 0.4 | 0 · 0 · 0 · 0 · 0 · 0.1 · 9.4 | 0 | 50% (1/2); 0 · 1 · 0 · 0 |

Last 7 days, from records kept since 2026-12-02T05:06:24Z. Avoidable = same + bot. First pass: ready changes green the first time; how each cause is told: the kit's metrics.md §5. "?" means not measured, never zero.

