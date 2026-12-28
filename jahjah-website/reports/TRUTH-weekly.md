# Website ground truth — weekly

<!-- index: weekly independent reading of the jahjah-website project — git, clean Linux build, compiled output, live site -->

> **World-readable file. Commit subjects appear here — website strategist: confirm this is
> acceptable or request hashes-only.**

**Generated (UTC):** 2026-12-28T05:30:07Z · by `jahjah-web-truth` on the VPS work engine · **overwritten weekly**

An outside reading of `obidex/jahjah-website`, taken without touching it. This job never
pushes to that repo, never edits its files, never touches Vercel or Sanity, and never applies
a fix. **Everything below is an observation; acting on any of it is a decision for the website
strategist and the owner.**

-----

## 1. Git

The commit this run built: a fresh clone of `origin/master`, made this run and deleted next run.

| | |
|---|---|
| Commit | `6a137cf` — feat(db): service desk notes, holder, visit date and outcome (W730) (#1947) |
| Committed | 2026-12-24T11:54:32+00:00 |
| Branch | `master` |

### Last 10 commits

| Hash | Subject |
|---|---|
| `6a137cf` | feat(db): service desk notes, holder, visit date and outcome (W730) (#1947) |
| `5231433` | ci(rehearsal): the v4 store gets its own leg; run.sh checks run once and first (W936) (#2237) |
| `5a8bdc5` | ci: let rehearsal alone take the owner's laptop runner (W922) (#2234) |
| `912fd78` | Batch: bundle 6, #1868 #2040 #2059 + cards #2215 #2210 (#2230) |
| `e4393fe` | feat(db): optional delivery pin on the order (W728) (#1940) |
| `0dcdf41` | Batch: bundle 5, 31 PRs + cards #1892 #2009 #2206 (#2209) |
| `fab7f7f` | chore(harness): update kit 0.101.0 to 0.105.0 (#2054) |
| `4f59771` | Bundle 4: Admin Mode Edit fix (#2190) + 17 reviewed branches + #1851 (#2196) |
| `909ea9d` | Batch: 20 green PRs + #2006 #2013 (#2186) |
| `5390ff8` | Bundle: 20 store improvements + #2063 #2134 #2175 (#2178) |

-----

## 2. Clean build on Linux

`npm ci && npm run build` in a **fresh clone** of `origin/master` at `6a137cf`, made this run and deleted next run.
The website is developed on Windows, so this is the check that a case-sensitive filesystem
still resolves every import.

| | |
|---|---|
| Result | **clean** |
| Exit code | 0 |
| Pages built | 56 |
| Duration | 22 s |
| `dist/` size | 28M |

Notable build output:

    05:30:56 [WARN] [vite] [plugin rolldown:vite-resolve] Module "node:crypto" has been externalized for browser compatibility, imported by "/var/lib/jahjah-web-truth/work/clone/src/lib/orders.ts". See ht
    05:31:02 [WARN] [vite] [plugin vite-plugin-sanity-studio-chunk-warning] Some chunks are larger than 500 kB after minification. Consider:

### The website's own check: `scripts/verify.sh`

Run on this build, as the build user, with the build's three read variables (node v22.24.0). Any FAIL
fails this job.

| | |
|---|---|
| Summary | 0 FAIL · 0 WARN · 55 pages |
| Duration | 393 s |

-----

## 3. Compiled output

Only what `scripts/verify.sh` (section 2) does not check. It checks JSON-LD on every detail page
and both home pages, `hreflang` and `og:image` on every content page, and the compiled RTL rules
(none scope-injected), so those are not repeated here.

Read from `dist/client/`, where this build put its pages (`verify.sh` reads the same place): **55 page(s)**
(the Studio excluded) and **20 stylesheet(s)**. Counted with `grep -o | wc -l`, never `grep -c`,
which counts matching lines in minified HTML.

### Images

| Check | Count |
|---|---|
| `<img>` tags | 44 |
| `loading="lazy"` | 20 |
| `srcset=` | 44 |

### Real photos vs placeholder

| Check | Count |
|---|---|
| built pages: Sanity CDN image refs | 228 |
| built pages: placeholder refs | 0 |

### RTL rules in `dist/client/_astro/*.css`

The minifier strips attribute-value quotes, so the compiled selector is `[dir=rtl]`, **not**
`[dir="rtl"]`. Both forms are counted: a check written with quotes finds zero and reads as a
clean bill of health.

| Stylesheet | `[dir=rtl]` (compiled form) | `[dir="rtl"]` (source form) |
|---|---|---|
| `AboutContent.JwBA_kIV.css` | 0 | 0 |
| `BasketV4.DCKSdI2F.css` | 0 | 0 |
| `CheckoutV4.DIQQIght.css` | 0 | 0 |
| `Layout.cZ-k7eab.css` | 4 | 0 |
| `OrdersList.Co9GBygm.css` | 0 | 0 |
| `PriceList.DSWgoeDg.css` | 0 | 0 |
| `ProductCard.CtQnQo_O.css` | 0 | 0 |
| `ProductsContent.SIhg3irK.css` | 0 | 0 |
| `QuoteContent.B1ShggMk.css` | 0 | 0 |
| `SearchContent.DGUY0yse.css` | 0 | 0 |
| `ServiceContent.B96tXi3b.css` | 0 | 0 |
| `StaffReadFailed.CuCGYgPO.css` | 0 | 0 |
| `V4Home.qRjlsu1P.css` | 2 | 0 |
| `_...all_.DnJnXoBy.css` | 0 | 0 |
| `account.C-EcNq0o.css` | 0 | 0 |
| `apply.DYzGh0Yy.css` | 0 | 0 |
| `bundle.Q2bTSVni.css` | 0 | 0 |
| `lib.CxSv6lwo.css` | 0 | 0 |
| `product-jsonld.CD5zwYxP.css` | 0 | 0 |
| `store4.CatJv4wH.css` | 0 | 0 |

RTL selectors in compiled order — at equal specificity, source order decides the cascade:

    Layout.cZ-k7eab.css: [dir=rtl] h1,[dir=rtl] h2,[dir=rtl] h3,[lang=ar] h1,[lang=ar] h2,[lang=ar] h3,[lang=ar] h4
    Layout.cZ-k7eab.css: [dir=rtl] .icon-flip-rtl
    V4Home.qRjlsu1P.css: [dir=rtl] .v4b-slide:before
    V4Home.qRjlsu1P.css: [dir=rtl] .v4b-seg.on i:after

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
| Live `/products`: Sanity CDN image refs | 20 |
| Live `/products`: placeholder refs | 0 |

**3 path(s) did not return the expected status.**

-----

Written by `jahjah-web-truth`. Kill switch: `touch /opt/jahjah/WEB_TRUTH_OFF`. What it does
and why is in `docs/runbooks/automations.md` in `obidex/jahjah-internal`.
