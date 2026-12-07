# Website ground truth — weekly

<!-- index: weekly independent reading of the jahjah-website project — git, clean Linux build, compiled output, live site -->

> **World-readable file. Commit subjects appear here — website strategist: confirm this is
> acceptable or request hashes-only.**

**Generated (UTC):** 2026-12-07T05:30:07Z · by `jahjah-web-truth` on the VPS work engine · **overwritten weekly**

An outside reading of `obidex/jahjah-website`, taken without touching it. This job never
pushes to that repo, never edits its files, never touches Vercel or Sanity, and never applies
a fix. **Everything below is an observation; acting on any of it is a decision for the website
strategist and the owner.**

-----

## 1. Git

The commit this run built: a fresh clone of `origin/master`, made this run and deleted next run.

| | |
|---|---|
| Commit | `20d56a6` — harness: coordinator status answer reads the live queue first (card #1228, W519) (#1265) |
| Committed | 2026-12-06T15:02:41-08:00 |
| Branch | `master` |

### Last 10 commits

| Hash | Subject |
|---|---|
| `20d56a6` | harness: coordinator status answer reads the live queue first (card #1228, W519) (#1265) |
| `e20a0cb` | feat(account): sign-up says making an account accepts the privacy policy (#1266) |
| `2711c62` | chore(harness): update kit 0.86.0 to 0.88.0 (#1247) |
| `4125b48` | feat(account): new حسابي profile on for every customer; no visible usage-measurement choice (#1223 E, W511) (#1263) |
| `cb3b2fe` | feat(store): compare two or three appliances (card #1251) (#1264) |
| `b9ff6bd` | docs: W516, the signed-in home sections (card #1250) (#1262) |
| `d5be7fd` | feat(store): signed-in home sections from a caller-only GET (card #1250) (#1256) |
| `b5cea04` | feat(service): service requests from an owned appliance, with proof (#1223 C, 2 of 2, W510) (#1252) |
| `efad245` | fix(import): a second import adds its new photos to the existing product (#1248, W512) (#1254) |
| `dcd4e0a` | feat(store): signed-in store switch, Home first in the menu (card #1249) (#1253) |

-----

## 2. Clean build on Linux

`npm ci && npm run build` in a **fresh clone** of `origin/master` at `20d56a6`, made this run and deleted next run.
The website is developed on Windows, so this is the check that a case-sensitive filesystem
still resolves every import.

| | |
|---|---|
| Result | **clean** |
| Exit code | 0 |
| Pages built | 56 |
| Duration | 22 s |
| `dist/` size | 26M |

Notable build output:

    05:30:58 [WARN] [vite] [plugin vite-plugin-sanity-studio-chunk-warning] Some chunks are larger than 500 kB after minification. Consider:

### The website's own check: `scripts/verify.sh`

Run on this build, as the build user, with the build's three read variables (node v22.23.5). Any FAIL
fails this job.

| | |
|---|---|
| Summary | 0 FAIL · 0 WARN · 55 pages |
| Duration | 239 s |

-----

## 3. Compiled output

Only what `scripts/verify.sh` (section 2) does not check. It checks JSON-LD on every detail page
and both home pages, `hreflang` and `og:image` on every content page, and the compiled RTL rules
(none scope-injected), so those are not repeated here.

Read from `dist/client/`, where this build put its pages (`verify.sh` reads the same place): **55 page(s)**
(the Studio excluded) and **16 stylesheet(s)**. Counted with `grep -o | wc -l`, never `grep -c`,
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
| `AboutContent.Cnt_Z2kR.css` | 0 | 0 |
| `account.DSVOWheD.css` | 3 | 0 |
| `_...all_.uqonFUI1.css` | 0 | 0 |
| `apply.CMdM25j_.css` | 0 | 0 |
| `BasketV4.DCKSdI2F.css` | 0 | 0 |
| `CheckoutV4.DIQQIght.css` | 0 | 0 |
| `Layout.BlAA9Mt5.css` | 4 | 0 |
| `lib.5LKaZdyw.css` | 0 | 0 |
| `LiveProduct.Bw2nL980.css` | 1 | 0 |
| `OrdersList.B-IpwO_f.css` | 0 | 0 |
| `ProductCard.DGSoyqbn.css` | 0 | 0 |
| `product-jsonld.B4JqW9l4.css` | 1 | 0 |
| `ProductsContent.xDrTWox0.css` | 0 | 0 |
| `SearchContent.NUH9Fvi0.css` | 0 | 0 |
| `store4.CL2tfakR.css` | 0 | 0 |
| `V4Home.DvXRfVfz.css` | 2 | 0 |

RTL selectors in compiled order — at equal specificity, source order decides the cascade:

    account.DSVOWheD.css: [dir=rtl] .ap-chev[data-astro-cid-ogjpw5ih]
    account.DSVOWheD.css: [dir=rtl] .mj-back[data-astro-cid-3g64g4ts]:before
    account.DSVOWheD.css: [dir=rtl] .mj-chev[data-astro-cid-3g64g4ts]
    Layout.BlAA9Mt5.css: [dir=rtl] h1,[dir=rtl] h2,[dir=rtl] h3,[lang=ar] h1,[lang=ar] h2,[lang=ar] h3,[lang=ar] h4
    Layout.BlAA9Mt5.css: [dir=rtl] .icon-flip-rtl
    LiveProduct.Bw2nL980.css: html[dir=rtl] .breadcrumb[data-astro-cid-fnhlfdoa] li[data-astro-cid-fnhlfdoa]+li[data-astro-cid-fnhlfdoa]:before
    product-jsonld.B4JqW9l4.css: html[dir=rtl] .breadcrumb[data-astro-cid-fnhlfdoa] li[data-astro-cid-fnhlfdoa]+li[data-astro-cid-fnhlfdoa]:before
    V4Home.DvXRfVfz.css: [dir=rtl] .v4b-pic:after
    V4Home.DvXRfVfz.css: [dir=rtl] .v4b-seg.on i:after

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
