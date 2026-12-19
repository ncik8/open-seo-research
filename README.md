# Open-source SEMrush-style SEO tool — feasibility research

**Question:** can we build an open-source, SEMrush-style app that estimates competitor traffic and finds keyword gaps, using only free data?

**Answer:** the *app* is very buildable (~9–14.5 weeks solo). The *data model* is not — free sources cannot lawfully power those two features in a paid product.

This repo holds the research so others can challenge, correct and extend it. **Every claim is tied to a primary source** (terms pages, court dockets, vendor pricing) with a verbatim quote. If you find a source that contradicts a finding here, please open an issue — that is the most valuable contribution possible.

---

## The core finding

**"Free data only" + "paid public SaaS" cannot ship competitor traffic *and* keyword gap.**

| Source | Gives you | Paid product? | The clause |
|---|---|---|---|
| Google Ads API | Real Google search volume | **NO** | "Scraping Google Search or purchasing scraped data" is prohibited; approved use is scoped to tools that "help facilitate the creation and management of Google Ads campaigns" |
| Google APIs ToS | Trends, Custom Search, GSC | **NO** (stored/resold dataset) | "Scrape, build databases, or otherwise create permanent copies of such content… sell, lease, lend, convey, distribute… to any third party" |
| Cloudflare Radar API | Domain rankings | **NO** | API data is **CC BY-NC 4.0** (charts are CC BY 4.0 — API data is not) |
| Tranco (default list) | Top-1M ranking | **NO** | No licence stated; blends in Cloudflare Radar, inheriting the NC clause |
| Microsoft Advertising API | Bing volume | **NO** (redistribution) | "Redistribute or resell, or sublicense access to… any data obtained using the Microsoft APIs" |
| Brave Search API | Live SERPs | **NO** (storage) | "store, cache, or create a database of Search Results… other than transient storage" |
| Google SERP scraping | Live Google rankings | **NO** | ToS bans automated access; `robots.txt` says `Disallow: /search` |
| **CrUX** | Popularity | **YES** (CC BY 4.0) | But only coarse bands — top 1k / 5k / 10k / 50k / 100k / 500k / 1M. Not traffic. |
| **Majestic Million** | Link authority | **YES** (CC BY 3.0) | One download per 24h; ranked by referring subnets, not visits |
| **Common Crawl** | Crawl archives + web graphs | **YES, with conditions** | No commercial ban, but the ToU "strongly recommends that you obtain the advice of legal counsel before making any use, including commercial use". Ship derived aggregates, never republished page text. |
| **Mojeek Search API** | Live SERPs | **YES commercially** | "You may use Data for commercial purposes, such as subscription services… without attribution" — but **storage rights require a paid plan**, so it breaks free-only |

### On Google v. SerpApi
Google voluntarily dismissed its suit against SerpApi on **17 December 2026, without prejudice**. Nothing was decided on the merits — the earlier dismissals were pleading-stage DMCA §1201 failures (Google could not allege copyrighted content in the scraped results). **This is not permission to scrape.** Google's ToS ban and `Disallow: /search` are untouched, and Google can refile.

### Free live-SERP routes are dead or blocked
- **Google Custom Search JSON API** — closed to new customers, **discontinued 1 January 2027**
- **Bing Search APIs** — retired 11 August 2025
- **DuckDuckGo / public SearXNG** — terms prohibit display inside another service or reselling
- **Self-scraping** — ~$18–63/month in residential proxies for 3,000 SERPs/day (HTML only), ~$450–630/month with a headless browser, plus ToS risk

---

## What already exists

| Project | Licence | Stars | Data | Keyword gap? | Traffic? |
|---|---|---|---|---|---|
| [every-app/open-seo](https://github.com/every-app/open-seo) | MIT | 30,922 | **Paid** DataForSEO | No | Yes (DataForSEO's) |
| [towfiqi/serpbear](https://github.com/towfiqi/serpbear) | MIT | 2,219 | Scrapers/proxies | No | No |
| [SelmiAbderrahim/rankme.fast](https://github.com/SelmiAbderrahim/rankme.fast) | **AGPL-3.0** | 1,104 | Paid vendor keys | Partial | Yes |
| [SEOpen/seopen](https://github.com/SEOpen/seopen) | **AGPL-3.0** | 3 | Paid DataForSEO | Yes | Yes |
| [upgrade-ventures/upgradeseo](https://github.com/upgrade-ventures/upgradeseo) | MIT | 6 | **Free only** | No | No |
| [testedmedia/seo-command-center](https://github.com/testedmedia/seo-command-center) | MIT | 32 | Paid DataForSEO (~$4/mo) | Yes | Yes |

**No verified project does competitor keyword-gap or traffic estimation on free data alone.** Everyone shipping a real gap report buys the competitor side from DataForSEO. The two genuinely free-data projects stop short *on purpose* — UpgradeSEO's own docs list "competitor SERP occupants, third-party traffic estimates" under **"What no free source provides"**.

---

## Why traffic estimates must never be sold as measurements

The standard model is `traffic = Σ volume × CTR(position)`. Published benchmarks:

- **Ahrefs (2022, 1,635 sites):** median deviation from Search Console of **49.52%** (Ahrefs) and **68.36%** (Semrush); correlation 0.76 / 0.74. Some sites off by <5%, others by >1,000%.
- **Peev (Nov 2026, 15 sites, 101,141 real clicks):** median estimate was **35% of real clicks**; overestimated known keywords 2.4× and missed 81% of clicks.

Ranking sites against each other holds. Absolute numbers do not. Also note AI Overviews now appear on ~43% of desktop SERPs, cutting position-1 CTR from 20.02% to 9.69%.

---

## Recommendations

1. **Build a first-party SEO platform** *(recommended)* — customer's own Search Console + Bing Webmaster (free, exact, legally clean), Common Crawl for competitor *content* footprint, CrUX + Majestic Million for authority. Fork open-seo (MIT) or upgradeseo (MIT, dormant since Aug 2026 — expect to own the code). Avoid AGPL projects if you want a proprietary SaaS. ~9 weeks to shippable.
2. **Add Mojeek Business** for live SERPs — the only vendor whose terms clearly permit commercial use and storage, £3/1,000. Breaks free-only, but it is the cheapest *lawful* gap report.
3. **DataForSEO from day one, open-source the app** — what every successful project does; ~$4/mo vs $139/mo for SEMrush.
4. **Self-host only, never charge** — non-commercial licences become legal, but you lose the SaaS goal.

---

## Repo contents

| Path | What it is |
|---|---|
| [`Feasibility Report.md`](Feasibility%20Report.md) | The 5-minute read: verdict, blockers, recommendations |
| [`research/licence-audit.md`](research/licence-audit.md) | 33-row licence audit — every source with URL, verbatim clause, verdict, constraints, workaround |
| [`research/landscape-and-design.md`](research/landscape-and-design.md) | Existing projects + a concrete free-data design, traffic model, v1 architecture, build estimate |
| [`research/serp-and-keyword-sourcing.md`](research/serp-and-keyword-sourcing.md) | Live-SERP and keyword-discovery sourcing: quotas, prices, legal status |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most valuable contributions, in order:

1. **A primary source that contradicts a finding here** — a licence clause we misread, a quota that changed, a term we missed.
2. **A free + commercially-licensed source we overlooked** for search volume, live SERPs, or competitor rankings.
3. **A legal development** — especially anything that changes the SERP-scraping risk picture.
4. **Corrections to the accuracy figures** or newer traffic-estimation studies.

Please cite a URL you actually opened, and quote the exact clause. No source, no claim.

---

## Disclaimer

This is research, not legal advice. Several findings turn on contract interpretation; consult a lawyer before building a commercial product on any of it.

## Licence

MIT — see [LICENSE](LICENSE).
