# Open-source SEO platform landscape + a free-data design for competitor keyword-gap and traffic estimation

Compiled 19 December 2026. Every factual claim carries a `[n]` that maps to a URL in **Sources** at the
end; anything I could not confirm from a page I actually opened is marked **UNVERIFIED**.

Repository metadata (stars, licence, dates, commit counts, contributors, releases) was read from the
GitHub REST API on 2026-12-19, not from search snippets. Data-source and feature claims were read from
each repo's own README, docs and source files.

---

# Part 1 — The existing landscape

## 1.1 Summary table

| Project | Licence | Stars | Activity (as of 2026-12-19) | Stack | Data sources | Competitor keyword gap? | Traffic estimation? | Commercial SaaS on top? |
|---|---|---|---|---|---|---|---|---|
| [every-app/open-seo](https://github.com/every-app/open-seo) | MIT [15] | 30,922 [8] | 1,300 commits total, 726 in last 90 days, 21 contributors, release v0.1.36 on 2026-12-15 [8] | TypeScript, Cloudflare Workers, Drizzle (Postgres + SQLite) [8][9] | **Paid**: DataForSEO (Labs + SERP + Google Ads endpoints) [9][10] | **No** — no one-click gap report; you join two ranked-keyword pulls yourself [11] | **Yes**, but it is DataForSEO's ETV, not a model you own [13][16] | **Yes** (MIT) [15] |
| [upgrade-ventures/upgradeseo](https://github.com/upgrade-ventures/upgradeseo) | MIT + trademark policy [23][24] | 6 [17] | 462 commits, **0 in last 90 days** (last push 2026-08-18), 19 contributors, no releases [17] | TypeScript, Cloudflare/D1, Drizzle [17][18] | **Free only**: Google Autocomplete, Common Crawl, Bing Webmaster, Microsoft/Google Ads, OpenPageRank; Bright Data SERP optional and off by default [18][19] | **No** — competitor feature is a Common Crawl *targeting* footprint, explicitly not positions [21][22] | **No** — docs state third-party traffic estimates are not available from any free source [19] | **Yes** (MIT), must rename if you ship a modified version [23] |
| [SelmiAbderrahim/rankme.fast](https://github.com/SelmiAbderrahim/rankme.fast) | AGPL-3.0 [26] | 1,104 [25] | 125 commits, all in last 90 days but last push 2026-10-28, 1 contributor, no releases [25] | TypeScript, Express + React, MongoDB + PostgreSQL + Redis, BullMQ [26] | **Paid vendor keys**: DataForSEO, Google APIs, Firecrawl, LLM providers; `fake` backends for demo [26] | Partial — link-gap, competitor discovery, competitor content; gap work is DataForSEO-backed [26] | **Yes** — "Traffic Insights" snapshots (monthly organic visits, top countries, 24-month history) from DataForSEO Labs [27] | **No** for a closed SaaS — AGPL network clause [26] |
| [SEOpen/seopen](https://github.com/SEOpen/seopen) | AGPL-3.0 [29] | 3 [28] | 102 commits, all in last 90 days, 1 contributor, release v0.2.0 on 2026-12-10 [28] | Next.js 16, Drizzle/Postgres, pg-boss worker [29] | **Paid**: DataForSEO for research, rank, audits, backlinks, Local, AI visibility; Google APIs for GSC/GA4 [29] | **Yes** — `/domains/gap` keyword-gap page [29] | **Yes** — domain research returns estimated organic traffic [29] | **No** for a closed SaaS — AGPL [29] |
| [testedmedia/seo-command-center](https://github.com/testedmedia/seo-command-center) | MIT [30] | 32 [30] | 16 commits, **0 in last 90 days** (last push 2026-07-16), 1 contributor, v1.0.0 [30] | Python 3.9 stdlib only, SQLite, static HTML, optional Cloudflare Pages [31] | **Paid**: DataForSEO (~$4/mo typical) [31] | **Yes** — `tracker/competitor_gap.py` runs `competitors_domain` + `domain_intersection` [32] | **Yes** — Site Explorer shows traffic and traffic value from DataForSEO [31] | **Yes** (MIT) [30] |
| [towfiqi/serpbear](https://github.com/towfiqi/serpbear) | MIT [33] | 2,219 [33] | 305 commits, 6 in last 90 days, 14 contributors, v3.1.2 on 2026-10-30 [33] | Next.js, SQLite [34] | Scrapers/proxies (ScrapingAnt, ScrapingRobot, SearchApi, SerpApi, HasData) + Google Ads test account + GSC [34] | **No** | **No** | **Yes** (MIT) [33] |
| [IamRamgarhia/All-In-One-Free-SEO-Tool](https://github.com/IamRamgarhia/All-In-One-Free-SEO-Tool) | MIT [35] | 162 [35] | Created 2026-05-02, last push 2026-11-20 [35] | Next.js 16, React 19, SQLite + Drizzle, Playwright [36] | **Free**: GSC/GA4/PageSpeed, Trends, autocomplete, Common Crawl, Bing/DDG, headless browser SERP scraping [36] | **No** — "content gap" is own-GSC only; source says competitor ranked keywords need a third-party SERP API [38] | **No** — volume is a 5-bucket heuristic, not a number [37] | **Yes** — README explicitly permits a paid hosted SaaS [36] |
| [fenjo26/OpenGSC](https://github.com/fenjo26/OpenGSC) | MIT [39] | 71 [39] | Created 2026-04-21, last push 2026-12-17 [39] | TypeScript, self-hosted on VPS, PM2/Nginx [40] | GSC-first; Serper / DataForSEO / ScrapingRobot for SERPs; Ahrefs API for backlinks [40] | **Yes** — competitor keyword gap joined against your own GSC data, but competitor side is DataForSEO [40] | **Yes** — Demand → By domain returns estimated organic traffic from DataForSEO [40] | **Yes** (MIT) [39] |
| [databluedev/searchmirror](https://github.com/databluedev/searchmirror) | AGPL-3.0 [43] | 110 [43] | Created 2026-09-05, last push 2026-10-01 [43] | Python [43] | Paid DataBlue SERP API, BYO key [44] | No (rank tracking + AI visibility) [44] | No [44] | **No** — AGPL [44] |
| [nodemaven/serpmaven](https://github.com/nodemaven/serpmaven) | MIT [41] | 145 [41] | Created 2026-10-01, last push 2026-12-11 [41] | Python, real Chrome browser + residential proxy [42] | Self-scraped Google SERPs; **requires paid residential proxies** [42] | No (it is a SERP source, not an analysis tool) [42] | No [42] | **Yes** (MIT), but the data path is proxies you pay for [42] |
| [IncomeStreamSurfer/seo-keyword-gap-finder](https://github.com/IncomeStreamSurfer/seo-keyword-gap-finder) | MIT [45] | 6 [45] | Created 2026-12-13 [45] | Python [45] | Paid DataForSEO + own crawling [46] | **Yes**, on DataForSEO [46] | No [46] | **Yes** (MIT) [45] |
| [Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo) | Apache-2.0 [47] | 11,165 [47] | Created 2026-09-03, last push 2026-11-20 [47] | TypeScript, Docker [48] | LLM providers + search services, BYO keys [48] | No — AI/GEO brand visibility, not SEO keyword gap [48] | No [48] | **Yes** (Apache-2.0) [48] |
| [serphacker/serposcope](https://github.com/serphacker/serposcope) | MIT [49] | 753 [49] | **Archived**, last push 2024-01-22 [49] | JavaScript [49] | Scraping [49] | No | No | **Yes** (MIT), but dead [49] |

## 1.2 The load-bearing finding

**No project I verified does competitor keyword-gap analysis or competitor traffic estimation on free data
alone.** Every one that ships a real gap report buys the competitor side from DataForSEO:

- open-seo: "Bring your own DataForSEO API key and pay only for what you use" [9]; its hosted plan adds a
  28% markup on DataForSEO calls [9]. Its ranked-keyword and domain-overview numbers come straight from
  `dataforseo.domain.rankedKeywords` and `domain.rankOverview` (`metrics.organic.etv`) [13][16].
- SEOpen: research, rank, audits, backlinks, Local and AI visibility all need a real DataForSEO account [29].
- seo-command-center: `competitor_gap.py` posts to
  `dataforseo_labs/google/competitors_domain/live` and `domain_intersection/live`, ~$0.05 per brand [32].
- rankme.fast: every vendor-backed feature is behind `PROVIDER_*` selectors pointing at DataForSEO [26].
- OpenGSC: the gap screen joins DataForSEO competitor keywords against your own GSC data [40].

The two projects that genuinely run on free data both **stop short of positions on purpose**:

- upgradeseo's source says it in plain words: "what they TARGET → this file, free … what they RANK for →
  no free licensed source exists; only a human running a search can put that number in the database"
  [21], and its DATA_SOURCES.md lists "competitor SERP occupants, third-party traffic estimates" under
  "What no free source provides" [19].
- All-In-One-Free-SEO-Tool's content-gap action says: "For full Ahrefs-style 'queries the competitor ranks
  for that we don't', we'd need a third-party SERP API" [38]. Its volume estimator is a 5-bucket
  heuristic from Google Trends + autocomplete presence, not a number [37].

Also worth knowing: **open-seo has no keyword-gap feature at all.** Its own marketing page states it:
"OpenSEO does not have a one-click 'keyword gap' report that takes two domains and returns the
difference" [11]. Its traffic number is the vendor's ETV [13], and its own editorial warns that such
estimates are "directionally useful and numerically unreliable" [12].

## 1.3 Licence verdict for a paid SaaS

- **Safe to build on**: MIT (open-seo [15], upgradeseo [24], seo-command-center [30], serpbear [33],
  All-In-One-Free-SEO-Tool [35], OpenGSC [39], serpmaven [41], seo-keyword-gap-finder [45]) and
  Apache-2.0 (niubigeo [47]).
- **Avoid for a closed-source SaaS**: AGPL-3.0 (rankme.fast [26], seopen [29], searchmirror [44]).
  rankme.fast states the obligation explicitly: "If you run a modified version as a network service, you
  must offer its source to the users of that service" [26]; seopen says the same in its own words [29].
- **Naming**: upgradeseo's MIT licence is paired with a trademark policy — you may fork and commercialise
  freely, but you must rename a distributed modified version [23]. open-seo's licence file carries only
  the MIT text and a copyright line [15].

## 1.4 What to reuse, what to write

- upgradeseo's `src/server/lib/free-seo/commoncrawl.ts` is the most valuable single file in this
  landscape for a free-data build: it documents four measured Common Crawl failure modes (wildcard URL
  returns 504, CDX fails on roughly half of attempts, `limit` truncates in SURT order so a small limit
  returns a *biased* sample, and failure must never be collapsed with "no pages") and ships retry and
  WARC range-read handling [20].
- open-seo's `0004-keyword-data-source-routing.md` records why the direct Google Ads API is unusable in a
  SaaS — Google's policy forbids collecting Keyword Planner data for anything other than creating or
  managing Google Ads campaigns [10].
- The gap/traffic logic itself you will write yourself; nothing free exists to copy.

---

# Part 2 — The design

## 2.0 The honest framing

A competitor's ranked keywords are not a free data type. The gap feature therefore has to be split into
two products with different honesty levels:

- **Tier A — free, complete, no positions:** what a competitor *targets and publishes* (Common Crawl
  corpus + page terms + autocomplete expansion), joined against your own site's real Search Console
  queries. This is a content/topic gap and it is fully buildable on free data.
- **Tier B — real positions, rate-limited and/or paid:** attach actual SERP positions to a bounded set
  of candidate keywords, then run the traffic model. This is where the free tier runs out.

Ship Tier A as the product and Tier B as a metered add-on. Every project that tried to do Tier B on free
data either stopped at targeting [21][38] or fell back to a paid vendor [9][29][31][40].

## 2.1 (a) Inputs keyword-gap actually requires, and the cheapest free source for each

| Input | Why it is needed | Cheapest free source | Real limit |
|---|---|---|---|
| **Keyword universe** (candidate queries) | The join domain; without it "gap" is undefined | Google + Bing autocomplete fan-out (public endpoints, no key) [19][36]; Common Crawl page titles/H1/slugs and anchor text for the competitor [21][73] | Autocomplete returns suggestions, not demand. A seed cluster typically yields hundreds to low thousands of unique queries after dedup; unbounded in principle but rate-limited in practice |
| **Your own ranked keywords + positions** | The "we already have it" side of the gap | Google Search Console API (free OAuth) — exact queries, clicks, impressions, positions [19][38] | Only sites the user owns/verifies [19] |
| **Competitor ranked keywords + positions** | The "they have it, we don't" side | **No free licensed source exists** [19][21]. Options: GSC is not available; SERP scraping violates Google's ToS in the general case [59]; official free SERP APIs are gone or tiny (Custom Search JSON API is closed to new customers and discontinued 1 Jan 2027 [63]; Bing Search APIs were retired 11 Aug 2025 [64]; Brave gives $5 free credit/month ≈ 1,000 searches at $5/1,000 [68]; Mojeek is paid with only a one-off signup credit and 1-hour caching on the Startup plan [69]) | See §2.2 for realistic counts |
| **Search volume** | Weights the gap list and drives the traffic model | No free exact Google volume exists [36][37]. Free proxies: the Bing Webmaster API's `GetKeywordStats(q, country, language)` returns historical keyword statistics for a query [66], and the API key is free [67]; Google Trends gives a 0–100 relative index [37] and the official Trends API is still an application-only alpha [57] | Bing demand is not Google demand — upgradeseo makes the same point about Microsoft-sourced volumes: "ordering holds, absolutes run lower" [19]. The exact impression field names in `KeywordStats` are **UNVERIFIED** from a primary Microsoft page. Trends is relative only |
| **CTR model** | Converts position → clicks | Published curves: Advanced Web Ranking's monthly CTR study (public since 2015, segmented by country/device/intent/SERP feature) [52], with the July 2026 US-desktop top-20 table published inline [50]; Sistrix's 80M-keyword study showing CTR is set by SERP layout [53]. Best of all: **derive your own curve from each user's connected GSC** (real clicks ÷ impressions by position) | See §2.3 on licensing and accuracy |
| **Brand terms (both sides)** | A raw gap is mostly brand noise | User-supplied brand lists + heuristics; open-seo's own gap page shows a 79-keyword site whose top rows are all its own name, leaving three real service rankings [11] | Cheap, but mandatory — without it the report is noise [11] |
| **SERP-feature flags** (AI Overview, ads, local pack) | They change CTR by 2–50× [50][53] | Observe them yourself on the SERPs you already fetch for Tier B; otherwise assume the population average | See §2.3 |

## 2.2 (b) Enumerating a competitor's ranked keywords on free data — techniques and realistic limits

**1. Autocomplete expansion.** Fan out from seeds with prefixes, suffixes, alphabet soup and modifier
lists against `suggestqueries.google.com` and Bing's suggestion endpoint. Free, no key; used by
upgradeseo for keyword ideas [19] and by All-In-One-Free-SEO-Tool as "Google autocomplete fan-out (no
API key — public endpoint)" [36]. It gives you *queries people type*, never *where anyone ranks*.
Realistic yield: a few hundred to a few thousand unique queries per seed cluster after dedup, at a
handful of requests per query. It is a universe generator, not a ranked-keyword source.

**2. Common Crawl URL corpus + page terms.** Query the CDX index for the competitor's domain, read the
WARC records, and extract titles, H1s and URL slugs as "targeted phrases". This is exactly what
upgradeseo does, and it is the best free technique available [21][22]. Concrete parameters and limits,
measured by that project on 2026-08-15 [20]:

- Use `matchType=domain` with an explicit `fl=` field list. A wildcard `?url=domain.com/*` returns
  HTTP 504 after ~11.5 s, reproducibly [20].
- The CDX server fails on roughly half of attempts in a single sitting; the same query returned 200 in
  19.8 s and 504 thirty seconds earlier. Retry with backoff and treat failure as "no data this month",
  never as "this competitor has no pages" [20].
- Latency is 8–20 s even on success, so timeouts must be generous and this must be a batch job, never a
  page load [20][22].
- `limit` truncates in SURT (sorted URL) order, not randomly: at `limit=200` antler.co returned 100%
  English and zero Arabic pages; at `limit=1000` the same query returned 11 `ara,eng` and 22 `por,eng`
  pages. Ask for far more rows than seem necessary (their default is 2000) and treat a full-to-the-limit
  result as incomplete [20].
- Content fetch is the slow part, so it is bounded to a prefix (they use 25–40 pages) [20][21].

For anchor text at scale, Common Crawl's WAT files contain "links extracted from HTML pages" plus
response metadata [73], and the URL Index (formerly the Columnar Index) is Parquet on S3, queryable with
Athena, Spark, DuckDB or Polars [72]. Crawl data is free to access and hosted under the AWS Open Data
program [71]; the newest index at time of writing is `CC-MAIN-2026-43` (October 2026) [74]. Common
Crawl's Terms of Use grant a limited, non-exclusive licence rather than an open-data licence [70] —
read them before you redistribute derived data commercially.

Realistic keyword count: a mid-size competitor's URL inventory is thousands of URLs; the *phrase* list
derived from titles/H1s/slugs is typically hundreds of distinct phrases, and upgradeseo renders the top
25 [22]. This is a targeting footprint, not a ranked-keyword list, and it must never be labelled
"position" [21].

**3. `site:` queries.** Not viable for a paid product. Google's Terms of Service (effective 30 July
2026) prohibit "using automated means to access content from any of our services in violation of the
machine-readable instructions on our web pages (for example, robots.txt files that disallow crawling,
training, or other activities)" [58][59]. Google's Ads developer policy separately forbids "Scraping
Google Search or purchasing scraped data" for Google Ads developer services [60].

**4. SERP scraping of a seed keyword set.** The only way to get real positions yourself. It needs
residential proxies and constant babysitting: serpmaven's README documents warming a sticky proxy IP
before the first query, retiring a served IP after ~300 queries, dropping IPs that return unrelated
results, and re-asking a query on a fresh IP when refused [42]. It is explicit that it is "not a free
Google Search API" [42]. Combined with the Google ToS clause above [59], this is a legal and
operational risk you should price in, not a default.

Licensed alternatives and their free budgets:
- Brave Search API: $5 free credit every month, Search at $5.00 per 1,000 requests → **~1,000 searches/month free** [68].
- Google Custom Search JSON API: 100 free queries/day, **closed to new customers**, discontinued 1 January 2027 [63] — do not build on it.
- Bing Search APIs: **retired 11 August 2025** [64] — gone.
- Mojeek: £2 per 1,000 requests on Startup, a one-off free credit that requires a bank card, and the Startup plan only permits 1-hour result caching (storage rights start at Business) [69] — not a free tier you can build a SaaS on.

Realistic limit: at ~1,000 searches/month free you can attach real positions to ~1,000 (keyword, domain)
pairs per month. That is enough for a focused niche gap on the top of the funnel, and nowhere near a
domain-wide ranked-keyword list (open-seo's own example competitor ranks for 49,475 keywords [11]).
Scaling to domain-wide coverage means paying for SERPs — which is precisely why every shipping product
in Part 1 pays DataForSEO.

**5. Search Console for your own site.** Exact, free, official, and the only source that gives real
clicks and positions [19][38]. Use it for the "we" side of the gap and for calibrating the model (§2.3).

**6. Public datasets.** Common Crawl (WARC/WET/WAT + URL Index) is the only one with real coverage
[71][72][73]. There is no public dataset of (domain, keyword, position) tuples that I could verify.

**Recommended v1 pipeline:** competitor domain → Common Crawl CDX inventory (limit ≥2000, retries) →
WARC range reads for a bounded prefix → title/H1/slug phrases → autocomplete expansion on those phrases
→ Bing `GetKeywordStats` for a relative demand index → SERP spot-checks on the top N candidates →
join against the user's GSC queries with brand terms excluded on both sides.

## 2.3 (c) Traffic estimation without clickstream data

### The model

```
traffic(domain) = Σ_k  volume(k) × CTR(position(k))     ×  SERP-feature multiplier(k)
```

This is the standard construction; Ahrefs describes the same five steps (keywords → volume → position →
predicted CTR → sum) [55], and open-seo's editorial describes it as "find the keywords a domain ranks
for, look up each keyword's estimated search volume, apply an assumed click-through rate for the
position held, and add it all up" [12].

Three corrections are not optional:

1. **De-duplicate close variants.** Google Ads groups close variants and reports the group's volume
   against every member, so one pool of demand gets counted several times. open-seo documents a real
   case: five mold-related keywords all reporting 74,000 volume and 22,496 traffic on one URL, and three
   more sharing 165,000 on one URL [12]. This inflates both keyword counts and traffic.
2. **Apply a SERP-feature multiplier.** AWR's July 2026 US-desktop data: position 1 earns 20.02% across
   all SERP types but **9.69% when an AI Overview is present** (−52%); position 2 falls 10.36% → 3.69%,
   position 3 3.89% → 1.70%; AI Overviews appeared on 43% of sampled desktop SERPs; 74.3% of AI Overview
   SERPs end without an organic click vs 53.6% without [50]. Sistrix's 80M-keyword study makes the same
   structural point: CTR is determined by SERP layout, not position alone (sitelinks push position 1 to
   46.9%, Google Shopping pulls it to 13%) [53].
3. **Group by ranking URL, not by keyword.** A page count cannot be inflated by close variants, and
   pages map to work [12].

### Published CTR curves — what is free to use

| Curve | Availability | Licence for redistribution |
|---|---|---|
| **Advanced Web Ranking CTR study** — monthly since 2015, segmented by country, device, intent, keyword length, industry and SERP features; free study tool page [52]; the July 2026 top-20 table (all SERPs vs AI Overview) is published inline [50] | Public to read; machine-readable via `GET /v3/ctr-curves`, which the docs describe as "public data, the same for every account", but the call requires an AWR API token [51] | **UNVERIFIED** — I found no open licence on the study or its API. Treat it as a reference to check your model against, not as data you can redistribute |
| **Sistrix CTR study** — 80M keywords, published 2020, modified 2025 [53] | Public blog | **UNVERIFIED** — no open licence found |
| **SparkToro / Similarweb zero-click** — 68.01% of Google searches ended without a click in the first four months of 2026, up from 60.45% in 2024 [54] | Public blog | **UNVERIFIED** — no open licence found |
| **Your own users' Search Console** — real clicks ÷ impressions by position, per account [19] | Free, exact, first-party | Yours to use |

**Recommendation:** do not ship a third-party curve as *your* data. Ship a default curve (hard-coded from
the published AWR table, cited), and replace it per account with a curve fitted to that account's own
GSC position/CTR data. That is both more accurate and licence-clean.

### How accurate is this, really

| Study | Sample | Result |
|---|---|---|
| Ahrefs, 2022 [55] | 1,635 sites, US | Median deviation from GSC **49.52%** (Ahrefs) and **68.36%** (Semrush); Pearson correlation with GSC 0.76 and 0.74 |
| Stanislav Peev, Nov 2026 [56] | 15 sites, 101,141 real GSC clicks, Oct 2026, mostly Bulgarian | Median estimate was **35% of real clicks**; the tool overestimated the keywords it knew by 2.4× and missed 81% of clicks (40% from anonymised queries no keyword database can hold, 40% from named queries it did not list); rank correlation 0.71; six "accurate" totals were compensating errors |

Ahrefs names the four error sources: you cannot know all ranked keywords, volumes are imprecise, SERPs
are volatile, and CTR is very hard to predict [55]. open-seo's own page reaches the same verdict —
"directionally useful and numerically unreliable… treat an estimate as an order of magnitude and a
trend, never as a figure to plan revenue against" [12].

**Practical consequences for the product:**
- Never show a single traffic number. Show a band (e.g. 0.5×–2× the point estimate) and a "low
  confidence" label when the keyword set is small.
- Ranking competitors against each other is the trustworthy use (correlation 0.71–0.76) [55][56].
- Small-language markets are worst: 9 of 10 Bulgarian sites were estimated at under half their real
  clicks, while the Slovak/Romanian/UK/US sites landed at 76–117% [56].
- Offer a per-account correction factor. Ahrefs suggests exactly this: the relationship between your own
  GSC traffic and the estimate should hold roughly for competitors in the same industry [55].

### Free popularity proxies for calibration

| Proxy | Cost / access | Licence / caveat |
|---|---|---|
| **Chrome UX Report (CrUX)** | API free with a Google Cloud key [75]; popularity **rank magnitude** (top 1k / 10k / 100k / 1M / 10M) is a BigQuery field added with the Feb 2021 dataset [76] | Tranco lists CrUX as "available under a CC BY-SA 4.0 license" [78]. Whether that licence covers **API** responses is an open question raised on the CrUX discussion group in Aug 2026 with no visible answer [77] → **UNVERIFIED** |
| **Tranco** | Free list, HTTP API and BigQuery table; standard list is 1M domains averaged over 30 days [78] | Its component lists carry different licences: Cisco Umbrella (free of charge), Majestic (CC BY 3.0), Farsight (default list only), CrUX (CC BY-SA 4.0) and **Cloudflare Radar (CC BY-NC 4.0)** [78]. The default list therefore embeds a non-commercial source. Whether the combined list is safe for commercial redistribution is **UNVERIFIED** — get written confirmation before shipping |
| **Cloudflare Radar** | Free API [79] | **CC BY-NC 4.0** [79] → **not usable for a paid SaaS**. Use it internally for validation only |
| **HTTP Archive** | Public BigQuery dataset; URLs come from CrUX [80] | The FAQ I read states no data licence at all [80] → **UNVERIFIED**; clear it with them before commercial use |
| **Wikimedia pageviews** | Free dumps and API [81] | **All Analytics datasets are CC0** [81]; high-volume/commercial access must follow Wikimedia's API policy or go through Wikimedia Enterprise [82]. Useful as a topic-demand proxy, not as a domain-traffic proxy |
| **The user's own Search Console** | Free, exact [19] | The only calibration source with no licence question. Use it as the primary anchor |

## 2.4 (d) v1 architecture, stack and build estimate

### Licensing base
Fork **open-seo** (MIT [15]) or **upgradeseo** (MIT [24]) rather than an AGPL project. upgradeseo is the
closer starting point because its data layer is already free-source-shaped [18][19] and its Common Crawl
client is production-hardened [20] — but it has had no commits since 2026-08-18 [17], so budget for
merging upstream open-seo changes (it is a fork of the same codebase [24]) and expect to own the code.

### Stack (all things a solo developer can run)
- **App:** Next.js (App Router) + TypeScript + Tailwind — the common denominator across open-seo,
  upgradeseo, seopen and All-In-One-Free-SEO-Tool [9][18][29][36].
- **DB:** Postgres + Drizzle ORM (open-seo and seopen both use Drizzle [9][29]); SQLite is enough for a
  single-node v1 (All-In-One and seo-command-center both do it [31][36]).
- **Jobs:** pg-boss (seopen [29]) if you want zero extra infra; Cloudflare Queues if you deploy on
  Workers like open-seo [9].
- **Harvest workers:** plain Node with `fetch` + `AbortSignal.timeout` for Common Crawl CDX and WARC
  range reads [20]; Playwright only if you accept SERP-scraping risk [36][42].
- **Storage:** R2/S3 for raw harvests and snapshots; Postgres for normalised rows.
- **Billing:** Stripe. **Deploy:** one VPS (Hetzner/Oracle free tier) or Cloudflare Workers.

### Data model (minimum)
`competitor_profiles` → `competitor_pages` (url, crawl_id, languages, slug, title, h1) →
`candidate_keywords` (phrase, source, demand_index) → `serp_observations` (keyword, domain, position,
serp_features, observed_at) → `own_gsc_queries` (query, clicks, impressions, position, date) →
`traffic_estimates` (domain, period, point, low, high, method_version).

### Build estimate (my estimate, not sourced)

| Phase | Scope | Weeks (solo, full-time) |
|---|---|---|
| 1 | Fork + strip DataForSEO coupling; auth, projects, DB schema | 2 |
| 2 | Common Crawl harvest pipeline (CDX + WARC + retries + scheduling) | 2 |
| 3 | Autocomplete expansion + Bing keyword-stats demand index + caching | 1.5 |
| 4 | GSC OAuth + own-query import + brand exclusion | 1.5 |
| 5 | Gap engine (join, brand filter, page grouping) + UI | 2 |
| 6 | Traffic model, CTR curve, band/confidence, per-account calibration | 2 |
| 7 | Optional SERP spot-check module (Brave free tier first) | 1.5 |
| 8 | Billing, quotas, onboarding, docs, deploy | 2 |
| **Total** | | **~14.5 weeks** |

Cut phases 6–7 and you have a shippable "competitor targeting gap" product in ~9 weeks. The riskiest
parts are not the code: they are Common Crawl reliability [20], the legal status of any SERP access
[59][60], and the credibility of the traffic number [55][56].

### The three things that will sink v1 if ignored
1. **Do not present estimates as measurements.** Band + confidence + "calibrated against your Search
   Console" is the product's trust story; the accuracy literature gives you the numbers to justify it
   [55][56].
2. **Do not label targeting data as rankings.** upgradeseo enforces this in code comments [21]; keep the
   same discipline or the product becomes a liability.
3. **Do not build the data path on a retiring free tier.** Custom Search JSON API ends 1 Jan 2027 [63],
   Bing Search APIs are already gone [64], Cloudflare Radar is non-commercial [79], and Tranco's default
   list mixes licence families [78].

---

## Sources

[8] https://api.github.com/repos/every-app/open-seo
[9] https://raw.githubusercontent.com/every-app/open-seo/main/README.md
[10] https://raw.githubusercontent.com/every-app/open-seo/main/docs/maintainers/specs/0004-keyword-data-source-routing.md
[11] https://raw.githubusercontent.com/every-app/open-seo/main/web/content/marketing/library/keyword-gap-analysis.mdx
[12] https://raw.githubusercontent.com/every-app/open-seo/main/web/content/marketing/library/competitor-traffic-estimates.mdx
[13] https://raw.githubusercontent.com/every-app/open-seo/main/src/server/features/domain/services/DomainService.ts
[15] https://raw.githubusercontent.com/every-app/open-seo/main/LICENSE
[16] https://raw.githubusercontent.com/every-app/open-seo/main/src/server/mcp/tools/get-domain-overview.ts
[17] https://api.github.com/repos/upgrade-ventures/upgradeseo
[18] https://raw.githubusercontent.com/upgrade-ventures/upgradeseo/main/README.md
[19] https://raw.githubusercontent.com/upgrade-ventures/upgradeseo/main/docs/DATA_SOURCES.md
[20] https://raw.githubusercontent.com/upgrade-ventures/upgradeseo/main/src/server/lib/free-seo/commoncrawl.ts
[21] https://raw.githubusercontent.com/upgrade-ventures/upgradeseo/main/src/server/lib/free-seo/competitor-footprint.ts
[22] https://raw.githubusercontent.com/upgrade-ventures/upgradeseo/main/src/server/features/competitors/competitorService.ts
[23] https://raw.githubusercontent.com/upgrade-ventures/upgradeseo/main/TRADEMARK.md
[24] https://raw.githubusercontent.com/upgrade-ventures/upgradeseo/main/LICENSE
[25] https://api.github.com/repos/SelmiAbderrahim/rankme.fast
[26] https://raw.githubusercontent.com/SelmiAbderrahim/rankme.fast/master/README.md
[27] https://raw.githubusercontent.com/SelmiAbderrahim/rankme.fast/master/server/src/modules/competitors/traffic-snapshots.schema.ts
[28] https://api.github.com/repos/SEOpen/seopen
[29] https://raw.githubusercontent.com/SEOpen/seopen/main/README.md
[30] https://api.github.com/repos/testedmedia/seo-command-center
[31] https://raw.githubusercontent.com/testedmedia/seo-command-center/main/README.md
[32] https://raw.githubusercontent.com/testedmedia/seo-command-center/main/tracker/competitor_gap.py
[33] https://api.github.com/repos/towfiqi/serpbear
[34] https://raw.githubusercontent.com/towfiqi/serpbear/main/README.md
[35] https://api.github.com/repos/IamRamgarhia/All-In-One-Free-SEO-Tool
[36] https://raw.githubusercontent.com/IamRamgarhia/All-In-One-Free-SEO-Tool/main/README.md
[37] https://raw.githubusercontent.com/IamRamgarhia/All-In-One-Free-SEO-Tool/main/src/lib/search-volume.ts
[38] https://raw.githubusercontent.com/IamRamgarhia/All-In-One-Free-SEO-Tool/main/src/app/content-gap/actions.ts
[39] https://api.github.com/repos/fenjo26/OpenGSC
[40] https://raw.githubusercontent.com/fenjo26/OpenGSC/main/README.md
[41] https://api.github.com/repos/nodemaven/serpmaven
[42] https://raw.githubusercontent.com/nodemaven/serpmaven/main/README.md
[43] https://api.github.com/repos/databluedev/searchmirror
[44] https://raw.githubusercontent.com/databluedev/searchmirror/main/README.md
[45] https://api.github.com/repos/IncomeStreamSurfer/seo-keyword-gap-finder
[46] https://raw.githubusercontent.com/IncomeStreamSurfer/seo-keyword-gap-finder/main/README.md
[47] https://api.github.com/repos/Albert-Weasker/niubigeo
[48] https://raw.githubusercontent.com/Albert-Weasker/niubigeo/main/README.md
[49] https://api.github.com/repos/serphacker/serposcope
[50] https://www.advancedwebranking.com/seo/organic-ctr
[51] https://www.advancedwebranking.com/api/docs/rest/reference/organic-ctr-per-position-from-the-awr-ctr-study
[52] https://www.advancedwebranking.com/free-seo-tools/google-organic-ctr
[53] https://www.sistrix.com/blog/why-almost-everything-you-knew-about-google-ctr-is-no-longer-valid/
[54] https://sparktoro.com/blog/in-2026-less-than-one-third-of-google-searches-still-send-a-click/
[55] https://ahrefs.com/blog/traffic-estimations-accuracy
[56] https://stanislav-peev.com/research/seo-tool-traffic-estimates-accuracy
[57] https://developers.google.com/search/apis/trends
[58] https://policies.google.com/terms
[59] https://www.gstatic.com/policies/terms/pdf/20260730/4te5pybt/google_terms_of_service_en_us.pdf
[60] https://support.google.com/adspolicy/answer/6169371
[63] https://developers.google.com/custom-search/v1/overview
[64] https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement
[66] https://learn.microsoft.com/en-us/dotnet/api/microsoft.bing.webmaster.api.interfaces.iwebmasterapi.getkeywordstats
[67] https://learn.microsoft.com/en-us/bingwebmaster/getting-access
[68] https://api-dashboard.search.brave.com/documentation/pricing
[69] https://mojeek.com/services/search/web-search-api
[70] https://commoncrawl.org/terms-of-use
[71] https://commoncrawl.org/get-started
[72] https://commoncrawl.org/blog/the-columnar-index-is-now-the-url-index
[73] https://commoncrawl.org/blog/web-archiving-file-formats-explained
[74] https://index.commoncrawl.org/collinfo.json
[75] https://developer.chrome.com/docs/crux/api
[76] https://developer.chrome.com/blog/crux-rank-magnitude
[77] https://groups.google.com/a/chromium.org/g/chrome-ux-report/c/15oN67xWx5U
[78] https://tranco-list.eu/
[79] https://developers.cloudflare.com/radar/
[80] https://httparchive.org/faq
[81] https://dumps.wikimedia.org/other/pageviews/readme.html
[82] https://developer.wikimedia.org/use-content/bot-traffic
