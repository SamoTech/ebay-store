# Saleh Store Project Status

Last verified: 2026-10-06 (production deployment `dpl_AEBThH4VipsEyp79m2HiGbdTsi8f` READY)

## Current baseline

The repository is on the `main` line with the September 2026 documentation/content work integrated.

Current documented product state:

- 62 published shopping guides
- Black Friday field guide is article #61
- Local AI agents + eBay architecture guide is article #62
- article-specific multi-category resources are supported
- 268 tests are the documented verification baseline
- production target: https://www.saleh-store.com

## Production-critical systems

| Area | Current state | Source |
|---|---|---|
| eBay discovery | Live Browse API with fallback catalog | `lib/ebay-api.ts`, API routes |
| Affiliate links | Centralized EPN builder | `lib/affiliate.ts` |
| AI chatbot | Groq-hosted `openai/gpt-oss-20b` + live eBay results | `app/api/chat/route.ts`, `components/Chatbot.tsx` |
| SEO | Sitemap, robots, canonicals, structured data | `app/robots.ts`, sitemap route, SEO helpers |
| Analytics | First-party + GA4 affiliate funnel | `docs/ANALYTICS_CONVERSION_FUNNEL.md` |
| AdSense | Global publisher + optional manual blocks | `docs/ADSENSE_PLACEMENT.md` |
| Content | 61 published guides | README / editorial status |
| CI | merge-conflict check → lint → typecheck → tests → build | GitHub Actions / README |
| Deployment | Vercel | GitHub/Vercel integration |

## Content — 2026-09-27

Added Article #62, `how-ebay-helps-build-local-ai-agents-environment`, explaining how eBay can serve as an external commerce data layer for local AI agents, with boundaries around API access, deterministic filters, caching, policy controls, and affiliate workflows.

## Merchandising discovery — 2026-09-27

Added a separate High-Value Trending homepage feed using eBay Browse API Best Match across multiple high-intent shopping themes. The feed requires a minimum USD price of $500 and fixed-price listings, preserves eBay ordering within each query, and fails closed without Browse API access. It is independent from the primary catalog and Most Wanted feed.

## Search intent guard — 2026-09-27

A targeted search-routing fix is prepared on `fix/high-value-search-intent`: `high-value-deals` / `high-value-trending` intents now use the existing high-value discovery feed instead of literal eBay keyword search. Generic search behavior remains unchanged. Regression coverage is included. The change is tracked under Issue #90 and is not a production claim until merged and deployment-verified.

## Known completed work

### SEO / discoverability

Completed phases established crawlability boundaries, search architecture, topical authority, AI visibility context, linkable research assets, and a dated measurement baseline.

Key documents:

- `docs/SEO_AI_VISIBILITY_BASELINE_2026-09-26.md`
- `docs/AI_VISIBILITY_TESTS.md`
- `docs/DIGITAL_PR_ASSETS.md`

### Conversion instrumentation

The affiliate funnel was standardized around `affiliate_outbound_click`.

See `docs/ANALYTICS_CONVERSION_FUNNEL.md`.

### AdSense foundation

Sitewide publisher code and reusable responsive blocks were implemented without inventing an ad-slot ID.

See `docs/ADSENSE_PLACEMENT.md`.

### Performance

Homepage CLS/runtime work included deferring the chatbot, stabilizing Deal of the Day layout, moving Recently Viewed lower in the page, and fixing production hydration/icon/image/CSP issues.
On 2026-09-27, the Deal of the Day image was changed from Next Image `priority` to explicit `loading="lazy"` because the section is below the homepage hero and catalog/category content. This is a targeted resource-loading optimization; its quantitative impact is not claimed until a fresh PageSpeed measurement is available.

Performance work is not considered finished merely because these code changes shipped. New PageSpeed measurements are required to quantify the remaining LCP/CLS/JS issues.

### Chatbot relevance

The chatbot evolved from a Groq-only text assistant into a live eBay product assistant. The current implementation uses Groq as the inference provider with the `openai/gpt-oss-20b` model. Product intent, price sorting, duplicate-list suppression, and competing iPhone-generation filtering were subsequently added.

## CI hardening — 2026-09-27

The main CI workflow now runs the existing `npm run verify:conflicts` check immediately after dependency installation, before lint/typecheck/tests/build.

This gate is intentionally narrow: it detects unresolved merge-conflict markers without changing application runtime behavior.

### Internal linking — 2026-09-27

The blog article page now ranks its three related articles using a deterministic contextual score based on category alignment and shared title/excerpt terms, with original content order as the final tie-breaker. Article URLs and the existing related-article UI are unchanged.

## Known limitations

- Search-engine indexing and AI citation are external outcomes and cannot be guaranteed by code changes.
- AdSense account-level settings cannot be inferred from repository code.
- EPN conversion/revenue cannot be inferred from outbound-link events alone.
- PageSpeed scores vary by run; use fresh measurements for performance decisions.
- Vercel connector access may be unavailable even when GitHub deployment status is visible. Do not manufacture deployment details.

## Current safe next areas

These are areas for future work, not claims that they must all be done immediately:

1. Build stronger internal topic-cluster links across the 61-guide library.
2. Improve older articles to match the newer humanized editorial standard.
3. Re-measure PageSpeed and continue homepage client-JS/hydration optimization based on evidence.
4. Expand AI-visibility measurements using the existing test methodology.
5. Continue conversion optimization only when backed by analytics evidence.

## Operational rule

When a future agent completes one of these areas, update this document and the development history with:

- date
- exact change
- affected files
- tests
- PR/commit
- deployment verification
- remaining limitation

## Direct sponsorship foundation — 2026-09-29

A direct sponsorship system was added independently of AdSense. The public sales page is /advertise, sponsor campaigns are static configuration entries, and the initial homepage has top and bottom sponsor slots. No database, Supabase dependency, advertiser dashboard, authentication flow, or payment integration was added.

Advertiser contact channels are Telegram @OssamaHashim and ossama.hashim.m@gmail.com. Package pricing is intentionally Custom quote rather than an unverified market-rate claim.

AdSense remains implemented through AdSenseBlock and is not used as a sponsor fallback.


## AdSense low-value remediation — 2026-10-06

Google AdSense currently reports **Low value content** for saleh-store.com. This is treated as an external approval decision, not a repository defect with a single deterministic fix.

A dedicated remediation loop is tracked in `docs/ADSENSE_APPROVAL_GATE.md` using OBSERVE → ASSESS → PLAN → EXECUTE → VERIFY → RECORD → DECIDE.

Current branch: `fix/adsense-editorial-value-gate`.

Completed in the current increment:
- Blog article pages were made content-first by removing direct AdSense and sponsorship blocks from article bodies.
- Homepage now presents an explicit independent-buyer-research section before the primary product merchandising flow.
- Editorial Standards, Research Method, and Shopping Guides are surfaced as first-class research destinations.
- AGENTS.md now treats publisher-value and commercial-restraint checks as an explicit AdSense remediation gate.

Current decision remains `REMEDIATION_IN_PROGRESS`. Do not mark the site READY_FOR_REVIEW until the article-level quality inventory, technical verification, and live production verification pass.



## AdSense remediation — final pre-merge state (2026-10-06)

The current remediation branch has a controlled 11-article indexable editorial cohort (31–40 and 61). Legacy, repetitive, off-topic, product, category, comparison, favorites, and sponsorship surfaces are quarantined with noindex where appropriate.

Repository verification for the current head passed:
- conflict check
- lint
- typecheck
- tests
- build

Preview verification passed with HTTP 200 smoke tests, canonical checks, robots/indexability checks, sitemap checks, and confirmation that editorial pages do not contain AdSense or sponsorship blocks.

Production verification remains the only open gate before READY_FOR_REVIEW.

## Content — 2026-12-23

Added Article **#63** (`buying-a-used-tablet-on-ebay`) by Ossama Hashim on branch `content/used-tablet-buying-guide` and promoted it to the explicit indexable editorial cohort (12 indexable guides total: `31–40`, `61`, and `63`).

- Affected files: `lib/expanded-blog-data.ts`, `lib/blog-data.ts`, `__tests__/adsense/editorial-gate.test.ts`, `docs/ADSENSE_APPROVAL_GATE.md`, `docs/PROJECT_STATUS.md`.
- eBay API note: `lib/ebay-api.ts` uses live Browse API (OAuth client credentials / manual token) with Finding API fallback; no eBay API credentials were set in this environment, so Article #63 contains zero fabricated prices or availability claims.
- Deployment state: local branch only; not yet merged or deployed to production.

