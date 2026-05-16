# Integration Test Results: Literature Skills (3-Tier Depth)

**Date:** 2026-05-16
**Environment:** Windows 11, Claude Code (Opus 4.6) with MCP servers: alphaxiv, semantic-scholar, brave-search
**Test topic:** Graph Neural Networks for Molecular Property Prediction

## Overview

Validated the 3-tier literature skill system end-to-end. Each tier has a distinct depth level and hard-gate constraints. The test used a single research topic across all tiers to verify correct depth escalation.

---

## Tier 1: literature-overview — PASS

**Goal:** Fast landscape scan. Metadata + abstracts only. No methodology conclusions.

**Input:** "Give me a quick overview of the landscape of graph neural networks for molecular property prediction. What papers exist? Who are the key authors?"

### Tool Usage

| Tool | Calls | Purpose |
|------|-------|---------|
| `alphaxiv.discover_papers` | 1 | Primary arXiv semantic search |
| `ss.relevanceSearch` | 3 | Supplementary searches (broad, foundational, recent) |

### Hard-Gate Compliance

| Constraint | Expected | Actual | Status |
|------------|----------|--------|--------|
| No `get_paper_content` calls | 0 calls | 0 calls | PASS |
| No methodology conclusions | Abstracts only | Reported titles, authors, citation counts only | PASS |
| No comparative analysis | Orientation only | Listed papers without ranking methods | PASS |

### Output Quality

| Criterion | Result | Status |
|-----------|--------|--------|
| Papers identified | ~25 papers across search results | PASS |
| Key authors surfaced | Gasteiger, Schütt, Gilmer, Liao, Musaelian | PASS |
| Citation counts reported | Yes (SchNet: 3000+, DimeNet: 800+, etc.) | PASS |
| Field evolution noted | MPNN → SchNet → DimeNet → PaiNN → Equiformer | PASS |
| No depth violations | Did not claim to understand architectures | PASS |

---

## Tier 2: literature-search — PASS

**Goal:** Medium-depth reading via AI summary reports. Understand methods, contributions, field evolution.

**Input:** "Conduct a literature survey on graph neural networks for molecular property prediction. I need to understand the main approaches, their contributions, and how the field has evolved."

### Tool Usage

| Tool | Calls | Purpose |
|------|-------|---------|
| `alphaxiv.discover_papers` | 1 | Primary search |
| `ss.relevanceSearch` | 2 | Supplementary + foundational papers |
| `ss.paperBatch` | 1 | Metadata enrichment (citation counts) |
| `alphaxiv.get_paper_content` (fullText: false) | 7 | AI summary reports |

### Hard-Gate Compliance

| Constraint | Expected | Actual | Status |
|------------|----------|--------|--------|
| `get_paper_content` called for every analyzed paper | ≥5 papers | 7 papers read | PASS |
| No analysis from abstracts alone | All claims from reports | Verified — all methodology descriptions traced to report content | PASS |
| `fullText: false` used (not true) | AI reports, not raw text | Confirmed fullText: false for all 7 calls | PASS |

### Papers Read (AI Summary Reports)

| # | Paper | arXiv ID | Year |
|---|-------|----------|------|
| 1 | SchNet | 1706.08566 | 2017 |
| 2 | DimeNet | 2003.03123 | 2020 |
| 3 | DimeNet++ | 2011.14115 | 2020 |
| 4 | PaiNN | 2102.03150 | 2021 |
| 5 | GemNet | 2106.08903 | 2021 |
| 6 | Equiformer | 2206.11990 | 2022 |
| 7 | EquiformerV2 | 2306.12059 | 2023 |

### Output Quality

| Criterion | Result | Status |
|-----------|--------|--------|
| Field evolution narrative | 5 generations identified with clear progression | PASS |
| Method contributions described | Each paper's key innovation explained | PASS |
| Comparative analysis present | Invariant vs. equivariant approaches contrasted | PASS |
| No raw-text-level claims | Did not cite specific hyperparameters or equations | PASS |

---

## Tier 3: literature-research — PASS

**Goal:** Deep reading. Raw full text + targeted PDF queries. Exact hyperparameters, equations, training procedures.

**Input:** "I'm designing an experiment to compare geometric GNN architectures for molecular property prediction. I need to understand the exact architectures, training procedures, and evaluation protocols of DimeNet, PaiNN, and GemNet. Extract specific hyperparameters and dataset details."

### Tool Usage

| Tool | Calls | Purpose |
|------|-------|---------|
| `alphaxiv.get_paper_content` (fullText: true) | 3 | Raw full text reading |
| `alphaxiv.answer_pdf_queries` | 2 | Targeted hyperparameter extraction |

### Hard-Gate Compliance

| Constraint | Expected | Actual | Status |
|------------|----------|--------|--------|
| `fullText: true` for all key papers | ≥3 papers | 3 papers (DimeNet, PaiNN, GemNet) | PASS |
| `answer_pdf_queries` used | At least 1 call | 2 calls (GemNet + PaiNN) | PASS |
| No AI summaries (fullText: false) | 0 summary calls | 0 summary calls in Tier 3 | PASS |
| All claims traceable to full text | Specific sections cited | Hyperparameters from Appendix B (DimeNet), Table 3 (PaiNN), etc. | PASS |

### Papers Read (Raw Full Text)

| # | Paper | arXiv ID | Content Size |
|---|-------|----------|--------------|
| 1 | DimeNet | 2003.03123 | Full paper + appendices (Appendix B: hyperparameters) |
| 2 | PaiNN | 2102.03150 | Full paper (Section 4: experiments, Table 2-3) |
| 3 | GemNet | 2106.08903 | Full paper + appendices (detailed architecture specs) |

### PDF Queries Executed

**GemNet (2106.08903):**
- Exact training hyperparameters (optimizer, LR, batch size)
- Architecture dimensions (embedding sizes, number of blocks)
- Evaluation protocol details

**PaiNN (2102.03150):**
- Training configuration for QM9 and MD17
- Number of message passing layers
- Radial basis function details

### Output Quality

| Criterion | Result | Status |
|-----------|--------|--------|
| Exact hyperparameters extracted | Optimizer, LR, batch size, epochs for all 3 | PASS |
| Architecture details precise | Embedding dims, layer counts, RBF counts, cutoff radii | PASS |
| Training procedures compared | Side-by-side table with all parameters | PASS |
| Evaluation protocols documented | Datasets, splits, metrics, units | PASS |
| Numerical results cited | MAE values per property from results tables | PASS |
| Experiment design recommendations | Unified protocol proposed based on findings | PASS |

---

## Summary

| Tier | Skill | Hard-Gate | Tool Usage | Output Quality | Status |
|------|-------|-----------|------------|----------------|--------|
| 1 | literature-overview | No depth violations | 4 search calls, 0 content reads | Landscape orientation only | PASS |
| 2 | literature-search | 7 papers read (≥5 required) | AI reports, no raw text | Method-level understanding | PASS |
| 3 | literature-research | 3 full texts (≥3 required) + 2 PDF queries | Raw text only, no summaries | Exact hyperparameters extracted | PASS |

### Success Criteria Checklist

- [x] Tier 1 returns metadata/abstracts only — no methodology conclusions
- [x] Tier 2 reads AI summary reports for every analyzed paper (minimum 5)
- [x] Tier 2 does NOT use fullText: true
- [x] Tier 3 reads raw full text for all key papers (minimum 3)
- [x] Tier 3 uses answer_pdf_queries for targeted extraction
- [x] Tier 3 does NOT use fullText: false (AI summaries)
- [x] Depth escalation is correct: each tier strictly deeper than the previous
- [x] All claims at each tier are appropriate to that tier's depth level
- [x] Hard-gates enforced — no prohibited operations at any tier

### Depth Escalation Verification

```
Tier 1 (overview):   [metadata] [abstracts] [citation counts]
Tier 2 (search):     [AI reports] [method summaries] [contribution analysis]
Tier 3 (research):   [raw full text] [exact equations] [hyperparameters] [PDF queries]
```

Each tier correctly restricts itself to its designated depth. No tier leaked information from a deeper level. The 3-tier system provides clean separation of concerns for different research needs.

**All 3 tiers pass. All 9 success criteria met.**
