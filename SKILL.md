---
name: diet-ahrefs
description: Use before calling ANY Ahrefs MCP tool (Site Explorer, Keywords Explorer, Brand Radar, SERP, Site Audit, backlinks, organic keywords, top pages, matching terms). Keeps Ahrefs API unit spend low without refusing work.
---

# Diet Ahrefs

Ahrefs bills every API and MCP call in units from one shared monthly pool. Each call costs `max(50, per_row_cost × rows)`, where `per_row_cost` is the sum of every unique field in `select`, `where` and `order_by`. Most fields cost 1 unit; traffic/volume/value-type fields cost 5–10. Date comparisons roughly double the cost. Official rules: https://docs.ahrefs.com/api/docs/limits-consumption

Do the work the user asks for, just the economical way.

## Route first
- First-party data for the site (Search Console, analytics, your own rank tracker) beats Ahrefs estimates and costs nothing. If the user has it, use it or point them to it.
- Bulk, column-heavy pulls (full keyword lists, backlink profiles, top pages, matching terms) are often cheaper as a CSV export from the Ahrefs web app, which draws on the separate "export rows" allowance, not API units. Name the exact report, filters and country to export, and offer that before making a big call.
- Use the MCP for competitor, prospect, keyword, backlink and AI-visibility research where an export isn't practical.

## Defaults for every call
- `limit`: **25–50**. Go to 100 only if the user asks for more or the task clearly needs a full list. Above 100 needs the user's OK.
- `select`: only the columns the answer needs. Start lean: `keyword, best_position, best_position_url` (organic keywords) or `url, top_keyword, top_keyword_best_position` (top pages). Add `sum_traffic`, `volume`, `value`, `cpc`, `referring_domains` only when the answer quotes those numbers.
- **No `date_compared` / `_prev` fields** unless the user asked about change over time. If they did, one comparison, lean columns.
- Always set `country` when the market is known.
- Narrow with `where` before pulling rows (e.g. position ≤ 20, non-branded), but filter and sort on cheap fields. A `traffic` or `volume` field in `where` or `order_by` is billed as if you'd selected it.

## Stage the work
1. **Look:** cheap overview first: `site-explorer-metrics` or `site-explorer-metrics-history`, plus the top 25 keywords/pages with lean columns.
2. **Pick the angle** with the user (content gap, backlinks, AI visibility, etc.).
3. **Go deep on that angle only**, 50–100 rows.

Pitches and prospect research follow the same stages. Don't run every report "just in case".

## Don't repeat
- Reuse data already pulled in the chat. Never re-pull the same endpoint/target/date with more columns; ask whether the extra fields are needed.
- Many domains at once → one `batch-analysis` call, not a loop of Site Explorer calls.

## Cost cheat sheet
Observed from one agency's real calls, Oct–Nov 2026. Units per call: typical (median) / worst seen. Your numbers will vary with plan and target size; use these to estimate before calling.

| Tool | Typical | Worst |
|---|---|---|
| site-explorer-metrics, site-audit-page-explorer / page-content, brand-radar-*-overview | 50 | 90 |
| keywords-explorer-volume-history, site-explorer-keywords-history | 50 | 145 |
| site-explorer-ai-responses-count, brand-radar-cited-domains | 90 | 135 |
| serp-overview | 100 | 800 |
| site-explorer-metrics-history | 165 | 1,200 |
| site-explorer-organic-competitors | 280 | 390 |
| site-explorer-referring-domains | 320 | 4,750 |
| site-explorer-organic-keywords | 340 | 9,259 |
| keywords-explorer-overview | 370 | 3,400 |
| site-explorer-top-pages | 500 | 5,850 |
| brand-radar-ai-responses | 585 | 3,600 |
| keywords-explorer-matching-terms | 880 | 8,500 |
| site-explorer-pages-by-backlinks | 1,000 | 2,900 |

What pushes a call toward "worst": many rows **and** traffic/volume/value columns, plus `date_compared` (~2x). Lean columns cut the per-row cost, but the total still scales with rows: 3 one-unit fields × 200 rows = 600 units.

## Big-call check
Before any call likely to cost **>2,000 units** (scale this to your monthly allowance), tell the user the rough cost, the leaner option, and whether a CSV export would do, then ask. For example: 200-row organic keywords with 10 columns + a comparison = 9,259 units; the same 200 rows with 3 lean columns ≈ 600.

## Never
- Pull >1,000 rows.
- Run research tools speculatively to "check" something.
- Use write/management tools unless the user explicitly asks.