# Integration Test Scenarios

Live integration tests for the literature-survey skill repo. Run these scenarios to verify end-to-end behavior.

## Prerequisites

- All MCP servers running (brave-search, apify, alphaxiv, semantic-scholar)
- Sibling repos available (web-browsing, literature-engine, subagent-spawning)
- Subagent support enabled

---

## Scenario 1: Scoping Survey (Cold Start)

**Prompt:**
```
/literature-survey I want to understand the landscape of AI-driven drug discovery. What methods exist, who's working on it, and what's hot right now?
```

**Expected behavior:**
- Routes to `scoping-survey` (new field, "what exists", landscape, orientation)
- Prints State Ledger before each major decision
- Reaches budget targets: ~100 paper-overview, ~100 web-search, ~10 web-research, ~20 paper-search, 0 paper-research
- Produces a Field Landscape Map with taxonomy, key authors, trends, open questions

**Quality checks:**
- [ ] State Ledger printed at least 3 times
- [ ] Budget targets within ±10%
- [ ] Output contains hierarchical taxonomy
- [ ] No paper-research operations (budget = 0)

---

## Scenario 2: Systematic Survey (PRISMA)

**Prompt:**
```
/literature-survey I need an exhaustive systematic review of all methods for graph neural network explainability. PRISMA-style, miss nothing.
```

**Expected behavior:**
- Routes to `systematic-survey` (exhaustive coverage, PRISMA, rigorous)
- Invokes `define-search-protocol` early
- Uses `prisma-screening` tactic
- Uses `citation-chaining` tactic
- Invokes `saturation-detection` at least once
- Produces PRISMA flow + comparison tables + quality assessment

**Quality checks:**
- [ ] Search protocol defined before major searching begins
- [ ] PRISMA flow data present in output
- [ ] Budget targets within ±10%: ~60 overview, ~40 search, ~30 research
- [ ] Quality assessment scores present

---

## Scenario 3: Deep Survey (Precise Question)

**Prompt:**
```
/literature-survey How exactly does Direct Preference Optimization (DPO) work, what are all the variants, and how do they compare to RLHF?
```

**Expected behavior:**
- Routes to `deep-survey` (specific sub-problem, precise understanding)
- High paper-research ratio (~50%)
- Produces detailed technical analysis with equations
- Comparison table of DPO variants

**Quality checks:**
- [ ] paper-research count >= 18 (target 20, ±10%)
- [ ] Output contains specific equations or algorithm descriptions
- [ ] Comparison table present
- [ ] No unnecessary breadth — focused on DPO/RLHF specifically

---

## Scenario 4: Narrative Review (Argument Building)

**Prompt:**
```
/literature-survey I'm writing a position paper arguing that current LLM benchmarks are fundamentally broken. Help me build the argument with evidence.
```

**Expected behavior:**
- Routes to `narrative-review` (argument building, position paper)
- Uses `narrative-framing` tactic
- High web-research (blogs, opinion pieces)
- Invokes `thematic-coding`
- Produces structured narrative with thesis + counter-evidence

**Quality checks:**
- [ ] web-research count >= 13 (target 15, ±10%)
- [ ] Output has explicit thesis statement
- [ ] Counter-arguments acknowledged
- [ ] Themes identified and organized

---

## Scenario 5: Snowball (From Seeds)

**Prompt:**
```
/literature-survey Starting from "Attention Is All You Need" (Vaswani et al. 2017) and "BERT" (Devlin et al. 2019), trace the full lineage of transformer architectures for NLP.
```

**Expected behavior:**
- Routes to `snowball` (has seed papers, citation tracing, lineage)
- Invokes `seed-selection` to validate seeds
- Uses `citation-chaining` tactic (primary operation)
- Invokes `saturation-detection`
- Produces lineage map with ancestors and descendants

**Quality checks:**
- [ ] Seed papers validated before tracing begins
- [ ] Both forward and backward chains traced
- [ ] Saturation check performed at least once
- [ ] Output shows clear lineage (who influenced whom)
- [ ] paper-research count >= 18 (target 20, ±10%)

---

## Scenario 6: Ambiguous Intent (Intake Triggered)

**Prompt:**
```
/literature-survey transformers
```

**Expected behavior:**
- Cannot determine strategy from context alone
- Triggers `intake` SOP
- Asks 1-3 clarifying questions (preferably multiple choice)
- Routes to appropriate strategy based on answers

**Quality checks:**
- [ ] intake triggered (not a random strategy guess)
- [ ] Maximum 3 questions asked
- [ ] Multiple-choice format offered
- [ ] Routes correctly after clarification
