# Website ground truth — weekly

<!-- index: weekly independent reading of the jahjah-website project — git, clean Linux build, compiled output, live site -->

> **World-readable file. Commit subjects appear here — website strategist: confirm this is
> acceptable or request hashes-only.**

**Generated (UTC):** 2026-11-30T05:30:04Z · by `jahjah-web-truth` on the VPS work engine · **overwritten weekly**

An outside reading of `obidex/jahjah-website`, taken without touching it. This job never
pushes to that repo, never edits its files, never touches Vercel or Sanity, and never applies
a fix. **Everything below is an observation; acting on any of it is a decision for the website
strategist and the owner.**

-----

## 1. Git

The commit this run built: a fresh clone of `origin/master`, made this run and deleted next run.

| | |
|---|---|
| Commit | `236aa0f` — chore(harness): update kit 0.65.0 to 0.69.1 (#963) |
| Committed | 2026-11-28T00:55:47+00:00 |
| Branch | `master` |

### Last 10 commits

| Hash | Subject |
|---|---|
| `236aa0f` | chore(harness): update kit 0.65.0 to 0.69.1 (#963) |
| `25e8ad5` | test(checks): guards test what they claim (card #957, W402) (#969) |
| `cdba90d` | fix(admin): session and Admin Mode gaps from the permissions pass (#965) |
| `e39eedb` | fix(harness): allow list stops getting around its own denies (W399) (#966) |
| `e7d32f8` | ci: Tier-3 guard sees session pages, kit line scoped, wider owner-CLI scan (#960) |
| `f99b6c6` | fix(workflows): Sanity export on the db runner, no DB password on db push (#959) |
| `21adb65` | feat(harness): threads end at the merge or auto-merge; merge-keeper (#952) |
| `2dd0290` | test(ci): load-proof timing checks, one ::error line per failed check (#948) |
| `ef7ef78` | chore(harness): update kit 0.62.1 to 0.65.0 (#942) |
| `fa3bdde` | test(db): W393 probes check one rule; its policies and functions have mutations (#947) |

-----

## 2. Clean build on Linux

`npm ci && npm run build` in a **fresh clone** of `origin/master` at `236aa0f`, made this run and deleted next run.
The website is developed on Windows, so this is the check that a case-sensitive filesystem
still resolves every import.

| | |
|---|---|
| Result | **clean** |
| Exit code | 0 |
| Pages built | 56 |
| Duration | 20 s |
| `dist/` size | 25M |

Notable build output:

    05:30:46 [WARN] [vite] [plugin vite-plugin-sanity-studio-chunk-warning] Some chunks are larger than 500 kB after minification. Consider:

### The website's own check: `scripts/verify.sh`

Run on this build, as the build user, with the build's three read variables (node v22.23.5). Any FAIL
fails this job.

| | |
|---|---|
| Summary | 0 FAIL · 0 WARN · 55 pages |
| Duration | 344 s |

-----

## 3. Compiled output

Only what `scripts/verify.sh` (section 2) does not check. It checks JSON-LD on every detail page
and both home pages, `hreflang` and `og:image` on every content page, and the compiled RTL rules
(none scope-injected), so those are not repeated here.

Read from `dist/client/`, where this build put its pages (`verify.sh` reads the same place): **55 page(s)**
(the Studio excluded) and **13 stylesheet(s)**. Counted with `grep -o | wc -l`, never `grep -c`,
which counts matching lines in minified HTML.

### Images

| Check | Count |
|---|---|
| `<img>` tags | 0 |
| `loading="lazy"` | 0 |
| `srcset=` | 0 |

### Real photos vs placeholder

| Check | Count |
|---|---|
| built pages: Sanity CDN image refs | 0 |
| built pages: placeholder refs | 0 |

### RTL rules in `dist/client/_astro/*.css`

The minifier strips attribute-value quotes, so the compiled selector is `[dir=rtl]`, **not**
`[dir="rtl"]`. Both forms are counted: a check written with quotes finds zero and reads as a
clean bill of health.

| Stylesheet | `[dir=rtl]` (compiled form) | `[dir="rtl"]` (source form) |
|---|---|---|
| `AboutContent.Cnt_Z2kR.css` | 0 | 0 |
| `account.BAbMQ0ff.css` | 0 | 0 |
| `_...all_.uqonFUI1.css` | 0 | 0 |
| `apply.CMdM25j_.css` | 0 | 0 |
| `CartContent.DCKSdI2F.css` | 0 | 0 |
| `CheckoutContent.Bksu_FmT.css` | 0 | 0 |
| `HomeContent.CrvG-vZZ.css` | 0 | 0 |
| `Layout.BdEvPqoF.css` | 4 | 0 |
| `lib.yfDSQ6GH.css` | 0 | 0 |
| `LiveProduct.DeaDdhNn.css` | 1 | 0 |
| `product-jsonld.B4JqW9l4.css` | 1 | 0 |
| `SearchContent.Lp-Bfye0.css` | 0 | 0 |
| `ServiceContent.DEh6gheP.css` | 0 | 0 |

RTL selectors in compiled order — at equal specificity, source order decides the cascade:

    Layout.BdEvPqoF.css: [dir=rtl] h1,[dir=rtl] h2,[dir=rtl] h3,[lang=ar] h1,[lang=ar] h2,[lang=ar] h3,[lang=ar] h4
    Layout.BdEvPqoF.css: [dir=rtl] .icon-flip-rtl
    LiveProduct.DeaDdhNn.css: html[dir=rtl] .breadcrumb[data-astro-cid-fnhlfdoa] li[data-astro-cid-fnhlfdoa]+li[data-astro-cid-fnhlfdoa]:before
    product-jsonld.B4JqW9l4.css: html[dir=rtl] .breadcrumb[data-astro-cid-fnhlfdoa] li[data-astro-cid-fnhlfdoa]+li[data-astro-cid-fnhlfdoa]:before

-----

## 4. Live site — https://jahjah-website.vercel.app

| Path | Status | |
|---|---|---|
| `/` | 302 | **expected 200** |
| `/about` | 200 | ok |
| `/brands` | 200 | ok |
| `/products` | 200 | ok |
| `/contact` | 200 | ok |
| `/how-to-buy` | 200 | ok |
| `/ar/` | 200 | ok |
| `/ar/about` | 200 | ok |
| `/ar/brands` | 200 | ok |
| `/ar/products` | 200 | ok |
| `/ar/contact` | 200 | ok |
| `/brands/dcel` | 200 | ok |
| `/products/dcel-fridge-200` | 404 | **expected 200** |
| `/admin` | 200 | ok |
| `/og-default.jpg` | 200 | ok |
| `/robots.txt` | 200 | ok |
| `/sitemap-index.xml` | 200 | ok |
| `/images/placeholder.jpg` | 404 | **expected 200** |

| | |
|---|---|
| Homepage HTML size | 15 bytes |
| Live `/products`: Sanity CDN image refs | 0 |
| Live `/products`: placeholder refs | 0 |

**3 path(s) did not return the expected status.**

-----

Written by `jahjah-web-truth`. Kill switch: `touch /opt/jahjah/WEB_TRUTH_OFF`. What it does
and why is in `docs/runbooks/automations.md` in `obidex/jahjah-internal`.
