# CDN and cache for EU and both Americas

**Ticket:** [theCurrentz/wowtome#9](https://github.com/theCurrentz/wowtome/issues/9)

**Question:** Which cheap CDN and cache design serves pre-rendered HTML, the search index, static assets, and `catalog.sqlite` with low TTFB in Europe, North America, and South America?

**Locked context (do not reopen):** static HTML now; D1 later for Observed counters only; three Query doors share one Snapshot (GitHub sqlite + CDN site + read-only SQL MCP); no ads; global speed is a top goal.

**Date:** 2026-08-14

## Recommendation (one default stack)

Use **Cloudflare Pages** for HTML, hashed static assets, and the search index (if each file is at most 25 MiB). Use **Cloudflare R2** on a custom domain for `catalog.sqlite` and any file larger than 25 MiB. Put **Cache-Control** on every object. Purge by URL when a new Snapshot ships. Keep GitHub as the Snapshot origin of record. Do not put GitHub in the hot path. Do not run a Worker on HTML or asset requests. Do not put D1 on this path.

This stack is cheap because static-asset requests and R2 egress have no bandwidth fee. It is fast in the three target regions because Cloudflare runs the same stack in data centers in Europe, North America, and Latin America.

## What the CDN must serve

| Object | Typical shape | Constraint |
| --- | --- | --- |
| Pre-rendered HTML | Many small files, `/{version}/{type}/{id}` | Must cache HTML at the edge. Cloudflare does not cache HTML by default on a proxied origin. Pages static assets do cache. |
| Search index | One or few JSON/binary files | Same as assets if ≤ 25 MiB. Else R2. |
| CSS, JS, icons | Content-hashed filenames | Long TTL, `immutable`. |
| `catalog.sqlite` | One large Snapshot file | GitHub Query door stays. CDN Query door must still serve the same bytes. Pages/Workers file cap is 25 MiB. Use R2. |

## Why Cloudflare is the default (not Bunny, not Fastly)

### Cost

Cloudflare Workers/Pages: **requests to static assets are free and unlimited**. There is **no charge for data transfer (egress)**. Free plan: 100,000 Worker requests per day; static assets do not consume that quota when they are served as assets. Paid plan starts at **$5/month** if you later add Functions. Source: [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/).

R2: **no egress fee**. Free tier: 10 GB-month storage, 1 million Class A operations, 10 million Class B operations per month. Paid Standard storage: **$0.015 / GB-month**. Class B (reads): **$0.36 / million**. Source: [R2 pricing](https://developers.cloudflare.com/r2/pricing/).

Bunny CDN Standard: **$0.01/GB** Europe and North America, **$0.045/GB** South America, **$1 monthly minimum**, no request fees. Source: [Bunny pricing](https://bunny.net/pricing/). Cheap per GB, but you pay for every byte. Cloudflare does not.

Fastly Full Site Delivery after the free 100 GB: **$0.12/GB** Europe and North America, **$0.19/GB** South America, plus **$0.01 per 10,000 requests** after 1 million. Source: [Fastly pricing](https://www.fastly.com/pricing). Not cheap at catalog download volume.

### PoP coverage (EU, North America, South America)

Cloudflare lists many Latin America and Caribbean cities, including São Paulo, Rio de Janeiro, Buenos Aires, Santiago, Lima, Bogotá, Mexico City, and many Brazil cities. Cloudflare states that the global network runs every service in every data center (no backhaul of the product stack). Source: [Cloudflare Global Network](https://www.cloudflare.com/network/).

Bunny lists **36 Europe**, **22 North America**, **18 LATAM** PoPs (119 global). LATAM includes São Paulo, Buenos Aires, Lima, Bogotá, Santiago, Mexico City. Claimed regional latency: Europe 19 ms, North America 27 ms, Latin America 23 ms. Source: [Bunny network](https://bunny.net/network/). Strong LATAM density. Use Bunny only as a fallback if Cloudflare cache size or cost later fails.

Fastly documents a Sao Paulo POP (`GRU`) plus many US and EU POPs (Ashburn, Chicago, Dallas, London, Frankfurt, Paris, Miami). Source: [Fastly POP list](https://www.fastly.com/documentation/guides/getting-started/concepts/using-fastlys-global-pop-network). Fewer listed LATAM POPs than Bunny or Cloudflare. Fastly does **not** host uploaded files; it is origin-pull only. Source: same page, “Can Fastly host my content?”

### HTML cache behavior

Cloudflare CDN **does not cache HTML or JSON by default** when you proxy an origin. Default cache is by file extension (css, js, png, …). To cache extra types on a proxied origin, use **Cache Rules** and set the request **Eligible for cache**. Source: [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/), [Cache Rules settings](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/).

**Pages and Workers static assets skip that trap.** Cloudflare caches those assets on the network. First request fills the nearest location; later misses can fill from a nearby tier, not from origin. Source: [Workers static assets](https://developers.cloudflare.com/workers/static-assets/).

Bunny Smart Cache also restricts cache to known extensions. To cache HTML, add an Edge Rule **Override Cache Time**. Bunny does not watch the origin for changes; a file stays until TTL, eviction, or purge. Source: [Smart Cache](https://docs.bunny.net/cdn/smart-cache), [Purge Cache](https://docs.bunny.net/cdn/purge-cache).

## File-size limits (this decides sqlite placement)

| Limit | Value | Source |
| --- | --- | --- |
| Pages one file | **25 MiB** | [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) |
| Workers static asset one file | **25 MiB** (Free and Paid) | [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) |
| Pages files per site (Free) | 20,000 | [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) |
| Cloudflare CDN cacheable object (Free/Pro/Business) | **512 MB** | [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/) |
| Cloudflare CDN cacheable object (Enterprise default) | 5 GB | same |
| Range requests from cache | Yes, if origin sent `Content-Length` (HTTP 206) | same |

A Classic Era `catalog.sqlite` can exceed 25 MiB. Do not put it in Pages. Put it in R2. If the file is also larger than 512 MB, the **edge CDN cache will not store it** on Free/Pro/Business. Readers then hit R2 on each miss. R2 still has **no egress fee**. TTFB is worse than an edge hit. Mitigations: keep the Snapshot under 512 MB if possible; enable **Smart Tiered Cache** on the R2 custom domain (Cloudflare’s own advice for R2); do not enable Cache Reserve for R2 custom domains (Cloudflare says Cache Reserve is **not** used for R2 public buckets on the zone). Sources: [R2 public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/), [Cache Reserve](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/).

Cache Reserve needs a **paid** plan, TTL ≥ 10 hours, and `Content-Length`. It does **not** support origin Range from Cache Reserve. Skip it for v1.

## Default design

```
GitHub repo  -- Snapshot of record (catalog.sqlite + manifest)
     |
     | CI after Distill
     +--> Cloudflare Pages  -- HTML, hashed assets, search index (≤25 MiB)
     +--> Cloudflare R2     -- catalog.sqlite (+ large index if needed)
              |
              +-- custom domain, e.g. snapshot host on the same zone
              +-- Cloudflare Cache + Smart Tiered Cache
```

### 1. Pages: HTML and assets

Deploy the static site with Wrangler or the Pages Git integration. Do **not** add Pages Functions for v1. Functions bill as Workers. `run_worker_first` on the Free plan can return **429** when the Worker quota is exhausted. Source: [Static assets billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/).

Set headers with `_headers` in the asset root. Source: [Pages headers](https://developers.cloudflare.com/pages/configuration/headers/).

Example:

```
/static/*
  Cache-Control: public, max-age=31556952, immutable

/*.html
  Cache-Control: public, max-age=300, s-maxage=86400, stale-while-revalidate=604800

/search/*
  Cache-Control: public, max-age=300, s-maxage=86400
```

A new Pages deploy publishes a new asset set. Content-hashed `/static/*` does not need purge. HTML URLs stay the same; a deploy plus a short browser `max-age` is enough. Optional: purge HTML prefixes after deploy.

### 2. R2: catalog.sqlite

Upload the **same bytes** as GitHub `snapshots/era/catalog.sqlite`. Use a content-hash in the object key, for example `/era/<hash>/catalog.sqlite`, plus a stable `/era/catalog.sqlite` that you overwrite. Point a custom domain at the bucket. Enable Cloudflare Cache on that hostname. Source: [R2 public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/).

Do not use `*.r2.dev` in production. Cache and WAF are not available on that URL. Same source.

Cache Rule on the snapshot hostname: **Eligible for cache**. Edge TTL: respect origin `Cache-Control`, or override to at least 24 hours. Origin headers:

```
Cache-Control: public, max-age=3600, s-maxage=604800
Content-Type: application/vnd.sqlite3
Accept-Ranges: bytes
```

Keep `Content-Length` so Range requests can return 206 from cache. That helps later wasm/sql.js readers. Source: [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/).

After each Snapshot: overwrite the stable key, then **purge that URL**. Do not rely on TTL alone for the sqlite Query door.

R2 cost at small scale stays inside the free tier (10 GB, 10 million Class B reads). A 200 MB file × 50,000 full downloads ≈ 10 TB transfer: **$0 egress**. Class B: 50,000 reads is far under 10 million.

### 3. Search index

If the index file is ≤ 25 MiB, ship it with Pages next to HTML. If it is larger, treat it like sqlite: R2 + cache + hashed URL.

### 4. Purge and Snapshot identity

One Snapshot hash must match GitHub, CDN HTML, CDN sqlite, and MCP. CI must:

1. Publish sqlite to GitHub and to R2 with the same hash.
2. Deploy Pages built from that Snapshot.
3. Purge R2 stable URLs.

Do not serve HTML from Snapshot N and sqlite from Snapshot N−1.

### 5. What not to do

- **Do not** use GitHub Releases or `raw.githubusercontent.com` as the public CDN. That is one Query door, not the speed door.
- **Do not** put Observed D1 on HTML or sqlite requests. D1 is later, counters only.
- **Do not** enable Workers Cache on a Worker that only wraps static files. With Workers Cache on, **even static asset requests bill as Worker requests**. Source: [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) note 4.
- **Do not** add Bunny or Fastly in front of Pages for v1. Extra hop, extra bill, extra purge path. YAGNI.

## Fallback (only if the default fails)

**Bunny Storage + Bunny CDN Standard**, three storage regions (for example London or Frankfurt, New York, São Paulo). Storage: **$0.01/GB per region** (HDD, first two regions), **free traffic from Storage to CDN**, **$1 monthly minimum**. CDN: **$0.01/GB** EU/NA, **$0.045/GB** SA. Source: [Bunny Storage](https://bunny.net/storage/), [Bunny pricing](https://bunny.net/pricing/). Cache HTML with an Edge Rule. Purge on Snapshot. Use this if Cloudflare’s 512 MB cache cap or a Pages file-count cap blocks the catalog.

Do not pick Fastly as the cheap default. Bandwidth after 100 GB is an order of magnitude above Bunny in EU/NA ($0.12 vs $0.01). Fastly’s free 100 GB and instant purge are useful for tests, not for sqlite downloads.

## Open measurements (not blockers)

- Measure real `catalog.sqlite` size after Distill. If it is over 512 MB, plan split files or accept R2-origin TTFB on cold PoPs.
- Measure search-index size. That chooses Pages vs R2.
- After first deploy, measure TTFB from EU, US, and Brazil (for example Cloudflare Observatory or a three-region probe). Adjust TTL only if HTML is stale or sqlite is cold.

## Sources

- Cloudflare Workers pricing: https://developers.cloudflare.com/workers/platform/pricing/
- Cloudflare Workers limits: https://developers.cloudflare.com/workers/platform/limits/
- Cloudflare Pages limits: https://developers.cloudflare.com/pages/platform/limits/
- Cloudflare Pages headers: https://developers.cloudflare.com/pages/configuration/headers/
- Cloudflare static assets: https://developers.cloudflare.com/workers/static-assets/
- Cloudflare static assets billing: https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/
- Cloudflare default cache: https://developers.cloudflare.com/cache/concepts/default-cache-behavior/
- Cloudflare Cache Rules: https://developers.cloudflare.com/cache/how-to/cache-rules/settings/
- Cloudflare R2 pricing: https://developers.cloudflare.com/r2/pricing/
- Cloudflare R2 public buckets: https://developers.cloudflare.com/r2/buckets/public-buckets/
- Cloudflare Cache Reserve: https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/
- Cloudflare network map: https://www.cloudflare.com/network/
- Bunny pricing: https://bunny.net/pricing/
- Bunny network: https://bunny.net/network/
- Bunny Storage: https://bunny.net/storage/
- Bunny Smart Cache: https://docs.bunny.net/cdn/smart-cache
- Bunny purge: https://docs.bunny.net/cdn/purge-cache
- Fastly pricing: https://www.fastly.com/pricing
- Fastly POPs: https://www.fastly.com/documentation/guides/getting-started/concepts/using-fastlys-global-pop-network
