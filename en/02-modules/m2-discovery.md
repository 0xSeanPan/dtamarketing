# M2 Discovery

> Status: protocol frozen (`panel-question-set.md` v1.0 + 2026-12 v1.1 addendum); first baseline executed with **simulated data** (2026-12-18, including 7-day rolling), real data pending replacement; domain attribution table v1.0 established | Last updated: 2026-12-18 | Framework: `../01-framework/research-framework.md`

## 1. Definition

When a user retrieves information through an agent, the target entity enters the agent's candidate set and appears in the final answer. Discovery parallels SEO/SEM in classic marketing, but the allocation mechanism differs: search grants rank and clicks; AI answers grant mentions and citations — and the answer often dissolves the query, leaving no click to rely on.

State of the field: an academic framework already exists. The 2024 GEO paper (Princeton, Georgia Tech, Allen Institute, IIT Delhi) introduced GEO-Bench (10,000 queries × 25 domains) [2026-08][B]; a 2026 framework separates "citation selection" from "citation absorption," distinguishing being listed as a source from content actually entering the answer [2026-08][B] arxiv 2604.25707. Three methodological additions (2026-09 scan): AI-visibility measurement requires repeated sampling and confidence intervals rather than single-run point estimates (arxiv 2603.08924 [A]); a unified benchmark for GEO rank-manipulation attacks (arxiv 2605.29107 [A]; black-box content rewrites can match gradient attacks); and a systematic survey establishing the three-tier metric hierarchy "mention / citation / absorption" (arxiv 2607.14035 [A]). This module builds on that work and focuses on empirical measurement in Chinese-language and own-category contexts.

## 2. Research Questions

- M2-RQ1: Across a fixed set of category questions, how is citation share distributed on each AI platform (ChatGPT, Perplexity, Gemini, AI Overviews, Doubao/Yuanbao and other Chinese entries)? How concentrated is it?
- M2-RQ2: What do cited sources share — domain authority, chunkable structure, data and provenance, community signals (Reddit/Zhihu-style discussion), freshness? Google states no special markup unlocks AI Overviews and inclusion rests on content quality [2026-08][B]; re-verify against the original
- M2-RQ3: How does agent-crawler traffic (GPTBot, ClaudeBot, PerplexityBot, Google-Extended) correlate with AI citations? What is the framework for the robots.txt allow/block trade-off?
- M2-RQ4: How does classic SEO rank correlate with AI citation — does high rank imply high citation? What explains deviations (small sites cited, big sites ignored)?
- M2-RQ5: Chinese-language specifics — the Chinese corpus ecology, visibility of closed-platform content (WeChat Official Accounts, Xiaohongshu) to agents, citation-source differences between domestic and international models
- M2-RQ6: Paid routes into agent channels (platform ads, sponsored placements, directory listings) — current state and cost-effectiveness

## 3. Method and Experiment Protocol (draft)

Prompt-panel testing: construct 50–100 genuine purchase-intent questions for the target category (layered informational / comparative / transactional), executed monthly on a fixed platform set. Track: mention rate (does the answer name the entity), citation share (citations of the entity / all citations), cited-domain distribution, answer position (first recommendation / mixed / mention only). Follow the two-stage framework of arxiv 2604.25707 and separately score "citation absorption" — whether language, data, or structure actually enter the answer. Variance control and stability reporting follow arxiv 2603.08924. Execution details frozen in `panel-question-set.md` (category: robot vacuums; 60 questions; statistical definitions and change control); the domain-attribution prerequisite for citation-share computation is established in `domain-attribution.md` (v1.0: T1–T9 official sites / platform commerce domains / vertical review sites + attribution rules).

Crawler-log analysis: for owned or sample sites, track agent-crawler request volume and UA mix monthly, and correlate with panel results.

## 4. Metrics

| Metric | Definition | Collection |
|---|---|---|
| Mention rate | Share of questions naming the target entity | Panel testing |
| Citation share | Entity citations / all citations for the question | Panel testing |
| Citation absorption rate | Share of citations whose content substantively enters the answer | Two-stage scoring |
| Domain concentration | Top-10 cited domains as a share of all citations | Panel testing |
| Agent-crawler traffic | Request counts and growth per agent crawler | Site logs |

## 5. Current Conclusions

- [2026-12][simulated] M2 first-round baseline (simulated data, method validation): core 26 questions × 3 platforms (ChatGPT / Perplexity / Doubao), 78 answers + 36 variance repeats (114 total); mention rate T2 80.8% / T1 74.4% / T4 53.8% / T3 41.0% / T6 30.8% / T5 15.4% / T8 7.7% / T7 5.1% / T9 3.8%; citation share ChatGPT T2 8.3% > T1 6.5%, Doubao T1 7.7% > T2 6.2% (platform order flips); cited domains C3+C4 account for 33%–47%, owned domains only 26%–36%; top-10 concentration ChatGPT 79% / Perplexity 66% / Doubao 83% — see `data/panel-202612/`; **method validation only, not factual conclusions, does not adjudicate hypotheses**
- [2026-12][simulated] 7-day rolling (primary KPI): days cited in the last 7 days T2 6.7 / T1 6.3 / T4 5.0 / T3 4.3 / T6 4.3 / T5 2.7 / T7 2.0 / T8 1.3 / T9 1.0 (cross-platform mean); mention-set Jaccard 0.79–0.85 above citation-set 0.55–0.64, supporting "citation days as primary KPI, single-run citation share as secondary"
- [2026-12][simulated] Protocol v1.1 corrections: the core set enumerated in v1.0 is actually 26 questions (the "30 questions" text was a typo), 114 runs per round (not 126); layer B fixed to B01–B15; v1.1 adds 7-day rolling and citation days as primary KPI
- [2026-11][A] Adobe (2026-10-29 report, September data, 1T+ visits): AI-referral traffic to US retail sites +71% YoY (July +62% → September +71%, re-accelerating); AI-visitor conversion ran 90% higher than non-AI (the highest Adobe has measured; it was 9% lower in August 2025); revenue per visit +83% (the widest gap this year), time on site +73%, pages per visit +25%, add-to-cart rate +53%; Thanksgiving/Black Friday/Cyber Monday projected +159%/+95%/+88% YoY — the AI channel has moved from growth engine to the highest-quality standing channel
- [2026-11][B] Ahrefs citation-stability study (2026-10-29; 5 platforms, 37,500 citations, 20 consecutive days): next-day disappearance 50% (AI Overviews), 58% (AI Mode), 59% (ChatGPT), 81% (Gemini), 83% (Copilot); about 75% of lost citations return within 20 days, half within 3 days; citations lasting 8+ days return 96–99% of the time, while 34–41% of one-day-only citations never return; ChatGPT repeated the exact same queries on only 26% of days, yet even with identical queries the cited domains changed 81% — **citation churn happens mainly after retrieval, at the selection stage; single point estimates cannot serve as KPIs**
- [2026-11][B] Ahrefs mention-type correlation (2026-11-03; 260M prompts): Reddit mentions correlate with AI visibility at 0.75, above domain mentions (0.70), webpage mentions (0.70), and traffic factors — large-scale support for H3 (community-source leverage); Chinese contexts need re-testing via Zhihu/Xiaohongshu/Tieba
- [2026-11][A] Google AI Overviews / AI Mode update (2026-10-15): more inline links placed higher in answers, a dedicated "official websites" section for some task queries, wider timely-article carousels, clickable creator profiles — it changes **citation presentation and clickability**, not **citation selection**; Search Console has no corresponding metric, so "citation prominence" becomes a new observation dimension independent of citation share
- [2026-11][A] Google Merchant Center "AI performance insights" went GA on 2026-09-16 (US/AU/CA/IN/NZ): brands can compare their share of voice in AI Mode / AI Overviews against competitors — the first official platform benchmark for AI visibility and an external cross-check for the self-built M2 panel
- [2026-11][B] Four new GEO methodology papers: 2610.24081 (query location materially changes cited sources; single-location monitoring is biased), 2610.15033 (decomposing citations into content, retrieval, and model-knowledge factors), 2611.01126 LIVE-GEO (in-the-wild persistence of GEO gains), 2609.40069 (trajectory-level measurement for multi-turn interactions) — the unit of measurement expands from "one question, one answer" to "location × trajectory × time"
- [2026-10][B] Adobe: AI-referral multi-engining accelerated Q1→Q2 2026 — ChatGPT lost its top-referrer status at 122 retailers, Gemini doubled 16→32, Claude rose — single-platform strategies keep depreciating; empirical support for the M2-RQ1 platform-matrix requirement
- [2026-10][B] Naming-effect quantification (ppc.land analysis of 27 ChatGPT sessions): in 21 sessions the first search named a brand the user never typed; named brands reached the answer 68.9% of the time vs 2.1% for unnamed ones; only 3.1% of 3,554 retrieved pages were cited — "prior naming into the answer" and "cited after retrieval" are two nearly independent gates; brand-mention strategy (content/community/directory) moves up in priority
- [2026-10][B] Google AI Overviews citation-mechanism review (closing M2-RQ2 / H6): AI Overviews pulls from the regular Search index; indexability plus Featured-Snippet eligibility is the precondition (direct answer in the first sentence of a section, 40–60 words, no setup paragraph); no special markup file or schema unlocks it; FAQPage/HowTo/Article/Product/Organization (sameAs/knowsAbout)/Person schema correlates weakly (marginal parsing help); roughly 15 sources cited per result — H6's directional support solidifies; content structure and entity consistency beat speculative markup
- [2026-10][B] GEO methodology, three new works: arxiv 2604.19113 FeatGEO (feature-level multi-objective optimization; document-level content properties beat isolated lexical edits), 2609.27845 QI-GEO (query-implied intent approximation; +15.9% objective), 2604.19516 MAGEO (multi-agent reusable strategies) — GEO optimization shifts from "rewriting text" to "restructuring document features and intent coverage"; updated methodological anchors for an owned-content business
- [2026-09][A] Adobe Analytics (130+ top North American retailers, 1T+ visits): AI-referral traffic to US retail sites grew +393% YoY in Q1 2026; AI-visitor conversion ran 42% higher than non-AI (a record, 2026-03) — the AI channel has moved from directional trend to scaled fact
- [2026-09][B] Ahrefs: only 38% of AI Overview citations come from Google's top-10 organic results (76% in mid-2025); 80% of LLM citations fall outside Google's top 100 — the SEO-rank-to-AI-citation correlation keeps weakening; first quantitative anchor for M2-RQ4
- [2026-09][B] Goodie panel (41 B2B brand sites, 2025.08–2026.05): ChatGPT's share of B2B AI referrals fell 89.1%→62.6%; Claude 1.4%→18.5%, Gemini 2.4%→10.6%, Perplexity 3.1%→7.3% — AI referrals are multi-engine; single-platform optimization strategies depreciate faster
- [2026-09][A] arxiv 2603.08924: single-run AI-visibility point estimates are sample estimates; repeated sampling plus confidence intervals are the minimum methodological bar; content changes can move citation share materially — this module's panel protocol is designed accordingly (variance sample of 6 questions × 3 runs)
- [2026-09][A] arxiv 2604.25707 (geo-citation-lab, 602 prompts, 21,143 citations): citation behavior diverges by platform — Perplexity and Google cite broadly, ChatGPT cites fewer but with higher average influence — a reproducible reference gradient that the Chinese-language panel results will be compared against

## 6. Link to Commercialization

Citation share is this generation's "market share." If M2 yields a reproducible measurement-and-improvement method, it supports two commercialization paths: client-facing "AI-visibility diagnostics and optimization" services, and building owned vertical content assets (a highly cited source is itself an asset). Maps to opportunities A2 and A3 in `../03-commercialization/opportunity-matrix.md`.

## 7. Next Steps

1. **First baseline (simulated pipeline done, real data pending)**: run core 26 questions × 3 platforms + variance sample of 6 questions × 3 runs + 7-day rolling on live platforms under the same protocol, replacing the simulated data in `data/panel-202612/`
2. Finalize protocol v1.1: core 26 questions, layer B B01–B15, 114 runs per round, 7-day rolling and citation days as primary KPI (definitions validated in the simulated run)
3. Review the domain attribution table (`domain-attribution.md` v1.0) quarterly and fold in first-round unattributed domains (0 unattributed in the simulated round)
4. The monthly record and summary templates (entity × layer × platform × day) are validated by `data/panel-202612/7day-rolling.md`
5. Add a naming-effect check to the panel: test "user names the brand first" vs "no brand named" question pairs on the real first round
6. Cross-check the self-built panel against Google Merchant Center's AI share-of-voice benchmark (where US data exists for the category)
