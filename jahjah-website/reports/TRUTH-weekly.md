# Website ground truth — weekly

<!-- index: weekly independent reading of the jahjah-website project — git, clean Linux build, compiled output, live site -->

> **World-readable file. Commit subjects appear here — website strategist: confirm this is
> acceptable or request hashes-only.**

**Generated (UTC):** 2026-12-14T05:30:00Z · by `jahjah-web-truth` on the VPS work engine · **overwritten weekly**

An outside reading of `obidex/jahjah-website`, taken without touching it. This job never
pushes to that repo, never edits its files, never touches Vercel or Sanity, and never applies
a fix. **Everything below is an observation; acting on any of it is a decision for the website
strategist and the owner.**

-----

## 1. Git

The commit this run built: a fresh clone of `origin/master`, made this run and deleted next run.

| | |
|---|---|
| Commit | `3ff8037` — fix(admin): Add product sheet is a modal dialog that keeps focus (W611) (#1600) |
| Committed | 2026-12-13T20:24:38+00:00 |
| Branch | `master` |

### Last 10 commits

| Hash | Subject |
|---|---|
| `3ff8037` | fix(admin): Add product sheet is a modal dialog that keeps focus (W611) (#1600) |
| `cedd682` | fix(i18n): keep the language switch on the page; Arabic SEO first (W605) (#1598) |
| `25bbf8a` | ci: run the listing-offer, robot-check, search and browser tests (W613) (#1597) |
| `26b14e8` | fix(headers): cache /fonts for a year, immutable (W604) (#1596) |
| `4aa8ded` | fix: report failed reads and writes instead of empty or done (W595) (#1594) |
| `28bb29d` | fix(measure): drop the account-row switch no row can carry (W626) (#1589) |
| `81985a5` | fix(admin): hold promotions under retail on every write; full restriction days; real dates (W625) (#1565) |
| `711aa43` | fix(import): keep a picked brand folder; match photo words whole (W619) (#1563) |
| `c707607` | fix(layout): serve self-hosted Cairo instead of Google Fonts (W593) (#1561) |
| `c3bb673` | fix(admin): hold retail price saves and ask one rebuild per run (W600) (#1551) |

-----

## 2. Clean build on Linux

`npm ci && npm run build` in a **fresh clone** of `origin/master` at `3ff8037`, made this run and deleted next run.
The website is developed on Windows, so this is the check that a case-sensitive filesystem
still resolves every import.

| | |
|---|---|
| Result | **clean** |
| Exit code | 0 |
| Pages built | 62 |
| Duration | 22 s |
| `dist/` size | 13M |

Notable build output:

    05:30:52 [WARN] [vite] [plugin vite-plugin-sanity-studio-chunk-warning] Some chunks are larger than 500 kB after minification. Consider:

### The website's own check: `scripts/verify.sh`

Run on this build, as the build user, with the build's three read variables (node v22.23.5). Any FAIL
fails this job.

| | |
|---|---|
| Summary | 0 FAIL · 0 WARN · 61 pages |
| Duration | 259 s |

-----

## 3. Compiled output

Only what `scripts/verify.sh` (section 2) does not check. It checks JSON-LD on every detail page
and both home pages, `hreflang` and `og:image` on every content page, and the compiled RTL rules
(none scope-injected), so those are not repeated here.

Read from `dist/client/`, where this build put its pages (`verify.sh` reads the same place): **61 page(s)**
(the Studio excluded) and **15 stylesheet(s)**. Counted with `grep -o | wc -l`, never `grep -c`,
which counts matching lines in minified HTML.

### Images

| Check | Count |
|---|---|
| `<img>` tags | 68 |
| `loading="lazy"` | 32 |
| `srcset=` | 68 |

### Real photos vs placeholder

| Check | Count |
|---|---|
| built pages: Sanity CDN image refs | 352 |
| built pages: placeholder refs | 0 |

### RTL rules in `dist/client/_astro/*.css`

The minifier strips attribute-value quotes, so the compiled selector is `[dir=rtl]`, **not**
`[dir="rtl"]`. Both forms are counted: a check written with quotes finds zero and reads as a
clean bill of health.

| Stylesheet | `[dir=rtl]` (compiled form) | `[dir="rtl"]` (source form) |
|---|---|---|
| `AboutContent.Cnt_Z2kR.css` | 0 | 0 |
| `account.DSVOWheD.css` | 3 | 0 |
| `_...all_.Bs48BDtQ.css` | 0 | 0 |
| `apply.CMdM25j_.css` | 0 | 0 |
| `BasketV4.DCKSdI2F.css` | 0 | 0 |
| `CheckoutV4.DIQQIght.css` | 0 | 0 |
| `Layout.DFQe4Xpc.css` | 4 | 0 |
| `LiveProduct.Bw2nL980.css` | 1 | 0 |
| `OrdersList.Eki63ph0.css` | 0 | 0 |
| `ProductCard.DGSoyqbn.css` | 0 | 0 |
| `product-jsonld.B4JqW9l4.css` | 1 | 0 |
| `ProductsContent.xDrTWox0.css` | 0 | 0 |
| `SearchContent.NUH9Fvi0.css` | 0 | 0 |
| `store4.CL2tfakR.css` | 0 | 0 |
| `V4Home.PUhCPGEk.css` | 2 | 0 |

RTL selectors in compiled order — at equal specificity, source order decides the cascade:

    account.DSVOWheD.css: [dir=rtl] .ap-chev[data-astro-cid-ogjpw5ih]
    account.DSVOWheD.css: [dir=rtl] .mj-back[data-astro-cid-3g64g4ts]:before
    account.DSVOWheD.css: [dir=rtl] .mj-chev[data-astro-cid-3g64g4ts]
    Layout.DFQe4Xpc.css: [dir=rtl] h1,[dir=rtl] h2,[dir=rtl] h3,[lang=ar] h1,[lang=ar] h2,[lang=ar] h3,[lang=ar] h4
    Layout.DFQe4Xpc.css: [dir=rtl] .icon-flip-rtl
    LiveProduct.Bw2nL980.css: html[dir=rtl] .breadcrumb[data-astro-cid-fnhlfdoa] li[data-astro-cid-fnhlfdoa]+li[data-astro-cid-fnhlfdoa]:before
    product-jsonld.B4JqW9l4.css: html[dir=rtl] .breadcrumb[data-astro-cid-fnhlfdoa] li[data-astro-cid-fnhlfdoa]+li[data-astro-cid-fnhlfdoa]:before
    V4Home.PUhCPGEk.css: [dir=rtl] .v4b-slide:before
    V4Home.PUhCPGEk.css: [dir=rtl] .v4b-seg.on i:after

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
| Live `/products`: Sanity CDN image refs | 30 |
| Live `/products`: placeholder refs | 0 |

**3 path(s) did not return the expected status.**

-----

Written by `jahjah-web-truth`. Kill switch: `touch /opt/jahjah/WEB_TRUTH_OFF`. What it does
and why is in `docs/runbooks/automations.md` in `obidex/jahjah-internal`.
