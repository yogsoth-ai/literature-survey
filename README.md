<!-- markdownlint-disable -->
<div align="center">

> *A literature survey is not reading — it is systematic cartography. You are mapping terrain that no one has drawn before, and the quality of your map determines whether the expedition succeeds or fails.*

</div>

# Literature Survey

*Autonomous Literature Survey Engine for Academic Research*

Five research paradigms (scoping, systematic, deep, narrative, snowball) that execute autonomously once directed. Strategy-book pattern: CC reads the strategy, selects tactics, and executes without hand-holding. The user receives a structured survey output, not a conversation.

---

## What It Does

- **Scoping Survey** — broad landscape mapping of a new field. High volume, shallow depth. Produces a hierarchical field taxonomy.
- **Systematic Survey** — exhaustive PRISMA-style coverage. Multi-stage screening, citation chaining, quality assessment. Produces comparison tables and gap analysis.
- **Deep Survey** — precise investigation of a specific sub-problem. Few papers, all read in full. Produces detailed technical analysis with equations and hyperparameters.
- **Narrative Review** — theory-driven argument building. Strategic evidence selection, thematic coding. Produces a structured narrative with thesis and counter-evidence.
- **Snowball** — citation-chain-driven exploration from seed papers. Forward and backward tracing until saturation. Produces a research lineage map.

---

## Design Philosophy

### Strategy Book Pattern

This is not a chatbot. After brief intake (if needed), CC selects a strategy and executes autonomously. Each strategy is a self-contained playbook with:
- A quantitative budget (hard floors, ±10% flexibility)
- Available tactics and SOPs (CC decides sequencing)
- Quality gates (inherited from imported base skills)
- A defined output format

### Three-Layer Command Structure

```
Strategy (5 available)
  → Budget + available tactics + execution guidance
  → CC decides: which tactics, what order, how many iterations

Tactic (3 available)
  → Multi-step orchestration pattern
  → Composes multiple SOPs into coherent workflows

SOP (17 available: 5 import + 11 subagent + 1 dialogue)
  → Single focused operation
  → Import: delegates to external skill
  → Subagent: isolated context execution
  → Dialogue: talks to user (intake only)
```

### Budget Enforcement

Every strategy has quantitative floors. CC cannot exit until ≥90% of each SOP target is met. A State Ledger is printed before each iteration decision to track progress.

---

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│  ENTRY POINT (/literature-survey)                             │
│  Routes to strategy based on user intent                      │
├───────────────────────────────────────────────────────────────┤
│  STRATEGY (5)                                                 │
│  scoping-survey, systematic-survey, deep-survey,              │
│  narrative-review, snowball                                   │
├───────────────────────────────────────────────────────────────┤
│  TACTIC (3)                                                   │
│  prisma-screening, citation-chaining, narrative-framing       │
├───────────────────────────────────────────────────────────────┤
│  SOP (17)                                                     │
│  import (5) | subagent (11) | dialogue (1)                    │
├───────────────────────────────────────────────────────────────┤
│  EXTERNAL SKILLS + MCP TOOLS                                  │
│  web-browsing, literature-engine, subagent-spawning,          │
│  brave-search, apify, alphaxiv, semantic-scholar              │
└───────────────────────────────────────────────────────────────┘
```

### Repository Structure

```
literature-survey/
├── skills/
│   ├── literature-survey/     # Entry point — /literature-survey
│   │
│   │   # Strategies (5)
│   ├── scoping-survey/
│   ├── systematic-survey/
│   ├── deep-survey/
│   ├── narrative-review/
│   ├── snowball/
│   │
│   │   # Tactics (3)
│   ├── prisma-screening/
│   ├── citation-chaining/
│   ├── narrative-framing/
│   │
│   │   # SOPs — Import (5)
│   ├── web-search/            # → web-browsing/web-search
│   ├── web-research/          # → web-browsing/web-research
│   ├── paper-overview/        # → literature-engine/literature-overview
│   ├── paper-search/          # → literature-engine/literature-search
│   ├── paper-research/        # → literature-engine/literature-research
│   │
│   │   # SOPs — Subagent (11)
│   ├── survey-synthesis/
│   ├── define-search-protocol/
│   ├── categorize-papers/
│   ├── extract-data/
│   ├── quality-assessment/
│   ├── seed-selection/
│   ├── saturation-detection/
│   ├── taxonomy-mapping/
│   ├── prisma-flowchart/
│   ├── thematic-coding/
│   ├── gap-identification/
│   │
│   │   # SOPs — Dialogue (1)
│   └── intake/
├── tests/
│   └── integration-prompt.md
├── assets/
│   └── repo-info.txt
├── RULES
└── README.md
```

---

## Skill Inventory

### Strategies (5)

| Strategy | Purpose | Key Characteristic |
|----------|---------|-------------------|
| **scoping-survey** | Landscape mapping | High paper-overview (100), no deep reading |
| **systematic-survey** | Exhaustive coverage | PRISMA screening, citation chaining, quality assessment |
| **deep-survey** | Targeted investigation | 50% deep-read rate (20/40) |
| **narrative-review** | Argument building | Theory-driven, high web-research (15 pages) |
| **snowball** | Citation tracing | 67% deep-read rate (20/30), seed-first |

### Tactics (3)

| Tactic | Purpose | Used By |
|--------|---------|---------|
| **prisma-screening** | Multi-stage filtering | systematic-survey |
| **citation-chaining** | Forward/backward expansion | systematic-survey, snowball |
| **narrative-framing** | Theme → argument → evidence | narrative-review |

### SOPs by Type (17)

| Type | Count | Skills |
|------|-------|--------|
| **Import** | 5 | web-search, web-research, paper-overview, paper-search, paper-research |
| **Subagent** | 11 | survey-synthesis, define-search-protocol, categorize-papers, extract-data, quality-assessment, seed-selection, saturation-detection, taxonomy-mapping, prisma-flowchart, thematic-coding, gap-identification |
| **Dialogue** | 1 | intake |

---

## Budget Table

| Strategy | web-search | web-research | paper-overview | paper-search | paper-research |
|----------|-----------|-------------|---------------|-------------|---------------|
| scoping-survey | 100 | 10 | 100 | 20 | 0 |
| systematic-survey | 50 | 5 | 60 | 40 | 30 |
| deep-survey | 30 | 5 | 40 | 40 | 20 |
| narrative-review | 80 | 15 | 50 | 40 | 20 |
| snowball | 20 | 3 | 30 | 30 | 20 |

All values are defaults with ±10% flexibility. CC documents deviations with reasoning.

---

## Dependencies

| Dependency | Repository | What It Provides |
|-----------|-----------|-----------------|
| **web-browsing** | [yogsoth-ai/web-browsing](https://github.com/yogsoth-ai/web-browsing) | `web-search` + `web-research` |
| **literature-engine** | [yogsoth-ai/literature-engine](https://github.com/yogsoth-ai/literature-engine) | `literature-overview` + `literature-search` + `literature-research` |
| **subagent-spawning** | [yogsoth-ai/subagent-spawning](https://github.com/yogsoth-ai/subagent-spawning) | Subagent dispatch conventions |

### MCP Servers Required

| Server | Purpose |
|--------|---------|
| **brave-search** | Web search API |
| **apify** | Google Scholar scraping + full page reading |
| **alphaxiv** | Paper search, content extraction, PDF queries |
| **semantic-scholar** | Paper lookup, citations, references, recommendations |

---

## Usage

Invoke the `/literature-survey` skill in a Claude Code session:

```
/literature-survey
```

Or provide context directly:

```
/literature-survey I need to understand all methods for protein structure prediction published since AlphaFold2
```

### Prerequisites

- Claude Code with MCP servers configured (brave-search, apify, alphaxiv, semantic-scholar)
- Sibling repos available: web-browsing, literature-engine, subagent-spawning
- Subagent support enabled (for subagent SOPs)

---

## License

[Apache-2.0](LICENSE)

---

*Part of the [Yogsoth AI](https://github.com/yogsoth-ai) ecosystem. Built by [Pthahnix](https://github.com/Pthahnix).*
