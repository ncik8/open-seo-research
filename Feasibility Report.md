# Can we build an open-source SEMrush-style app?

**Date:** 19 December 2026 · **Scope asked:** competitor traffic + keyword-gap analysis · **Deployment:** public SaaS you charge for · **Data budget:** free only

---

## The verdict

**Yes — but not the version you asked for.** The build is very doable (~9–14.5 weeks solo). The problem is not engineering, it is that your two answers collide:

> **"Free data only" + "paid public SaaS" cannot ship competitor traffic AND keyword gap.**

Every free source that provides those two features is either contractually non-commercial, or legally unusable in a paid product. That is not a scraping-reluctance opinion — it is what the vendors' own terms pages say, quoted below.

---

## 1. The licence blockers (verified against primary sources)

| Source | What it gives | Commercial use in a paid product | The clause |
|---|---|---|---|
| **Google Ads API** (keyword volume) | Real Google search volume | **NO** | "Scraping Google Search or purchasing scraped data" is a prohibited use; approved use is scoped to tools that "help facilitate the creation and management of Google Ads campaigns". Using `KeywordPlanIdeaService` also drags you into full RMF with non-compliance fees of **$1,000–$25,000 per billing period**. |
| **Google APIs ToS** (Trends, Custom Search, GSC) | Everything Google | **NO** for a stored, resold dataset | "Scrape, build databases, or otherwise create permanent copies of such content… sell, lease, lend, convey, distribute, publicly display, or sublicense to any third party." |
| **Cloudflare Radar API** | Domain rankings | **NO** | "Data available via Radar API endpoints or direct download… is made available under the **CC BY-NC 4.0** license." (Charts are CC BY 4.0 — API data is not.) |
| **Tranco** default list | Top-1M ranking | **NO** | No licence stated for the combined list, and it blends in Cloudflare Radar, inheriting the NC clause. |
| **Microsoft Advertising API** | Bing volume, self-service token | **NO** for redistribution | "Redistribute or resell, or sublicense access to… any data obtained using the Microsoft APIs." |
| **Brave Search API** | Live SERPs | **NO** for storage | "store, cache, or create a database of Search Results… other than transient storage". No free tier either ($5/1,000). |
| **Google SERP scraping** | Live Google rankings | **NO** | Google ToS bans automated access against robots.txt; `google.com/robots.txt` says `Disallow: /search`. |
| **CrUX** | Popularity | **YES** (CC BY 4.0) | But only coarse bands — top 1k / 5k / 10k / 50k / 100k / 500k / 1M. Not traffic. |
| **Majestic Million** | Link-authority ranking | **YES** (CC BY 3.0) | One download per 24h; ranked by referring subnets, not visits. |
| **Common Crawl** | Crawl archives + web graphs | **YES, with conditions** | No commercial ban, but the ToU "strongly recommends that you obtain the advice of legal counsel before making any use, including commercial use". Ship derived aggregates, never republished page text. |
| **Mojeek Search API** | Live SERPs | **YES commercially** | "You may use Data for commercial purposes, such as subscription services… without attribution." **But storage rights require a paid plan** — so it breaks free-only. |

### On the Google v. SerpApi case
Google voluntarily dismissed its lawsuit against SerpApi on **17 December 2026, without prejudice**. Nothing was decided on the merits — the two earlier dismissals were pleading-stage DMCA §1201 failures (Google could not allege copyrighted content in the scraped results). **Do not read this as permission to scrape.** Google's ToS ban and `Disallow: /search` are untouched, and Google can refile.

### Free live-SERP routes are all dead or blocked
- **Google Custom Search JSON API** — closed to new customers, **discontinued 1 January 2027**.
- **Bing Search APIs** — retired 11 August 2025.
- **DuckDuckGo, public SearXNG** — terms prohibit display inside another service / reselling.
- **Self-scraping** — costs ~$18–63/month in residential proxies for 3,000 SERPs/day (HTML only), ~$450–630/month with a headless browser, plus ToS risk.

---

## 2. What already exists (verified via GitHub API, 19 Dec 2026)

| Project | Licence | Stars | Data | Keyword gap? | Traffic? |
|---|---|---|---|---|---|
| [every-app/open-seo](https://github.com/every-app/open-seo) | MIT | **30,922** | **Paid** DataForSEO | No | Yes (DataForSEO's) |
| [towfiqi/serpbear](https://github.com/towfiqi/serpbear) | MIT | 2,219 | Scrapers/proxies | No | No |
| [SelmiAbderrahim/rankme.fast](https://github.com/SelmiAbderrahim/rankme.fast) | **AGPL-3.0** | 1,104 | Paid vendor keys | Partial | Yes |
| [SEOpen/seopen](https://github.com/SEOpen/seopen) | **AGPL-3.0** | 3 | Paid DataForSEO | Yes | Yes |
| [upgrade-ventures/upgradeseo](https://github.com/upgrade-ventures/upgradeseo) | MIT | 6 | **Free only** | No | No |
| [testedmedia/seo-command-center](https://github.com/testedmedia/seo-command-center) | MIT | 32 | Paid DataForSEO (~$4/mo) | Yes | Yes |

**The load-bearing finding: no verified project does competitor keyword-gap or traffic estimation on free data alone.** Everyone shipping a real gap report buys the competitor side from DataForSEO. The two genuinely free-data projects stop short *on purpose* — UpgradeSEO's own docs list "competitor SERP occupants, third-party traffic estimates" under **"What no free source provides"**.

---

## 3. Traffic estimation accuracy (why you must never present it as measurement)

The standard model is `traffic = Σ volume × CTR(position)`. Two published benchmarks:

- **Ahrefs (2022, 1,635 sites):** median deviation from Search Console of **49.52%** for Ahrefs and **68.36%** for Semrush; correlation 0.76 / 0.74. Ahrefs notes some sites are off by less than 5% and others by more than 1,000%.
- **Peev (Nov 2026, 15 sites, 101,141 real clicks):** median estimate was **35% of real clicks**; the tool overestimated known keywords 2.4× and missed 81% of clicks.

Ranking sites against each other holds; absolute numbers do not. Also note the SERP landscape has shifted: AI Overviews appeared on 43% of sampled desktop SERPs, cutting position-1 CTR from 20.02% to 9.69%.

---

## 4. Recommendations (best first)

### 1. Build a **first-party SEO platform** — free data, legally clean, genuinely useful *(recommended)*
Reposition away from "competitor traffic estimates" toward what free data does well:
- **Customer's own Google Search Console + Bing Webmaster** — real, exact, free, zero legal risk, own sites only.
- **Common Crawl** for competitor *content* footprint (which topics they target, not where they rank).
- **CrUX + Majestic Million + your own Common Crawl PageRank** for authority signals.
- **Autocomplete expansion** for keyword ideas (no volume).

Fork **open-seo** (MIT, 30.9k stars, actively maintained) or **upgradeseo** (MIT, already free-data-shaped — but dormant since Aug 2026, so expect to own the code). Do **not** fork an AGPL project if you want a proprietary SaaS.

Ship it as "your SEO data, honestly labelled" — the accuracy literature above is your marketing, not your liability.

### 2. Same product, with **Mojeek Business** for live SERPs
Mojeek is the **only** live-SERP vendor whose terms clearly permit commercial use and indefinite storage. It is Mojeek's index, not Google's — so keyword-gap would be "who ranks in Mojeek", which is a weaker but honest claim. Cost: £3 per 1,000 requests with storage rights. This breaks free-only, but it is the cheapest *lawful* path to a real gap report.

### 3. Paid data from day one (DataForSEO), open-source the app
This is what every successful project actually does. DataForSEO's SERP API is cheap enough that `seo-command-center` advertises ~$4/month against $139/month for SEMrush. You keep the code open source and charge for hosting. Real competitor data, no legal exposure.

### 4. Self-host only, never charge *(fallback)*
Free data works fine for a private tool you run yourself. Non-commercial licences (Cloudflare Radar, Tranco default) become legal because nothing is sold. But this abandons the SaaS goal entirely.

---

## Bottom line

You **can** build an open-source SEMrush-style app — the codebase largely exists (open-seo, MIT, 30.9k stars). What you cannot do is make the *competitor traffic + keyword gap* features free, lawful, and paid all at once. Pick two: free and lawful (recommendation 1), or lawful and paid with real competitor data (recommendation 3).

---

## Sources

Primary sources opened and verified (full 33-row licence audit with verbatim quotes: `~/.hermes/profiles/research/cache/scratch/licence-audit.md`):

- Google Ads Developer Policies — https://support.google.com/adspolicy/answer/6169371
- Google Ads API access levels — https://developers.google.com/google-ads/api/docs/api-policy/access-levels
- Google APIs Terms of Service — https://developers.google.com/terms
- Cloudflare Radar licensing — https://radar.cloudflare.com/about
- Tranco — https://tranco-list.eu/
- Common Crawl ToU — https://commoncrawl.org/terms-of-use
- Microsoft APIs Terms of Use — https://learn.microsoft.com/en-us/legal/microsoft-apis/terms-of-use
- Brave Search API ToS — https://api-dashboard.search.brave.com/terms-of-service
- Mojeek API terms — https://mojeek.com/about/legal/api-terms.html
- Google Custom Search JSON API — https://developers.google.com/custom-search/v1/overview
- CrUX methodology — https://developer.chrome.com/docs/crux/methodology
- Majestic Million — https://majestic.com/reports/majestic-million
- Google v. SerpApi dismissal (Docket 66) — https://storage.courtlistener.com/recap/gov.uscourts.cand.461513/gov.uscourts.cand.461513.66.0.pdf
- Ahrefs traffic accuracy study — https://ahrefs.com/blog/traffic-estimations-accuracy/
- Peev traffic accuracy study — https://stanislav-peev.com/research/seo-tool-traffic-estimates-accuracy/
- UpgradeSEO data sources — https://github.com/upgrade-ventures/upgradeseo/blob/main/docs/DATA_SOURCES.md

Supporting research files (not part of this report):
`~/.hermes/profiles/research/cache/scratch/` — `licence-audit.md`, `landscape-and-design.md`, `serp-and-keyword-sourcing.md`
