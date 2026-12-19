# Contributing

Thanks for helping improve this research. This repo is documentation and analysis, not a running application — so contributions look a bit different from a normal code project.

## What this repo is

A feasibility study into whether an open-source, SEMrush-style SEO tool can be built on free data alone, with a paid public SaaS business model. The findings are deliberately conservative: every claim is tied to a primary source (terms pages, court dockets, vendor pricing pages) with a verbatim quote.

## What we need most, in priority order

1. **A primary source that contradicts a finding.** If we misread a licence clause, missed an exception, or a quota changed — that is the single most valuable contribution. Open an issue with the URL and the exact clause.
2. **A free + commercially-licensed data source we overlooked** for search volume, live SERPs, or competitor rankings. The obvious candidates are well covered; the value is in the non-obvious ones.
3. **Legal developments** that change the risk picture — especially anything post-dating the Google v. SerpApi dismissal of 17 December 2026.
4. **Newer traffic-estimation accuracy studies.** The Ahrefs 2022 figures are the best-known benchmark but are four years old and predate two Ahrefs database rebuilds.
5. **Corrections** to quotas, prices, or project stats. Vendor pricing moves constantly; if something here is stale, say so.

## The rule: no source, no claim

Every factual assertion needs a URL you actually opened, plus a verbatim quote of the clause or figure. Do not paraphrase a licence from memory — terms pages change and secondary summaries are frequently wrong.

Good issue:

> **Claim:** Microsoft Advertising API data cannot be redistributed.
> **Correction:** The Microsoft APIs Terms of Use, section 3(b), last updated October 2025, says: "…"
> **URL:** https://learn.microsoft.com/en-us/legal/microsoft-apis/terms-of-use
> **Why it matters:** …

Not useful:

> I think Bing data is actually fine for commercial use.

## Marking uncertainty

If you cannot verify something, say so explicitly rather than smoothing it over. Use:

- **UNVERIFIED** — plausible but you could not open a primary source
- **BLOCKED** — the page could not be opened at all (paywall, bot wall, 404)
- **STALE** — the source exists but is visibly out of date

Existing UNVERIFIED and BLOCKED markers in the research files are intentional. Please do not delete them without replacing them with a verified source.

## Formatting

- Markdown, GitHub-flavoured.
- Tables for comparisons, blockquotes for verbatim clauses.
- Date your findings — vendor terms and quotas change without notice. Note the "last updated" date where the page shows one.
- Keep the tone neutral and factual. This is a reference document, not a pitch.

## Pull requests

- One topic per PR.
- Say in the description what you changed and why it matters.
- If you are adding a new data source, add it to `research/licence-audit.md` in the existing table format: source | URL opened | verbatim quote | verdict | constraints | workaround.

## Code of conduct

Be straightforward and assume good faith. Disagreement about findings is welcome and expected — that is the point of the repo. Attack the claim, not the person.

## Disclaimer

Nothing here is legal advice. Several findings turn on contract interpretation and are not settled law. Consult a lawyer before building a commercial product on any of it.
