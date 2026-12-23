# OPPORTUNITIES-B: Feasibility ranking for AI × biomarker discovery

---

## Surviving gap: Composable biological plausibility pipeline for AI-discovered biomarker panels

**What it is:** A fail-closed pipeline that takes a machine-learning-selected biomarker panel and runs it through: (1) pathway enrichment against multiple databases, (2) knowledge-graph overlap checks (TRRUST, STRING, DisGeNET), (3) literature retrieval for prior evidence on each feature, (4) a structured plausibility verdict. Each check either passes, fails, or returns "insufficient evidence." A panel that fails any check is flagged, not silently passed.

**Why it matters:** The 2026 literature is unambiguous: AI-discovered biomarkers routinely fail external validation, and biological plausibility is the step most often skipped. SHAP features ≠ biology. Reviewers, regulators, and funders increasingly demand structured biological justification. No existing tool chains these checks together.

**What exists (and why it's not enough):**
- g:Profiler, Enrichr, DAVID: individual enrichment tools. Stateless, no pipeline integration.
- PathwayAgent: 14-tool consensus. Closest to a pipeline. Niche, not adopted.
- lucid_cd: causal-graph overlap. Paper artifact.
- Google CoDaS: multi-agent with Mechanism agent. Not released.
- Briefings in Bioinformatics 2026: tested panels against CTD, HMDD, GeneCards, EWAS-ATLAS. First structured attempt. Research, not a tool.

**Domain edge:** Bench experience is the edge. Knowing which biological checks actually catch failures — which enrichments are meaningful and which are circular, which knowledge-graph overlaps are informative and which are spurious — requires years of wet-lab interpretation. This is not an engineering problem; it's a curation problem.

---

### Feasibility assessment

| Dimension | Score | Notes |
|-----------|-------|-------|
| Technical difficulty | Medium | Components exist. The work is pipeline design, not algorithm research |
| Data requirements | None | Uses public databases (Reactome, STRING, TRRUST, GeneCards, PubMed) |
| Domain expertise required | High | Deciding which checks matter and how to weight them. This is the moat |
| Time to MVP | 4–8 weeks | Python package wrapping existing APIs. fail-closed logic is the value |
| Competition risk | Moderate | Google CoDaS may ship. But Google's version optimises for wearable biomarkers, not oncology |
| Revenue path | Unclear | Academic tool → potential SaaS for CROs if validated. Grant-fundable |
| Regulatory relevance | Growing | ESMO EBAI framework (2025) recommends structured biological validation. Aligns |

### Build path

1. **Week 1–2:** Define the check registry. Decide: which enrichment databases, which knowledge graphs, which literature retrieval endpoints. Encode pass/fail/insufficient for each.
2. **Week 3–4:** Build the pipeline. Input: gene list + background + context. Output: structured verdict per gene + panel-level summary. Fail-closed: any unresolved check = "unverified," not "passed."
3. **Week 5–6:** Test on known cases. Use published biomarker panels with known external validation outcomes. Does the pipeline flag the ones that failed? Does it pass the ones that replicated?
4. **Week 7–8:** Package and document. Python package. CLI. Minimal API.

### Critical question

**Is this sub-area B's gap or sub-area A's?** The honest answer: this is the same gap as sub-area A's surviving Gap 3 (composable sanity-check library). The biomarker plausibility pipeline is a *domain-specific instantiation* of the general AI-output validation instrument that sub-area A identified as missing.

This is not a coincidence. The two sub-areas converge on the same absence: **no tool systematically checks whether an AI-produced scientific result should be believed, with real ground truth behind it.** For sub-area A, the result is any AI output. For sub-area B, the result is a biomarker panel. The checks differ but the architecture is the same.

---

## Gaps that did not survive

| Gap | Why it fails |
|-----|-------------|
| Paediatric biomarker tools | Adult tools work. Data exists (OpenPedCan). Bottleneck is expertise, not software. No commercial buyer |
| Cross-cohort calibration framework | Real gap but statistics problem. No domain edge. Better-resourced teams (clinical-trial companies) |
| End-to-end biomarker-to-clinic | $100M+ companies already building. Tempus, Guardant, Zephyr AI. Not solo-buildable |
| LLM-augmented interpretation | Multiple prototypes (TriAgent, IAN, OmicsClaw, CoDaS). Active development by larger teams |

---

## Recommendation

**Sub-area B confirms sub-area A's finding rather than adding to it.** The biomarker discovery landscape is mature and well-funded. The surviving gap — biological plausibility checking — is a specialisation of the general validation instrument identified in sub-area A. Build from sub-area A's architecture, not from sub-area B.

The distinctive asset (7 years bench, failure-mode documentation, translational oncology perspective) is better deployed on the validation instrument than on a biomarker-specific tool, because:
1. The validation instrument serves all of AI × life sciences, not just biomarkers.
2. The biomarker plausibility checks can be a module within the validation instrument.
3. The biomarker field is crowded with $100M+ competitors; the validation field has no well-funded incumbent.
