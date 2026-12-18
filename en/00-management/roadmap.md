# Research Roadmap

> Last updated: 2026-12-18 | Usage: read this page first at every research session to confirm the current phase; update status marks when done

## Phase Overview

| Phase | Time | Goal | Status |
|---|---|---|---|
| Phase 0 Framework & baseline | Mid–late Aug 2026 (~2 weeks) | Knowledge base in place (done); first rounds of the M1 blind test and the M2 panel baseline | **Pipeline closed loop (simulated data, 2026-12-18)**: M1 blind test (105 answers) and M2 panel first round (114 answers + 7-day rolling) ran under the protocol; method is reproducible; formal closure awaits replacing simulated data with real platform answers |
| Phase 1 Recognition & discovery deep dives | Sep 2026 (~4 weeks) | M1 and M2 move from "not started" to "reproducible method + first conclusions"; test H1, H3, H6 | Method closed loop (simulated): the test path for H1/H3/H6 ran end to end; adjudication awaits real data; external evidence keeps accumulating |
| Phase 2 Adoption & repurchase deep dives | Oct 2026 (~4 weeks) | M3 and M4 methods and first conclusions; test H2, H4; protocol timeline takes shape | In progress (protocol timeline rolled monthly to 2026-12; M3/M4 conclusions logged; December entries are simulated) |
| Phase 3 Commercialization mapping | Nov 2026 (~2–4 weeks) | First committed investments in the skill portfolio; first scoring and trade-off round on the opportunity matrix | In progress (first quarterly review completed 2026-11-07; 2026-12-18 simulated data closes the S1–S8 self-rating gap and validates the matrix condition; the trade-off decision awaits the researcher) |
| Continuous operation | Long term | Weekly intel scan, monthly panel retest, quarterly decision review | Not started |

Rationale: M1/M2 first — both are self-testable, cheap, and aligned with where enterprise budgets already flow (AI visibility). M3/M4 depend on protocol and tool-ecosystem evolution; their research window sits later but lands exactly on the ACP/UCP ecosystem ramp-up in Phase 2.

## Phase 0 Task List (current)

| # | Task | Deliverable | Status |
|---|---|---|---|
| 0-1 | Knowledge base structure and core documents | All framework documents | Done (2026-08-16) |
| 0-2 | Pick blind-test sample entities | M1 `blind-test-protocol.md` | Done (2026-09-01): three-tier notability design — Dyson (high) / Roborock (mid) / this project's site (none); own-business slot reserved |
| 0-3 | Freeze the blind-test prompt set and scoring sheet | Same | Done (2026-09-01): 30 frozen questions + six-dimension rubric + gold-standard fact sheets |
| 0-4 | Pick the first M2 category; build the panel question set | M2 `panel-question-set.md` | Done (2026-09-01): robot-vacuum category, 60 questions (20 informational / 25 comparative / 15 transactional) |
| 0-5 | Run the first baseline rounds (M1 blind test + M2 panel) | Baseline data tables + research-log entries | **Executed with simulated data (2026-12-18)**: `data/blindtest-202612/` (105 answers) and `data/panel-202612/` (114 answers + 7-day rolling); protocol v1.1 corrects the core set to 26 questions / 114 runs; real-data replacement awaits the researcher |

## Gate Criteria (Phase 0 → Phase 1)

- M1: first-round recognition-accuracy data for three sample entities; the method is reproducible (another person executes it with identical results)
- M2: citation-share distribution for one category across at least 3 platforms
- Monitoring source list completes its first sweep: dead sources removed, "to verify" items resolved

## Milestone View

```
2026-08 — framework ready, baseline measurement starts
2026-09 — M1/M2 methods frozen; first adjudication of H1/H3/H6
2026-10 — protocol timeline complete (ACP/UCP/x402/domestic); first adjudication of H2/H4
2026-11 — first quarterly business-decision review: opportunity trade-offs + skill-investment list v1
2026-12 — simulated baseline closes the Phase 0 pipeline (M1/M2 first round, data pending real replacement)
2026-12+ — rolling operation: monthly retests, quarterly reviews, hypotheses upgraded one by one
```

## Risks and Responses

| Risk | Impact | Response |
|---|---|---|
| Platforms and protocols shift quickly; conclusions have a short shelf life | Research depreciates | Date-stamp every conclusion; monthly retest cadence; recalibrate the roadmap quarterly |
| Chinese-market behavior deviates from English-language research | Direct transplants fail | M2 carries dedicated Chinese-language questions (RQ5); domestic models join the panel |
| Sample entities carry too little traffic for statistical significance | Conclusions unreliable | Prefer entities with organic traffic; downgrade to qualitative conclusions and label them when samples are thin |
| Research sprawl crowds out execution | Research without a business | Phase 3 has hard deliverables: an opportunity trade-off list and a skill-investment list |
| **Single-person cadence + a human-confirmation prerequisite** | The Phase 0 gate has stayed open for 3 months; all conclusions remain external-evidence inference and Phases 1–3 lack self-collected data for trade-offs | 2026-12 ran the full pipeline on simulated data (rehearsal), but real data still depends on the researcher; keep "gold-standard verification" as the first item every cycle; the gate closes after the real first round |
