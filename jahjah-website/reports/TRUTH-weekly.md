# Website ground truth — weekly

<!-- index: weekly independent reading of the jahjah-website project — git, clean Linux build, compiled output, live site -->

> **World-readable file. Commit subjects appear here — website strategist: confirm this is
> acceptable or request hashes-only.**

**Generated (UTC):** 2026-12-31T10:34:05Z · by `jahjah-web-truth` on the VPS work engine · **overwritten weekly**

An outside reading of `obidex/jahjah-website`, taken without touching it. This job never
pushes to that repo, never edits its files, never touches Vercel or Sanity, and never applies
a fix. **Everything below is an observation; acting on any of it is a decision for the website
strategist and the owner.**

-----

## 1. Git

The commit this run built: a fresh clone of `origin/master`, made this run and deleted next run.

| | |
|---|---|
| Commit | `70e77de` — Batch: #2349 #2353 #2355 (#2357) |
| Committed | 2026-12-31T10:08:47+00:00 |
| Branch | `master` |

### Last 10 commits

| Hash | Subject |
|---|---|
| `70e77de` | Batch: #2349 #2353 #2355 (#2357) |
| `f2914ca` | A sign-in service outage shows "try again" instead of the sign-in door (#1993, item 5) (#2350) |
| `8aa7e83` | ci: turn the up-to-date rule off (W961 step B) (#2345) |
| `aba92b6` | The staff edit bar survives a sign-in service outage (#1993, item 1) (#2344) |
| `1c29639` | ci: the sale rehearsal runs beside the checks, not after them (W953) (#2341) |
| `63372dc` | Batch: bundle 17, delivery run sheet and safer Try again (#2342) |
| `bf88736` | Category pages stay inside their size limit once goods are on sale (#2332) (#2338) |
| `e517160` | Staff can enter their one-time setup code on the account page (#2331) (#2337) |
| `0e9262e` | Batch: bundle 16, failed dealer-price reads, home page weight, authenticator reset (#2336) |
| `568642f` | Arabic error page, and no sideways scroll on a 320px phone (#2314) (#2335) |

-----

## 2. Clean build on Linux

`npm ci && npm run build` in a **fresh clone** of `origin/master` at `70e77de`, made this run and deleted next run.
The website is developed on Windows, so this is the check that a case-sensitive filesystem
still resolves every import.

| | |
|---|---|
| Result | **clean** |
| Exit code | 0 |
| Pages built | 58 |
| Duration | 24 s |
| `dist/` size | 30M |

Notable build output:

    10:34:59 [WARN] [vite] [plugin rolldown:vite-resolve] Module "node:crypto" has been externalized for browser compatibility, imported by "/var/lib/jahjah-web-truth/work/clone/src/lib/orders.ts". See ht
    10:35:06 [WARN] [vite] [plugin vite-plugin-sanity-studio-chunk-warning] Some chunks are larger than 500 kB after minification. Consider:

### The website's own check: `scripts/verify.sh`

Run on this build, as the build user, with the build's three read variables (node v22.24.0). Any FAIL
fails this job.

| | |
|---|---|
| Summary | **1 FAIL · 0 WARN · 57 pages** (exit 1) |
| Duration | 836 s |

FAIL lines (at most 20):

    FAIL  public price in the product drawer regression — run: node --experimental-strip-types --test scripts/retail-drawer.test.mjs

-----

## 3. Compiled output

Only what `scripts/verify.sh` (section 2) does not check. It checks JSON-LD on every detail page
and both home pages, `hreflang` and `og:image` on every content page, and the compiled RTL rules
(none scope-injected), so those are not repeated here.

Read from `dist/client/`, where this build put its pages (`verify.sh` reads the same place): **57 page(s)**
(the Studio excluded) and **17 stylesheet(s)**. Counted with `grep -o | wc -l`, never `grep -c`,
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
| `AboutContent.lkId-fJS.css` | 0 | 0 |
| `BasketV4.DCKSdI2F.css` | 0 | 0 |
| `CheckoutV4.CWV3q0IV.css` | 0 | 0 |
| `Layout.LootRHeb.css` | 4 | 0 |
| `OrdersList.D6lamqOM.css` | 0 | 0 |
| `PriceList.BTqQsx7s.css` | 0 | 0 |
| `ProductsContent.Ba5zUFjb.css` | 0 | 0 |
| `QuoteContent.CqkT8wn5.css` | 0 | 0 |
| `SearchContent.DB77cmNT.css` | 0 | 0 |
| `ServiceContent.B96tXi3b.css` | 0 | 0 |
| `StaffReadFailed.MGAFI5X3.css` | 0 | 0 |
| `V4Home.COUiFhBo.css` | 2 | 0 |
| `account.uyXx7HbT.css` | 0 | 0 |
| `apply.BMkpFjwq.css` | 0 | 0 |
| `product-jsonld.CD5zwYxP.css` | 0 | 0 |
| `store4.BDsOGmnw.css` | 0 | 0 |
| `styles-72626c77.DhD5dJSJ.css` | 0 | 0 |

RTL selectors in compiled order — at equal specificity, source order decides the cascade:

    Layout.LootRHeb.css: [dir=rtl] h1,[dir=rtl] h2,[dir=rtl] h3,[lang=ar] h1,[lang=ar] h2,[lang=ar] h3,[lang=ar] h4
    Layout.LootRHeb.css: [dir=rtl] .icon-flip-rtl
    V4Home.COUiFhBo.css: [dir=rtl] .v4b-slide:before
    V4Home.COUiFhBo.css: [dir=rtl] .v4b-seg.on i:after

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
