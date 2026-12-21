# Website ground truth — weekly

<!-- index: weekly independent reading of the jahjah-website project — git, clean Linux build, compiled output, live site -->

> **World-readable file. Commit subjects appear here — website strategist: confirm this is
> acceptable or request hashes-only.**

**Generated (UTC):** 2026-12-21T05:30:01Z · by `jahjah-web-truth` on the VPS work engine · **overwritten weekly**

An outside reading of `obidex/jahjah-website`, taken without touching it. This job never
pushes to that repo, never edits its files, never touches Vercel or Sanity, and never applies
a fix. **Everything below is an observation; acting on any of it is a decision for the website
strategist and the owner.**

-----

## 1. Git

The commit this run built: a fresh clone of `origin/master`, made this run and deleted next run.

| | |
|---|---|
| Commit | `0376482` — Batch: #1834 #1837 #1839 (#1840) |
| Committed | 2026-12-20T12:48:47+00:00 |
| Branch | `master` |

### Last 10 commits

| Hash | Subject |
|---|---|
| `0376482` | Batch: #1834 #1837 #1839 (#1840) |
| `8320901` | feat(harness): design picks reach the owner as tappable prototypes (W694) (#1831) |
| `11c0104` | Orders: driver one-tap link, bulk next step, order news in My account, fewer emails; wake on merge (W678, W679, W681, W691) (#1826) |
| `179ca27` | ci: keep v4 store screens only when the rehearsal fails (#1836) |
| `9a789b0` | chore(harness): update kit 0.97.0 to 0.101.0 (#1835) |
| `4ba5a42` | feat(orders): buyers read their orders in Syrian pounds only (W688) (#1822) |
| `4d08296` | feat(db): usd_syp_market setting row beside the shelf rate (W690) (#1824) |
| `48f9f36` | feat(admin): dollar price only for staff who may see it (W689) (#1825) |
| `c74e66c` | feat(money): customers see prices in Syrian pounds only (W687) (#1821) |
| `cd7eaf0` | feat(auth): per-network sign-in tries, 429 on rate limit, account mails budgeted per kind (W589) (#1820) |

-----

## 2. Clean build on Linux

`npm ci && npm run build` in a **fresh clone** of `origin/master` at `0376482`, made this run and deleted next run.
The website is developed on Windows, so this is the check that a case-sensitive filesystem
still resolves every import.

| | |
|---|---|
| Result | **clean** |
| Exit code | 0 |
| Pages built | 62 |
| Duration | 21 s |
| `dist/` size | 27M |

Notable build output:

    05:30:47 [WARN] [vite] [plugin rolldown:vite-resolve] Module "node:crypto" has been externalized for browser compatibility, imported by "/var/lib/jahjah-web-truth/work/clone/src/lib/orders.ts". See ht
    05:30:53 [WARN] [vite] [plugin vite-plugin-sanity-studio-chunk-warning] Some chunks are larger than 500 kB after minification. Consider:

### The website's own check: `scripts/verify.sh`

Run on this build, as the build user, with the build's three read variables (node v22.24.0). Any FAIL
fails this job.

| | |
|---|---|
| Summary | 0 FAIL · 0 WARN · 61 pages |
| Duration | 278 s |

-----

## 3. Compiled output

Only what `scripts/verify.sh` (section 2) does not check. It checks JSON-LD on every detail page
and both home pages, `hreflang` and `og:image` on every content page, and the compiled RTL rules
(none scope-injected), so those are not repeated here.

Read from `dist/client/`, where this build put its pages (`verify.sh` reads the same place): **61 page(s)**
(the Studio excluded) and **18 stylesheet(s)**. Counted with `grep -o | wc -l`, never `grep -c`,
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
| `account.CD8eVE8K.css` | 0 | 0 |
| `_...all_.CEe2UDKy.css` | 0 | 0 |
| `apply.CMdM25j_.css` | 0 | 0 |
| `BasketV4.DCKSdI2F.css` | 0 | 0 |
| `bundle.BRzFc1xP.css` | 0 | 0 |
| `CheckoutV4.DIQQIght.css` | 0 | 0 |
| `Layout.CiHexbOm.css` | 4 | 0 |
| `lib.Bm7kZS0N.css` | 0 | 0 |
| `LiveProduct.D8itAQJX.css` | 0 | 0 |
| `OrdersList.Eki63ph0.css` | 0 | 0 |
| `ProductCard.CtQnQo_O.css` | 0 | 0 |
| `product-jsonld.BoD-igHP.css` | 0 | 0 |
| `ProductsContent.SIhg3irK.css` | 0 | 0 |
| `SearchContent.DGUY0yse.css` | 0 | 0 |
| `ServiceContent.B96tXi3b.css` | 0 | 0 |
| `store4.7bjxQ6Sk.css` | 0 | 0 |
| `V4Home.BKBeMXax.css` | 2 | 0 |

RTL selectors in compiled order — at equal specificity, source order decides the cascade:

    Layout.CiHexbOm.css: [dir=rtl] h1,[dir=rtl] h2,[dir=rtl] h3,[lang=ar] h1,[lang=ar] h2,[lang=ar] h3,[lang=ar] h4
    Layout.CiHexbOm.css: [dir=rtl] .icon-flip-rtl
    V4Home.BKBeMXax.css: [dir=rtl] .v4b-slide:before
    V4Home.BKBeMXax.css: [dir=rtl] .v4b-seg.on i:after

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
