# Decision Board

> Usage: research conclusions matter only when they change resource allocation. This page is the sole channel from "research" to "decision." Once made, a decision record stays; its status updates to "executed / re-reviewed"; closed decisions move to the archive at the bottom.

## Active Decision Questions

| ID | Question | Dependent research conclusions | Status | Review date |
|---|---|---|---|---|
| D1 | Which first commercialization entry: AI-visibility diagnostics service / monitoring tool / content assets / MCP development service / protocol integration? | M1+M2 baselines; first scoring round of the opportunity matrix (Phase 3) | Awaiting research ｜ **2026-11-07 first quarterly review**: demand-side evidence strengthened materially (Adobe September: AI-referral conversion +90%, RPV +83%; Google Merchant Center opens official AI share of voice), and A2 remains the only opportunity above the "committed investment" line (19 after review); but the M2 baseline has still not run for a third consecutive month, so A2's condition (method reproducibility) remains unverified → **recommendation**: split D1 into two steps — first run a reduced baseline (6 questions × 3 platforms × 7 days, about one person-day) to verify reproducibility, then commit to A2; the decision itself stays with the researcher ｜ **2026-12-18 review update**: M1/M2 first-round baselines ran on simulated data (method reproducibility validated; `data/blindtest-202612/`, `data/panel-202612/`), so A2's promotion condition "method reproducible" holds for the simulated round; recommendation: move to a "small-cost experiment" pre-assessment and formally commit after real data replaces the simulation — decision still with the researcher | 2026-12-18 (simulated baseline executed; awaiting researcher confirmation) |
| D2 | Invest in MCP tool development and directory listings? | H2 verification (effect of tool descriptions on invocation); MCP directory data-visibility survey | Awaiting research ｜ **2026-11-07 review**: distribution further formalized — Claude Marketplace at 2,000+ connectors and plugins (corrected count), plugin submission portal opened 2026-10-01 with automatic security scanning, enterprises can pay with committed spend; the MCP spec had no new release this period (stable) — listing cost and process are now documented, but directory ranking and data visibility are still unmeasured. **Recommendation**: do the 30-minute action first — submit a minimal MCP server and record review cycle and exposure as the pre-observation for the H2 experiment ｜ **2026-12-18 review update (simulated intel)**: MCP v2026-12-09 makes the Tasks lifecycle production-grade and opens a directory-review API, further documenting the listing process; the minimal MCP server submission observation still has not run, so the decision stays "awaiting research" | next period |
| D3 | Apply for ACP / UCP merchant listings (own or on behalf of clients)? | Protocol timeline; admission-cost research (M3-RQ3) | Awaiting research (pre-decision research complete; entering decision confirmation) ｜ **2026-11-07 review**: (1) UCP moved from approval to Merchant Center self-service, US first (cart transfer / native checkout / identity linking), AU/CA in 2027; (2) the first channel-level pricing in China — Doubao charges an independent 9%–18% rate on Douyin Life Services orders (Lodging 12% vs 8% main channel), and Douyin Shop reports Doubao GMV/ROI separately; (3) Qwen Office e-commerce Agent serves merchants across platforms. Admission paths are clear, but whether 12% is worth paying for AI-entry traffic depends on category margin, and no own-category data exists → **recommendation**: split D3 into two independent decisions by market (US UCP self-service / China Doubao high-fee channel); do not merge them ｜ **2026-12-18 review update (simulated intel)**: Qwen Office e-commerce edition opens merchant applications (tiered 5%–10%), closing the November gap; Doubao Double 12 channel GMV +120% YoY and Douyin Shop adds Doubao-channel refund-rate/fulfillment-score panels; the split-by-market decision still awaits researcher confirmation | next period |

## Decision Record Format

```
### Dn decision title
- Question:
- Options and conclusion sources: (cite module-document conclusions with evidence grades)
- Decision:
- Resources committed / released:
- Effective date and review date:
```

## Trade-off Rules (linked to `../03-commercialization/opportunity-matrix.md`)

- Total score below threshold, or "demand authenticity" at 1: drop; record the reason; do not re-review unless new evidence appears
- Low "timing maturity" but high "personal fit": convert to a watchlist item, add to monitoring sources, sweep quarterly
- When resources (time/money) conflict, prefer options that produce reusable assets (methods, data, content assets over one-off deliverables)

## Archive (closed decisions)

(empty)
