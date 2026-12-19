# Free / legally-usable SERP data + keyword discovery for a paid SEO SaaS

**Research date:** 19 December 2026. Every claim below carries a `[n]` citation to a URL that was actually opened during this research. Claims that could not be opened are marked **UNVERIFIED**. This is research, not legal advice.

---

## Executive summary (read this first)

1. **There is no free, legal source of live *Google-ranked* SERP positions.** Every free-tier path is either a different index (Brave, Mojeek, DDG, self-hosted SearXNG), a tiny trial grant on a Google-scraping reseller (50–2,500 searches once), or explicitly closed (Google Custom Search JSON API shuts down 1 Jan 2027; Bing Search APIs retired 11 Aug 2025).
2. **Google Ads API `KeywordPlanIdeaService` is the only free source of real Google search volume at scale — but its own policy forbids exactly the business you are describing.** The Google Ads Developer Policies list "Scraping Google Search or purchasing scraped data" as a prohibited use and separately prohibit a "programmatic proxy … that solely replicates, wraps, or re-exposes Google Ads programmatic capabilities." A paid public SEO SaaS serving volume data to end users is a wrapper. See §1.1.
3. **Google Trends API is still a closed alpha as of December 2026** and returns scaled interest, not absolute volume. See §1.3.
4. **Google v. SerpApi ended on 17 Dec 2026 by voluntary dismissal without prejudice.** Nothing was decided on the merits. The two judicial dismissals were DMCA-specific and narrow. See §4.
5. **The cleanest free SERP path with real storage rights is Mojeek** (Business plan, £3/1,000, own index, explicit commercial + indefinite-retention rights). **Brave is cheaper but its ToS forbids storing or caching results at all**, which disqualifies it for rank tracking. See §3.
6. **Keyword *discovery* at scale is genuinely free and works today** — Google/Bing/DDG/Brave/YouTube autocomplete all answered unauthenticated requests from this machine on 19 Dec 2026. The legal risk is ToS, not technical. See §2.

---

## 1. Free keyword-volume sources and their real limits

### 1.1 Google Ads API `KeywordPlanIdeaService` — best free volume data, worst policy fit

**Access model changed in 2026.** Developer tokens were **sunset on 9 September 2026**. Access levels now belong to the Google Cloud project behind your OAuth credentials; sending a developer token header is optional and ignored.[5] Access levels are Test → Explorer → Basic → Standard.[6]

| Access level | Accounts reachable | Daily operations | How obtained |
|---|---|---|---|
| Test | Test accounts only | 15,000/day | Automatic on enabling the Google Ads API in a Cloud project[6] |
| Explorer | Test + production | 2,880/day production; 15,000/day test | Apply in Cloud Console; "automated review and approval in most cases"[6] |
| Basic | Test + production | 15,000/day | Requires **brand verification** first[6] |
| Standard | Test + production | Unlimited | Application review, ~10 business days typical[6] |

**The catch that decides the whole question:** the Explorer access level — the only one you get with a frictionless application — explicitly restricts the entire "Planning" family, and `KeywordPlanIdeaService` is on that list.[6] The page states Explorer restricts access to "Planning … `KeywordPlanService`, `KeywordPlanIdeaService`, `KeywordPlanCampaignService`, … `AudienceInsightsService`, `ReachPlanService`".[6] So to get keyword volume you must hold **Basic** (brand verification) or **Standard**.

**Does a test account work?** No, not for real data. Test accounts appear as cancelled, have no billing, serve no ads,[11] and Google routes you to a test account *specifically* when you need "features restricted under Explorer access (such as … keyword planning …)".[11] A production account is required.

**Per-call limits (v26, from the proto and the reference docs):**
- `GenerateKeywordIdeas` seed: `keyword_seed` takes **1 to 20 keywords**; `keyword_and_url_seed` takes a URL plus 1–20 keywords; `url_seed` a single page; `site_seed` a domain "returning up to **250,000 ideas**".[9][10]
- `page_size` — "A maximum of **10,000** results may be returned, if the page_size exceeds this, it is ignored … The server may decide to further limit the number of returned resources."[10]
- `GenerateKeywordHistoricalMetrics` — "A maximum of **10,000 keywords** can be used" per request.[10]
- Rate limit: "Limited to **1 request per second per CID**" for `GenerateKeywordIdeas`, `GenerateKeywordHistoricalMetrics` and `GenerateKeywordForecastMetrics`, enforced as `RESOURCE_EXHAUSTED`.[7] The Planning Service row in the quota table also shows "1 QPS".[7]
- Paginated follow-up requests do **not** count against the daily operation quota, as long as the page token is valid.[7]
- `geo_target_constants[]` is capped at 10 location resource names.[9]

**Cost: zero.** "The Google Ads API is free to use; there are no charges for using the Google Ads API at Explorer access, Basic access, or Standard access levels." The only money risk is non-compliance fees: Standard-access projects subject to Required Minimum Functionality can be billed non-compliance fees after an audit.[8]

**The policy problem — read the actual text.** Google Ads Developer Policies, "Appropriate Access to and Use of the Google Ads Developer Services":[20]

> **Approved use cases** for access to Google Ads Developer Services include:
> - Creating or managing your Google Ads campaigns
> - Enhancing the Google Ads campaign creation, management, or reporting experience
> - Reporting and monitoring services for the benefit of users that improve the Google Ads campaign or management experience
>
> **The Google Ads Developer Services are not allowed for certain use cases.** These include, but are not limited to:
> - Scraping Google User Data in violation of our Google Ads policies, the Google APIs Terms of Service, and Google Ads Terms and Conditions.
> - **Scraping Google Search or purchasing scraped data.**
> - Providing Developer Services access to downstream parties through a programmatic proxy in violation of the Programmatic use provision of this policy.[20]

And the "Programmatic use" section of the same policy:[20]

> Google prohibits third-party hosted interface, secondary API, wrapper service, or MCP server, proxy endpoint, or any similar service that solely replicates, wraps, or re-exposes Google Ads programmatic capabilities as an intermediate layer (a "programmatic proxy"). Any use of Google Ads by agencies or end-advertiser clients requires them to use their own Google Cloud Platform account and Google Ads access in order to ensure Google Ads API access is associated with the individual end-advertiser or agency.

A paid public SEO SaaS that pools keyword volume from one Google Cloud project and serves it to many independent customers is squarely the described pattern. Two corroborating details:
- When a developer asked the Google Ads API forum in March 2025 whether a "keyword planner tool which will be publicly accessible to the users via paid subscriptions" could use `KeywordPlanIdeaService`, the Google Ads API Forum Advisor **did not answer the question** — it restated the feature docs and said using the service "does not require a paid subscription."[22] That is a non-answer, not permission.
- The API Agreement reserves Google's right to set quota "based on, among other things, the Google Ads spend history of the accounts under your management", requires a live demo account within 7 days of request, and allows access downgrade or termination for policy violations.[21]

**Practical read:** legitimate if your product is a *Google Ads management/reporting tool* where each customer connects their own Ads account. Not legitimate as a standalone keyword-volume data product.

### 1.2 Microsoft Advertising API (Ad Insight) — self-service token, real volume, different index

- **Developer token is self-service.** "Any Microsoft Advertising user with a developer token can begin using the Bing Ads API." Sign in with Super Admin credentials to the Microsoft Advertising Developer Portal, pick the user, click **Request Token**.[14] The portal moved to `ads.microsoft.com/cc/Settings/DevSettings` (old page deprecated 31 May 2025).[14]
- **Sandbox token is public:** `BBD37VB98` works for every sandbox customer.[14][16] Sandbox Ad Insight "supports a limited set of keywords for testing" and Google/Microsoft explicitly warn "You should not use the test data to infer or expect similar estimates for your keywords in production."[16]
- **What you get:** `GetKeywordIdeas` returns keyword ideas with historical statistics — "monthly searches, competition, average CPC, and ad impression share".[13] Unlike the Google Ads UI, "each KeywordIdea includes a list of monthly search counts" rather than only a 12-month average.[15]
- **Data freshness lag:** "It can take up to 72 hours for the previous calendar month's data to be available."[13]
- **Required parameters:** Language, Location and Network search parameters are mandatory; at least one of Category, Query or URL.[13]
- **Volume is Bing's, not Google's.** This is a genuinely different search index, so absolute numbers are not comparable to Google Keyword Planner.
- **Throttling is not published as a number.** Microsoft documents only that "For the Ad Insight service, throttling limits the number of calls to the API that any one user can make in a minute's time" and that exceeding it returns error 117 `CallRateExceeded`.[14] **UNVERIFIED:** no per-operation calls-per-minute figure was found on a Microsoft page during this research.
- **Commercial-use / redistribution terms: UNVERIFIED.** I could not locate a Microsoft Advertising API-specific developer agreement that states whether keyword metrics may be stored and resold. The general Microsoft Terms of Use says "Unless otherwise specified, the Services are for your personal and non-commercial use,"[14] but that page governs `microsoft.com` web content, not the Advertising API. Treat redistribution rights as unconfirmed and get written confirmation before shipping.

### 1.3 Google Trends API — still a closed alpha, and it is not volume

- Announced 24 July 2025 as an alpha: "The API will be available only to a very limited number of testers," with access opening "on a rolling basis to a limited number of developers."[18]
- The alpha page as read on 19 Dec 2026 still reads "We're now accepting applications for alpha testers" and says Google is "prioritizing developers that know what they want to do, that can start doing it soon, and that are willing to provide feedback."[17] A December 2026 independent check confirms "on December 3, 2026 it is still an alpha for a limited number of accepted testers. Its reference docs are visible only to them, and no quota or price is public."[19]
- **Absolute vs scaled — this is the key limitation.** Google's own announcement: "On the Trends website, the results are scaled from 0 to 100 every time you request data. The API uses a different method for scaling which is consistent across requests… However, while the API returns consistently scaled data, **the numbers don't reflect absolute numbers, they reflect search interest**."[18]
- Coverage: rolling 1,800 days (~5 years), daily/weekly/monthly/yearly aggregations, up to 2 days ago, ISO 3166-2 region and sub-region breakdowns.[18]
- **Practical consequence:** Trends cannot give you search volume. It can only give relative trend shape. You would still need a volume anchor from somewhere else.
- The website is not an alternative: `trends.google.com/robots.txt` disallows `/explore?` and `/trends/explore?` for all user agents (verified by direct fetch, 19 Dec 2026), and Google's ToS bars "using automated means to access content from any of our services in violation of the machine-readable instructions on our web pages (for example, robots.txt files…)."[48]

### 1.4 Google Keyword Planner UI scraping — high ToS risk, and the policy now names it

- The Google Ads Developer Policies explicitly list "**Scraping Google Search or purchasing scraped data**" as a prohibited use case for Google Ads Developer Services, and add: "If you intend to publish a report that includes search data obtained from legitimate non-Google sources, your report must disclose the source of the data and your specific data collection methodologies."[20]
- Google Ads UI scraping is doubly exposed: it is automated access to a Google Ads surface (governed by the Google Ads Terms and Conditions the account holder accepted) and it circumvents the same product the policy protects.
- **Recommendation: do not do this.** It also burns the Ads account you would need for the legitimate API path.

### 1.5 Open keyword + volume datasets — provenance audit

Most "free keyword datasets" fail on provenance, not licence. The licence a uploader picks does not cure the fact that they had no right to redistribute the underlying data.

| Dataset | Stated licence | Provenance | Clean for commercial redistribution? |
|---|---|---|---|
| **MS MARCO / ORCAS** (Microsoft) | None granted | Bing-derived query-document pairs | **No.** "intended for **non-commercial research purposes only** … without extending any license or other intellectual property rights"[44] |
| **AOL 500k User Session Collection** (2006) | None | AOL query logs, ~20M queries, 657,426 users | **No.** README: "distributed for **NON-COMMERCIAL RESEARCH USE ONLY**. Any application of this collection for commercial purposes is STRICTLY PROHIBITED." Also contains unfiltered sexually explicit queries and real-user data.[45] |
| **"Google Keywords" 38M dataset** (GitHub/Kaggle) | Data CC BY 4.0, code MIT[46] | **Ubersuggest 2018 + DataForSEO** for 88% Brazil rows; DataForSEO for US/ES/AR[46] | **No.** A third-party uploader cannot grant CC BY over Ubersuggest's or DataForSEO's commercial data. Provenance is third-party scraped data, not the uploader's own. |
| **Wikipedia titles / Wikidata titles** | CC BY-SA 4.0 (+ GFDL)[43] | Wikimedia's own content | **Yes, with obligations.** Share-alike on redistributed text and attribution required. Titles alone are facts and generally not copyrightable, but a bulk title dump derived from Wikipedia should still carry attribution. |
| **Common Crawl anchor text / crawls** | Common Crawl ToU | ccBot crawl of the public web | **Conditional.** CC grants a limited licence to access and use, but the ToU states Crawled Content "may be subject to separate terms of use or terms of service from the owners of such Crawled Content"[42] and prohibits "collecting or harvesting any personally identifiable information … for use separately from the Crawled Content."[42] Anchor text is derived from other people's pages; treat it as a *discovery* signal, not as redistributable content. |
| **HuggingFace/Kaggle "keyword + volume" sets generally** | varies | usually Google KP, Semrush or Ahrefs scrapes | **Default to no.** If the dataset card does not name an original first-party source with a real licence, assume it is scraped and unlicensed. |

**Verdict for area 1:** the only genuinely clean, free, commercial-grade volume source is the Google Ads API — and it is clean only for a Google Ads tool, not for a keyword-data product. Microsoft Advertising is the second-best and needs a written answer on redistribution. Everything else is either closed, non-commercial, or provenance-dirty.

---

## 2. Free keyword DISCOVERY at scale without paid APIs

All five endpoints below were called live from this machine on **19 December 2026** with a plain browser User-Agent, no key, no cookie. All returned HTTP 200.

### 2.1 Autocomplete endpoints (verified working today)

| Endpoint | Request | Result on 19 Dec 2026 | Latency |
|---|---|---|---|
| Google | `suggestqueries.google.com/complete/search?client=firefox&hl=en&gl=us&q=…` | 10 suggestions per call | 68–169 ms over 10 calls |
| Google (YouTube) | same host, `client=firefox&ds=yt` | 10 YouTube suggestions | not separately timed |
| Google (YouTube JSONP) | `client=youtube&ds=yt` | returns `window.google.ac.h([...])` wrapper | — |
| Bing | `api.bing.com/osjson.aspx?query=…&language=en&cc=US` | ~20 suggestions per call | 282–379 ms over 5 calls |
| DuckDuckGo | `ac.duckduckgo.com/ac/?q=…&type=list` | 8 suggestions | not separately timed |
| Brave | `search.brave.com/api/suggest?q=…` | 8 suggestions | not separately timed |

Sample verified output for `best running shoes` (Google): `["best running shoes","best running shoes for men","best running shoes for women","best running shoes for flat feet","best running shoes 2026","best running shoes for plantar fasciitis","best running shoes for achilles tendonitis","best running shoes for wide feet","best running shoes for beginners","best running shoes for flat feet men"]`.

**Throughput:** the alphabet-expansion trick works — `coffee a`, `coffee b`, `coffee c`, `coffee d` each returned 10 distinct new phrases, so a 26-letter × depth-N sweep multiplies coverage cheaply. At ~100 ms per call and 10 results, a single thread yields roughly 100 keywords/second; 10 concurrent threads would give ~600k keywords/hour in theory. No rate limit was observed in these small tests. **UNVERIFIED:** I did not test sustained high-rate behaviour or IP blocking thresholds; expect throttling well before those numbers.

### 2.2 Terms-of-service risk per source

- **Google autocomplete — highest risk of the group.** Google published an explicit statement in 2015: "For years, a number of developers have integrated the results of autocomplete within their own services using a non-official, non-published API that also had no restrictions on it… In the interest of maintaining the integrity of autocomplete as part of Search, we will be **restricting unauthorized access to the unpublished autocomplete API as of August 10th, 2015**." Google directed developers to Custom Search Engine instead.[41] The endpoint still answers in 2026, but it is an endpoint Google has publicly declared unauthorized.
- **Bing autosuggest (`api.bing.com/osjson.aspx`) — same class of problem.** The Bing Search APIs that this endpoint belonged to were retired 11 August 2025.[30] The autosuggest endpoint is undocumented and was not part of the retired commercial product. **UNVERIFIED:** no Microsoft page found that states the current status or permitted use of `osjson.aspx`.
- **DuckDuckGo — moderate.** DDG's Acceptable Use Policy forbids "Sell or resell any portion of the services" and "Frame, inline link, or similarly display any portion of the services within another service", and the ToS allows suspension "at any time if you violate these Terms".[32][33] Notably, `duckduckgo.com/robots.txt` disallows `/lite` and `/html`, while `html.duckduckgo.com` serves its own robots.txt with `Allow: /` (verified by direct fetch, 19 Dec 2026) — a real distinction, but robots.txt is not a licence.
- **Brave — lowest, and it has a supported commercial product.** Brave sells an official Autosuggest API at **$5.00 per 10,000 requests** with **$5 free credit every month** and 100 requests/second capacity,[24] which at the free tier is effectively **10,000 free autosuggest calls per month**. But Brave's ToS forbids storing or caching Search Results (§3.1), so treat autosuggest output as ephemeral too.

### 2.3 People Also Ask and related searches

- Both are **SERP features**, not separate endpoints — they are only obtainable by fetching a Google results page. That puts them in the same legal bucket as SERP scraping (§4).
- **UNVERIFIED:** I did not open a Google page that states a specific policy for PAA or related searches as distinct from search results generally. The governing text is the general Google ToS automated-access clause[48] plus `google.com/robots.txt`, which disallows `/search` (verified by direct fetch, 19 Dec 2026).

### 2.4 Wikipedia titles

- **Clean.** Wikipedia text is co-licensed CC BY-SA 4.0 and GFDL; "Wikipedia content can be copied, modified, and redistributed if and only if the copied version is made available on the same terms to others and acknowledgment of the authors … is included."[43] Title dumps (`all-titles-in-ns0.gz`) are available per language edition.
- **Practical use:** entity/topic seed generation, not query discovery. Titles are noun phrases, not search queries, and carry no volume.
- **Obligation:** if you redistribute a derived title list, attribute Wikipedia and keep the derived list under CC BY-SA.

### 2.5 Common Crawl anchor text

- Common Crawl grants "a limited, non-assignable, non-transferable, non-sublicensable, non-exclusive, limited license to access and use the Service",[42] but explicitly warns that Crawled Content "may be subject to separate terms of use or terms of service from the owners of such Crawled Content."[42]
- **Practical use:** anchor text is the closest free analogue to a real query log — it is what humans typed when linking. Good for discovering phrasings you would never guess.
- **Risk:** anchor text is third-party expression extracted from third-party pages. Do not redistribute it as your own dataset; use it as an internal signal. Also barred: harvesting PII "for use separately from the Crawled Content."[42]
- Cost is compute, not licence: the CDXJ index is queryable at `index.commoncrawl.org`.

### 2.6 Public query logs

- **Effectively none are usable commercially.** MS MARCO is non-commercial research only.[44] The AOL 2006 log is "NON-COMMERCIAL RESEARCH USE ONLY … STRICTLY PROHIBITED" for commercial purposes and is real-user data with unfiltered explicit content.[45]
- **Recommendation:** do not build on public query logs. The provenance and privacy problems are worse than the discovery value.

### 2.7 Recommended free discovery stack

Combine, in this order: (a) Wikipedia titles as clean entity seeds → (b) expand each seed through Google/Bing/DDG autocomplete with alphabet and modifier sweeps → (c) enrich with Common Crawl anchor text as an internal signal → (d) get volume from the Google Ads API **only if your product is a Google Ads tool**, otherwise from Microsoft Advertising subject to a written redistribution answer.

---

## 3. Live SERP sources with real free quotas (late 2026)

### 3.1 The Google-ranked options are closing

| Source | Status on 19 Dec 2026 | Free quota | Beyond free | Commercial + caching allowed? | Index |
|---|---|---|---|---|---|
| **Google Custom Search JSON API** | **Closed to new customers; discontinued 1 Jan 2027**[28][29] | 100 queries/day (existing customers only)[28] | $5 per 1,000, max 10k/day[28] | Only for existing customers, until the cutoff | Google |
| **Bing Web Search API** | **Retired 11 Aug 2025** — "Any existing instances … will be decommissioned completely, and the product will no longer be available to be used or new customer signup"[30] | n/a | n/a | n/a | Bing |

Google's own note on the CSE page: "The Custom Search JSON API is closed to new customers… Existing Custom Search JSON API customers have until **January 1, 2027** to transition to an alternative solution."[29] Google points existing users to Vertex AI Search (up to 50 domains) or a contact form for full web search.[29] **So the only official Google-SERP API with a free tier is 13 days from shutdown and closed to new signups.**

### 3.2 Independent-index APIs (legal, but not Google-ranked)

**Brave Search API** — own index, "Zero dependencies on Google or Bing".[23]
- Free: **$5 in credits every month**, prepaid, no subscription.[24]
- Search: $5.00 per 1,000 requests → the free tier is effectively **1,000 searches/month**. Capacity 50 req/sec.[24]
- Answers: $4.00 per 1,000 queries + $5/M input tokens + $5/M output tokens; 2 req/sec.[24]
- Autosuggest / Spellcheck: $5.00 per 10,000 requests → **10,000 free/month**; 100 req/sec.[24]
- Pagination caps: `count` max 20 (default 20), `offset` max 9 — so **max 200 results per query**.[23]
- **Storage is prohibited.** ToS §3.2: customer shall not "(i) store, cache, or create a database of Search Results, in whole or in part, other than transient storage required for operation of Customer Applications"; "(xii) redistribute, resell, or sublicense the Search Results"; "(xiii) use the Search Results to create, evaluate, train, re-train, fine-tune, benchmark or otherwise improve artificial intelligence models"; and must not "retain Documentation or Search Results" after termination.[25] Last updated 1 Sep 2026.[25]
- **Verdict: unusable for rank tracking.** A rank tracker is, by definition, a database of search results over time. Brave's own marketing confirms the constraint: "Can I store results or use them to train models? Yes, **with a custom plan**. Contact sales."[23]

**Mojeek Search API** — own index, European infrastructure, no sub-processors.[26]
- Startup: **£2 per 1,000 requests**, 5 queries/sec, 100,000 queries/day, up to 10 results/request. **Caching limited to 1 hour.**[26]
- Business: **£3 per 1,000 requests**, 10 queries/sec, 400,000 queries/day, up to 40 results/request. **Includes storage rights permitting indefinite retention.**[26]
- Enterprise: custom, no daily limit, up to 100 results/request, ZDR available.[26]
- Free: "sign up to our Startup Plan and claim a free credit. **A bank card is required** to open an account however no automatic payments are processed."[26]
- **Terms are the best of any free-tier vendor.** Mojeek ToS §1.6 explicitly permits: use in "any application, including internet search experiences and artificial intelligence applications such as retrieval-augmented generation"; "You may reorder the ranking of search results"; "You may combine Data with search results from other sources"; "**You may use Data for commercial purposes, such as subscription services, and display it together with advertising from other parties, without attribution to Mojeek**"; "You may retain Data indefinitely only if you subscribe to a plan with storage rights."[27]
- Restrictions: do not compile/store Data without storage rights (Startup may cache only "temporarily, to serve the same user, for up to 1 hour"); "Do not present information that was not included in the Data as if it were part of the Data"; "**Do not use Data as part of any search index**"; Mojeek "grants no rights in the third-party content contained in or linked from the Data."[27]
- **Verdict: the only free-tier option in this report whose terms actually permit building a rank-tracking database** — but you must be on the Business plan (£3/1,000) to store, and the results are Mojeek's ranking, not Google's.

### 3.3 Scraping-based SERP APIs — free tiers are one-time and tiny

| Provider | Free allowance | Entry paid price | Notes |
|---|---|---|---|
| **Serper** | **2,500 free queries** on signup, no credit card — homepage states "Get 2,500 free queries"[59] (`serper.dev/pricing` returned 404 when fetched) | prepaid credit packs, 6-month validity | Google results in 1–2 s |
| **SerpApi** | **250 searches/month**, 50 throughput/hour, includes "U.S. Legal Shield" and ZeroTrace Mode[34] | Starter $25/mo for 1,000 searches; Production $150/mo for 15,000; Big Data $275/mo for 30,000; Searcher $725/mo for 100,000[34] | The defendant in Google v. SerpApi |
| **SearchApi** | **100 free searches once** on signup (per secondary sources; not on the pricing page) | Developer $40/mo for 10,000 ($4/1k); Production $100/mo for 35,000 ($3/1k); Scale $500/mo for 250,000 ($2/1k)[35] | "Legal Protection Guarantee … backed by up to $2M in coverage"[35] |
| **Zenserp** | **50 searches/month**, free forever, Google Search + all SERP types + AI Overview included[36] | Small $49.99/mo for 25,000 ($2.00/1k); Medium $149.99/mo for 100,000 ($1.50/1k); Enterprise $899/mo for 1,000,000 ($0.90/1k)[36] | Keyword volume + CPC only from Medium up[36] |
| **Scale SERP** | **125 free searches/month**, no credit card[37] | 1,000 searches $23/mo; 10,000 $66/mo; 50,000 $159/mo; 250,000 $479/mo (annual billing)[37] | — |
| **DataForSEO** | **$1 trial credit** for new accounts + free Sandbox with sample responses[38] | PAYG, **$50 minimum top-up**, balance never expires. SERP from $0.0006/SERP; Keywords Data from $0.0012/task; Labs $0.012/task + $0.00012/item[38] | Only vendor here with a real Google Ads keyword-volume endpoint |

**Critical caveat on all six:** these are Google-scraping businesses. Using them does not move your legal exposure to zero — it moves it to a vendor, some of whom (SerpApi, SearchApi) explicitly sell a legal shield. SearchApi's guarantee is explicit that it "does not cover your use of the data or unlawful activities."[35] Read those terms before relying on the shield.

### 3.4 DIY / self-hosted

- **SearXNG.** Supports `GET /search` and `POST /search` with a `format` parameter for JSON/CSV/RSS.[31] Two important caveats from the docs: "Requesting an unset format will return a 403 Forbidden error" and "**Be aware that many public instances have these formats disabled**."[31] Public instances are operated by third parties with no SLA, no commercial terms, and per-instance rate limiting.
- **Running your own SearXNG** makes *you* the scraper of Google/Bing, not a third party — it removes the vendor ToS problem but puts §4 and §5 risk directly on you.
- **DuckDuckGo.** No official free SERP API. The `api.duckduckgo.com` Instant Answer endpoint returned only the DDG homepage shell when fetched on 19 Dec 2026 — it is not a general web SERP API. The AUP forbids "Sell or resell any portion of the services."[33]
- **Startpage / Yahoo.** No free API found. **UNVERIFIED:** I could not open a Startpage terms-of-use page (the `/en/terms-of-use/` URL returned 404), and I found no current Yahoo search API with a free tier.

### 3.5 Adjacent search APIs (not Google-ranked, but legal and free-tiered)

| Provider | Free tier | Paid | Index |
|---|---|---|---|
| **Exa** | **$10 in credits every month** + one-time $10 onboarding bonus; 10 QPS[39] | Developer pay-as-you-go, 25 QPS; Growth 50 QPS[39] | Exa's own neural index |
| **Tavily** | **1,000 API credits/month, no credit card**; resets on the 1st of each month[40] | $0.008/credit PAYG; Project $30/mo for 4,000 credits[40] | Third-party blend |

These are legitimate and commercially usable, but they are optimised for RAG/agent retrieval, not for "what does Google rank at position 4 for this keyword." Do not treat them as rank-tracking sources.

### 3.6 The one genuinely free, Google-sourced, and legal rank signal

**Google Search Console API** — for your *customers' own verified properties* only.
- Search Analytics: 25,000 rows per request; quotas are 1,200 QPM per site, 1,200 QPM per user, and per project 40,000 QPM / 30,000,000 QPD.[47]
- URL Inspection: 2,000 QPD and 600 QPM per site; 15,000 QPM and 10,000,000 QPD per project.[47]
- Load quota is separate from QPS: short-term measured in 10-minute chunks, long-term in 1-day chunks; queries grouped or filtered by page *and* query string are the most expensive.[47]
- **This gives real Google positions and impressions, free, with no scraping and no ToS problem — but only for sites the customer has verified.** It is the highest-integrity data source in this entire report. A SaaS can require customers to connect GSC and get accurate ranking data for their own domains. It cannot tell you a competitor's positions.

---

## 4. Legal status of SERP scraping for a commercial product (Dec 2026)

### 4.1 Google LLC v. SerpApi, LLC — N.D. Cal. 4:25-cv-10826-YGR

**What happened, from the docket and the filing itself.**

| Date | Event |
|---|---|
| 19 Dec 2025 | Google sues SerpApi, alleging it bypassed Google's "SearchGuard" anti-scraping technology to collect and resell search results.[2][4] |
| 20 Feb 2026 | SerpApi moves to dismiss, arguing Google was using copyright law to restrict access to public search results.[2] |
| **20 Jul 2026** | **First dismissal.** Court grants SerpApi's motion to dismiss both DMCA anti-circumvention claims, with leave to amend.[2][4][12] |
| 9 Nov 2026 | **Second dismissal.** Court again grants SerpApi's motion, finding deficiencies in Google's amended allegations; Google gets another chance to amend.[2][3][4] |
| 10 Dec 2026 | Google files its **Second Amended Complaint** (Docket 65), adding Getty Images and Musixmatch as licensing partners and expanding copyrighted-content allegations.[1][2][3] |
| **17 Dec 2026** | **Google files a Rule 41(a)(1)(A)(i) Notice of Voluntary Dismissal (Docket 66), dismissing the entire action without prejudice.**[1] |

**The dismissal text, verbatim from Docket 66:** "Pursuant to Federal Rule of Civil Procedure 41(a)(1)(A)(i), Plaintiff Google LLC ('Google') hereby voluntarily dismisses this action, including all claims asserted in the Second Amended Complaint (Dkt. No. 65), without prejudice. Defendant SerpApi, LLC ('SerpApi') has not served an answer or a motion for summary judgment in this action. Google has not previously dismissed an action in any court based on or including the same claims against SerpApi."[1]

**Why Google dismissed.** Google gave no reason. The filing "gives no reason for the decision and no timetable for another attempt."[3] Search Engine Land: "The dismissal came just seven days after Google filed its second amended complaint. Google didn't explain its decision."[2] A Google spokesperson said only: "We remain committed to protecting our services and partners from unauthorized access. We are keeping our legal options open as other similar cases continue to move forward in this area."[4] SerpApi's CEO called it "an admission that the case never had merit."[2][4] **Treat any motive claim beyond the record as speculation** — as one report puts it, "The confirmed record versus speculation: … The report's guess that Google changed its mind is not a confirmed explanation. The setbacks and dates are confirmed; motive is not."[3]

**What the two dismissals actually held** (the July order, Docket 42):[12]
- The court **rejected SerpApi's standing argument** — the DMCA's protection "isn't limited only to copyright owners," so Google could sue even though it does not own its search results.[12]
- On the merits, the ruling turned on **whether SearchGuard protects a copyrighted work**. "For results lacking copyrighted content, SearchGuard cannot regulate access since there is no protected work involved. These claims were dismissed **without the opportunity to amend**, effectively ending them."[12]
- For results containing licensed Knowledge Panel images, "the court found that Google didn't demonstrate it used SearchGuard **with the authorization of the copyright owners**, as the law requires. These claims were dismissed but with permission to amend."[12]
- The second dismissal (9 Nov 2026) found deficiencies in the amended allegations and again gave Google leave to amend.[3][4]

**What "without prejudice" does and does not settle.** It **does not** bar Google from refiling the same claims — "Google has not necessarily given up its right to sue SerpApi again over the same claims."[4] It **does not** decide that scraping is lawful: "The order does not decide that automated scraping … was lawful, and it does not validate Google's copyright or licensing allegations… Neither established a general rule that result extraction is permitted."[3] And it **does not** create a defence for anyone else: "the order creates no blanket permission for automated retrieval, and the possibility of renewed litigation remains."[3] The dismissal is procedural — SerpApi never answered, so Rule 41(a)(1)(A)(i) was available without court approval.[1]

**The single most important legal question the case never answered:** "Did copyright owners authorize Google to use SearchGuard to protect their content in search results?"[2] That is the pivot the July order identified, and Google withdrew before it was tested twice.

### 4.2 The surrounding case law — helpful, but each has a limit

**hiQ Labs, Inc. v. LinkedIn Corp., 31 F.4th 1180 (9th Cir. 2022).** On remand from the Supreme Court after *Van Buren*, the Ninth Circuit held that *Van Buren* "reinforces our determination that hiQ has raised serious questions about whether LinkedIn may invoke the Computer Fraud and Abuse Act ('CFAA') to preempt hiQ's possibly meritorious tortious interference claim," and affirmed the preliminary injunction.[49] The court warned that giving platforms "free rein to decide, on any basis, who can collect and use data — data that the companies do not own, that they otherwise make publicly available to viewers, and that the companies themselves collect and use — risks the possible creation of information monopolies that would disserve the public interest."[51] **Limit: this is a preliminary-injunction ruling on the CFAA, not a merits judgment, and it says nothing about contract, DMCA or database rights.**

**Meta Platforms, Inc. v. Bright Data Ltd. (N.D. Cal., 23 Jan 2024, Judge Chen) — summary judgment for Bright Data.** Key holdings as summarised by Quinn Emanuel:[50]
- "Meta's terms of service may not be construed to prohibit **logged-off scraping** of data that is publicly available on Meta's platforms."
- A clause purporting to prohibit scraping "in perpetuity — even after a user terminated any agreements with Meta — is unenforceable."
- "A CAPTCHA designed to deter scraping technologies **does not convert otherwise publicly available information to 'private' information** in the same way that placing information behind a log-in screen makes that information 'private.'"
- "those who do not subscribe to Meta services do not see the Terms and cannot be bound thereby."

**Crucially, the same alert lists what the ruling did NOT decide:** it "only analyzed Meta's terms of service and therefore should not be interpreted to apply to all websites"; it "does not opine on whether scraping data behind a log-in screen would violate Meta's terms"; it "does not mean that scraping publicly available data is per se [lawful]" — the court granted Meta leave to file a quasi-contract claim and a tortious-interference claim was still pending; and it "does not preclude Meta from attempting to re-write their terms to prohibit scraping of public data."[50]

**X Corp. v. Bright Data Ltd., No. C 23-03698 WHA (N.D. Cal., 9 May 2024, Judge Alsup) — complaint dismissed.** The order quotes hiQ's "information monopolies" passage, then states: "With that in mind, this district court carefully considered each of the claims asserted. It now concludes that none of the claims passes muster."[51] The reasoning turned on the fact that X's Terms tell users "You retain your rights to any Content you submit… 'what's yours is yours — you own your Content'", so X held only a non-exclusive licence and could not use its ToS to control content it did not own.[51] **Limit: a dismissal for failure to state a claim, with leave to amend, and it turned on X's specific ToS language and its non-ownership of the content.**

**The pattern across all three:** the winning scraper arguments are (a) public data, (b) logged-out access, (c) the platform does not own the scraped content, (d) the platform's own ToS is narrowly drafted. **Google's SERP is a harder fit than any of them**, because Google *does* curate, rank and assemble the results, and Google asserts it protects third-party licensed content inside them — which is precisely the theory it was building when it withdrew.

### 4.3 What a paid SaaS scraping Google SERPs still risks after the dismissals

1. **Breach of contract / ToS.** Google's ToS (effective 30 July 2026) bars "using automated means to access content from any of our services in violation of the machine-readable instructions on our web pages (for example, robots.txt files that disallow crawling, training, or other activities)", and separately bars "bypassing our systems or protective measures" and "hiding or misrepresenting who you are in order to violate these terms."[48] `google.com/robots.txt` disallows `/search` (verified by direct fetch, 19 Dec 2026). Remedies are civil: account termination, IP/ASN blocking, injunctions, damages.
2. **DMCA §1201 anti-circumvention — narrowed, not eliminated.** Google lost this theory twice, but both dismissals were pleading-stage. Google's theory was that SearchGuard is a technological protection measure covering licensed content in results; the July order said no protected work means no circumvention, and that Google had not shown copyright-owner authorisation.[12] A future complaint with better-pleaded authorisation facts, or a different plaintiff (a publisher, or Reddit — note SerpApi faces "a separate DMCA lawsuit from Reddit that raises similar questions"[12]), remains live.
3. **Trespass to chattels / server load.** Not a CFAA issue after *Van Buren* and *hiQ*, but an independent tort theory that turns on measurable harm from load. This is where a high-volume scraper is genuinely exposed.
4. **EU database rights (Directive 96/9/EC, Art. 7).** Two-tier protection: copyright for original selection/arrangement, plus a **sui generis** right. Art. 7(1) gives "the maker of a database which shows that there has been qualitatively and/or quantitatively a substantial investment in either the obtaining, verification or presentation of the contents" the right "to prevent extraction and/or re-utilization of the whole or of a substantial part … of the contents of that database."[57] Art. 7(5) closes the loophole: "**The repeated and systematic extraction and/or re-utilization of insubstantial parts of the contents of the database implying acts which conflict with a normal exploitation of that database or which unreasonably prejudice the legitimate interests of the maker of the database shall not be permitted.**"[57] The Commission's own summary confirms non-original databases are protected "if the investment in obtaining, verifying and presenting the data was substantial," and that the sui generis right "may both apply if the conditions of protection for each right are fulfilled."[58] A search index is a textbook substantial-investment database, and a rank tracker that pulls thousands of result sets a day is textbook "repeated and systematic extraction." **UNVERIFIED:** I did not find a 2026 EU judgment applying sui generis rights specifically to Google SERP scraping.
5. **The "Google will sue you" risk is not gone.** Google's own statement: "We are keeping our legal options open as other similar cases continue to move forward in this area."[4] The dismissal was without prejudice and Google has two amended complaints' worth of drafted allegations.
6. **AI-specific risk.** Google's ToS now bars "using AI-generated content from our services to develop machine learning models,"[48] and Brave's ToS bars using Search Results "to create, evaluate, train, re-train, fine-tune, benchmark or otherwise improve artificial intelligence models or services offered by Customer or third parties."[25]

**Bottom line for area 4:** scraping Google SERPs for a paid SaaS is *defensible* on the public-data side under hiQ/Meta/X, but no court has ruled on the specific Google SERP fact pattern, the DMCA question is unresolved, and the ToS breach is unambiguous and documented. The risk is real, the exposure is civil, and the mitigations are (a) use a vendor with a legal shield, (b) use a non-Google index, or (c) use GSC for customers' own properties.

---

## 5. Proxy / infra reality check for self-scraping SERPs (2026 prices)

### 5.1 Proxy pricing (read 18–25 November 2026 from providers' own pricing pages)

**Residential (per GB, USD):**[52][54]

| Provider | Smallest purchase | Mid volume | High volume |
|---|---|---|---|
| QuanticData Basic | $25 for 25 GB ($1.00/GB) | $100 for 100 GB ($1.00/GB) | $800 for 1 TB ($0.80/GB) |
| ProxyEmpire | $3.50/GB (1 GB) | n/a | $1.50/GB at 1,000 GB |
| Webshare | $3.50/GB (1 GB monthly) | n/a | $1.40/GB at 3,000 GB |
| Decodo | $4.00/GB pay-as-you-go | $2.75/GB at 100 GB | $2.00/GB at 1 TB |
| SOAX | $5.00/GB | $2.20/GB at $500/mo | $0.85/GB at $3,000/mo |
| NodeMaven | $5.00/GB pay-as-you-go | $3.00/GB at 100 GB | $2.20/GB at 1,000 GB |
| Oxylabs | $6.00/GB (up to 2 GB) | $4.00/GB (up to 125 GB) | $2.50/GB from 1,000 GB |
| IPRoyal | $7.35/GB (1 GB) | $5.51/GB (10 GB) | $1.84/GB from 10 TB |
| Bright Data | $8.00/GB list (page showed $4 with coupon) | $7.00/GB list at $499/mo | $5.00/GB list at $1,999/mo |

**Datacenter (per GB, USD):**[53]

| Provider | Smallest purchase | High volume |
|---|---|---|
| Decodo | $0.60/GB on 10 GB monthly plan | $0.45/GB at 1,000 GB |
| Froxy | $0.96/GB on 25 GB monthly | $0.63/GB at 1,000 GB |
| PyProxy | $6 for 5 GB ($1.20/GB) | $0.70/GB at 1,000 GB (US/CA only, no country choice) |
| ProxyEmpire | $2.00/GB | $0.35/GB at 5,000 GB |

**Datacenter per-IP / unlimited (bandwidth not metered):**[53] Webshare $2.99/month for 100 shared proxies (250 GB included); Decodo from $0.10/IP shared, $2.50/IP dedicated; Oxylabs $1.20/IP for 10 IPs down to $0.90/IP at 200, **5 IPs free**; IPRoyal from $1.57/IP per 30 days; MarsProxies from $0.99/IP.

### 5.2 What a few thousand Google SERP fetches per day actually costs

**The page-weight assumption matters more than the proxy price.** ProxyEmpire's worked example assumes "about **200 KB per Google results page** requested as HTML only, and about **2 MB when a headless browser loads**" it, and derives "about **$0.30 to $0.70 per 1,000 results pages**" at its $3.50→$1.50/GB residential rate.[54]

Compute from that assumption (my arithmetic on their published figures):
- **3,000 fetches/day ≈ 90,000/month.** HTML-only: 90,000 × 200 KB ≈ **18 GB/month**. At $3.50/GB that is **~$63/month**; at $2.50/GB (Oxylabs high volume) **~$45/month**; at $1.00/GB (QuanticData Basic) **~$18/month**.
- Headless browser instead: 90,000 × 2 MB ≈ **180 GB/month**. At $3.50/GB that is **~$630/month**; at $2.50/GB **~$450/month**. **This is a 10× cost multiplier and is the single biggest lever.**

**Datacenter proxies do not work for Google.** ProxyEmpire's own comparison notes the cost per query "depends on page weight",[54] and the industry consensus in the sources read is that "Datacenter proxies are not recommended for querying Google directly because of reputation scoring; keep them for fetching the ranked landing pages."[53 context] The QuanticData datacenter comparison adds the general rule: "A site that filters hosting ranges blocks every datacenter IP at any price."[53]

**So the real budget for 3,000 Google SERPs/day is roughly $20–$70/month in proxies if you use plain HTTP, or $450–$630/month if you render with a browser.** Add:

- **Captcha solving:** 2Captcha prices reCAPTCHA v2 at **$1–$2.99 per 1,000** and reCAPTCHA v3 at **$1.45–$2.99 per 1,000**.[55] CapSolver publishes its own rate card.[56] If even 5% of 90,000 requests hit a captcha, that is 4,500 solves/month ≈ **$5–$13/month** at 2Captcha rates. Cheap — unless your hit rate is much higher, in which case the proxy bill, not the captcha bill, is what kills you.
- **Compute and orchestration:** a small worker fleet plus a scheduler — tens of dollars/month.
- **Engineering time to maintain parsers and handle layout changes:** the dominant cost, and the one that does not appear on any pricing page.

### 5.3 Success rates — the honest answer

**UNVERIFIED.** I did not find, and did not open, any independent 2026 benchmark that publishes measured Google SERP success rates per proxy type, per request volume, or per day. Every source read was a vendor page, which has a commercial interest in the number. What I can state from the sources I opened:
- Residential proxies rotate a fresh IP per request and are the standard recommendation for SERP work;[52][54]
- Datacenter IPs are broadly blocked by Google;[53]
- Captcha cost is low per solve;[55][56]
- **Nobody publishes a success rate.** Treat any success-rate figure you encounter as marketing until you measure it yourself.

### 5.4 The comparison that decides the build-vs-buy question

At 90,000 Google SERPs/month, buying is cheaper than building:

| Route | Monthly cost at 90k Google SERPs | Legal position |
|---|---|---|
| Self-scrape, HTML-only, cheap residential ($1.00/GB) | ~$18 proxies + captchas + compute | You hold the full §4 risk |
| Self-scrape, HTML-only, mid residential ($3.50/GB) | ~$63 + captchas + compute | Same |
| Self-scrape, headless browser, mid residential | ~$630 + captchas + compute | Same |
| **Zenserp Medium** (100,000 searches)[36] | **$149.99** | Vendor holds the scraping risk |
| **Scale SERP 50,000** (annual)[37] | **$159** | Vendor holds it |
| **SerpApi Big Data** (30,000)[34] | **$275** | Vendor holds it + "U.S. Legal Shield" |
| **SearchApi Production** (35,000)[35] | **$100** | Vendor holds it + up to $2M guarantee (excludes your use of the data) |
| **Mojeek Business** (£3/1,000, storage rights)[26][27] | **~£270** | Clean, own index, explicit commercial + indefinite retention — **but Mojeek rankings, not Google** |
| **Google Search Console API**[47] | **$0** | Clean, real Google positions — **but only for customers' own verified sites** |

**Recommendation:** do not build a Google SERP scraper. Use GSC for customers' own properties (free, clean, authoritative), Mojeek Business for a general index you are contractually allowed to store, and buy Google-ranked data from a vendor that sells a legal shield — accepting that this is a cost line, not a solved legal problem.

---

## UNVERIFIED items (explicitly flagged)

1. Microsoft Advertising API per-operation throttling numbers — no published figure found.
2. Microsoft Advertising API redistribution/storage rights for keyword metrics — no API-specific agreement located.
3. Serper's 2,500 free queries — `serper.dev/pricing` returned 404; the figure is taken from the homepage, which states "Get 2,500 free queries".[59]
4. SearchApi's 100 free searches — not on the pricing page; confirmed only via secondary sources.
5. Startpage and Yahoo terms of use and free-tier status — no page opened successfully.
6. Bing `osjson.aspx` current status and permitted use — no Microsoft page found.
7. Google PAA / related-searches-specific policy — no distinct policy page found.
8. Any 2026 EU judgment applying sui generis database rights specifically to Google SERP scraping.
9. Any independent, non-vendor 2026 benchmark of Google SERP scraping success rates.
10. Sustained high-rate autocomplete behaviour and blocking thresholds.

---

## Sources

[1] https://www.courtlistener.com/docket/72059948/66/google-llc-v-serpapi-llc — Google v SerpApi Docket 66 Notice of Voluntary Dismissal (12/17/2026)
[2] https://searchengineland.com/google-drops-lawsuit-against-serpapi-504645 — Search Engine Land: Google drops lawsuit against SerpApi
[3] https://serpjournal.com/articles/2-dismissals-later-google-drops-serpapi-lawsuit-without-prejudice — SERP Journal: 2 dismissals later
[4] https://www.seroundtable.com/google-drops-lawsuit-against-serpapi-42792.html — SERoundtable: Google abruptly drops SerpApi lawsuit
[5] https://developers.google.com/google-ads/api/docs/api-policy/developer-token — Google Ads API developer token (sunset 9 Sep 2026)
[6] https://developers.google.com/google-ads/api/docs/api-policy/access-levels — Google Ads API access levels and permissible use
[7] https://developers.google.com/google-ads/api/docs/best-practices/quotas — Google Ads API limits and quotas
[8] https://developers.google.com/google-ads/api/docs/productionize/access-levels — Google Ads API access levels and RMF (pricing: free)
[9] https://developers.google.com/google-ads/api/docs/keyword-planning/generate-keyword-ideas — Google Ads API generate keyword ideas
[10] https://raw.githubusercontent.com/googleapis/googleapis/master/google/ads/googleads/v26/services/keyword_plan_idea_service.proto — keyword_plan_idea_service.proto v26
[11] https://developers.google.com/google-ads/api/docs/best-practices/test-accounts — Google Ads API test accounts
[12] https://www.searchenginejournal.com/court-dismisses-googles-dmca-claims-against-serpapi/583033 — SEJ: Court dismisses Google DMCA claims v SerpApi (July 2026)
[13] https://learn.microsoft.com/en-us/advertising/ad-insight-service/getkeywordideas?view=bingads-13 — MS Advertising GetKeywordIdeas
[14] https://learn.microsoft.com/en-us/advertising/guides/get-started?view=bingads-13 — MS Advertising API get started (developer token)
[15] https://learn.microsoft.com/en-us/advertising/guides/keyword-ideas-traffic-estimates?view=bingads-13 — MS Advertising keyword ideas and traffic estimates
[16] https://learn.microsoft.com/en-us/advertising/guides/sandbox?view=bingads-13 — MS Advertising sandbox
[17] https://developers.google.com/search/apis/trends — Google Trends API alpha page
[18] https://developers.google.com/search/blog/2025/07/trends-api — Google Trends API alpha announcement (July 2025)
[19] https://polarcrawl.com/blog/google-trends-api — PolarCrawl: Google Trends API still alpha Dec 2026
[20] https://support.google.com/adspolicy/answer/6169371?hl=en — Google Ads Developer Policies
[21] https://developers.google.com/google-ads/api/docs/api-policy/terms — Google Ads API Terms and Conditions
[22] https://groups.google.com/g/adwords-api/c/-_OAXjIiwwg — Google Ads API forum: keyword planner data use terms
[23] https://brave.com/search/api — Brave Search API marketing page
[24] https://api-dashboard.search.brave.com/app/plans — Brave Search API pricing plans
[25] https://api-dashboard.search.brave.com/documentation/resources/terms-of-service — Brave Search API Terms of Use (1 Sep 2026)
[26] https://www.mojeek.com/services/search/web-search-api — Mojeek Search API pricing
[27] https://www.mojeek.com/about/legal/api-terms.html — Mojeek Search API Terms of Service
[28] https://developers.google.com/custom-search/v1/overview — Google Custom Search JSON API overview/pricing
[29] https://developers.google.com/custom-search/v1/overview.md.txt — Google CSE JSON API note: closed to new customers
[30] https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement — Bing Search APIs retirement 11 Aug 2025
[31] https://docs.searxng.org/dev/search_api.html — SearXNG search API docs
[32] https://duckduckgo.com/terms — DuckDuckGo Terms of Service
[33] https://duckduckgo.com/acceptable-use — DuckDuckGo Acceptable Use Policy
[34] https://serpapi.com/pricing — SerpApi pricing
[35] https://www.searchapi.io/pricing — SearchApi pricing
[36] https://zenserp.com/pricing-plans — Zenserp pricing
[37] https://trajectdata.com/serp/scale-serp-api/pricing — Scale SERP pricing
[38] https://dataforseo.com/pricing — DataForSEO pricing
[39] https://exa.ai/docs/admin/billing — Exa billing and rate limits
[40] https://www.tavily.com/pricing — Tavily pricing
[41] https://developers.google.com/search/blog/2015/07/update-on-autocomplete-api — Google: Update on the Autocomplete API (2015)
[42] https://commoncrawl.org/terms-of-use — Common Crawl Terms of Use
[43] https://en.wikipedia.org/wiki/Wikipedia:Copyrights — Wikipedia copyrights (CC BY-SA 4.0)
[44] https://microsoft.github.io/msmarco/Notice.html — MS MARCO terms and conditions
[45] https://cim.mcgill.ca/~dudek/206/Logs/AOL_data_README — AOL 500k User Session Collection README
[46] https://github.com/CaiqueDourado/google-keywords-dataset — Google Keywords 38M dataset repo (provenance)
[47] https://developers.google.com/webmaster-tools/limits — Google Search Console API usage limits
[48] https://policies.google.com/terms?hl=en-US — Google Terms of Service (30 Jul 2026)
[49] https://www.courtlistener.com/opinion/6460342/hiq-labs-inc-v-linkedin-corporation — hiQ v LinkedIn, 31 F.4th 1180 (9th Cir 2022)
[50] https://quinnemanuel.com/the-firm/news-events/client-alert-what-does-the-meta-v-bright-data-summary-judgment-ruling-mean-for-web-scraping — Quinn Emanuel: Meta v Bright Data SJ ruling
[51] https://www.courtlistener.com/opinion/9612362/x-corp-v-bright-data-ltd — X Corp v Bright Data order dismissing complaint
[52] https://quanticdata.io/residential-proxies/price-comparison — QuanticData residential proxy price comparison Nov 2026
[53] https://quanticdata.io/datacenter-proxies/price-comparison — QuanticData datacenter proxy price comparison Nov 2026
[54] https://proxyempire.io/best-google-scraping-proxies — ProxyEmpire: Google scraping proxies 2026
[55] https://2captcha.com/pricing — 2Captcha pricing
[56] https://docs.capsolver.com/en/pricing — CapSolver pricing
[57] https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:31996L0009 — Directive 96/9/EC on the legal protection of databases (Art. 7 sui generis right)
[58] https://digital-strategy.ec.europa.eu/en/policies/protection-databases — European Commission: EU copyright law - protection of databases
[59] https://serper.dev — Serper homepage (2,500 free queries)
