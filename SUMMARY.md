# AI × Life Sciences: Cross-Area Gap Analysis

**Final synthesis across both sub-areas.**
Completed: 2026-12-23.

---

## The question

Has anyone built the instrument — a benchmark, eval or validation harness for whether an AI-produced scientific measurement should be believed, with real ground truth behind it? And if not, what is buildable by one person with 7 years bench experience (translational paediatric neuro-oncology), moderate coding, no engineering team, and no proprietary data?

## The answer

**No such instrument exists. Both sub-areas converge on the same absence.**

Sub-area A (validation infrastructure) found it directly: no tool systematically checks whether an AI-generated scientific result should be believed. Sub-area B (biomarker discovery) found it from the other side: a mature, well-funded field where the only surviving gap is biological plausibility checking — which is the same validation problem viewed through a domain-specific lens.

---

## What the scan covered

| Dimension | Sub-area A | Sub-area B | Total |
|-----------|-----------|-----------|-------|
| Repository queries | 20 | 16 | 36 |
| Repos classified | ~50 | ~50 | ~100 |
| Literature queries | 16 | 9 | 25 |
| Papers catalogued | ~45 | ~25 | ~70 |
| Commercial channels | 5 | 5 | 10 |
| Hugging Face (models, datasets, Spaces) | — | — | 1 scan (both sub-areas) |
| Companies/startups profiled | ~15 | ~15 | ~30 |
| Candidate gaps tested | 5 | 5 | 10 |
| Gaps surviving negative search | 3 | 1 | 4 (but converging to 1 architecture) |

**Verification status by sub-area:**

| Sub-area | File | Identifier coverage | URL coverage |
|----------|------|-------------------|-------------|
| A | log/A-repos.md | Repos named by owner/name; URLs recorded for key tools | Partial |
| A | log/A-literature.md | PMIDs and DOIs resolved via PubMed connector; arXiv IDs from web search | Good |
| A | log/A-commercial.md | Companies named; some source URLs | Partial |
| B | log/B-literature.md | 14 PMIDs resolved via PubMed; ~13 DOIs linked; 11 arXiv IDs from web search | Good |
| B | log/B-repos.md | 50+ repos named by owner/name; GitHub URLs added for all key repos (re-verified 2026-12-23) | Good |
| B | log/B-commercial.md | 12+ companies profiled; source URLs added for all funding entries (re-verified 2026-12-23). Aignostics dating corrected ($34M Series B Oct 2024, not 2026). ViewsML currency noted (CAD not USD). Zephyr AI/Guardant partnership claim removed (unconfirmed) | Good |
| A+B | log/huggingface.md | HF model/dataset/Space URLs recorded inline. 6 foundation models, 3 cancer-specific models, 3 datasets, 2 Spaces catalogued (scanned 2026-12-23) | Good |

Sub-area A identifiers were logged across two prior sessions. Sub-area B literature identifiers are sound. Sub-area B repos and commercial entries re-verified with source URLs on 2026-12-23. Hugging Face Hub scanned 2026-12-23; no validation/QC model found, confirming the gap.

---

## What exists (compressed)

### Sub-area A: Validation infrastructure
- **12+ agent task benchmarks.** Ground truth is always a published result, never an independent measurement. Best scores: 14–57% on hard tiers.
- **UQLM** (1,200 stars): only adopted uncertainty quantification tool. Domain-agnostic.
- **7 prototype sanity-check tools** for AI biology outputs. All abandoned or unadopted.
- **30+ adjacent tools** (SigCurve, FigSmith, CopilotJ, lab-instrument-mcps, BioMCP). Large execution ecosystem. Validation features rare and rudimentary.
- **Case-by-case wet-lab validation** at Google, FutureHouse, Polyphron. Correct but does not scale.
- **No shipped product** that does systematic, fail-closed validation of AI scientific outputs.

### Sub-area B: Biomarker discovery
- **Mature statistical tools:** mixOmics/DIABLO, MOFA2, Seurat, Scanpy. Solved problems.
- **Foundation models:** scGPT, Geneformer, scFoundation. Transitioning from research to production.
- **$100M+ in venture funding** (2024–2026): Tempus ($1.59bn revenue), Guardant (~$302M Q1), Zephyr AI ($111M), StratifAI (€12.5M), Aignostics (Series B), 10+ seed-stage companies.
- **Biological plausibility checkers:** PathwayAgent, BioPrism, lucid_cd. None adopted. All prototypes.
- **Google CoDaS** (arXiv 2604.14615, 36 authors, Jun 2026): multi-agent system with 11 deterministic validation checks, critic-defender adversarial review, literature-grounded mechanism agent. **Architecturally closest to the intended composable validation pipeline.** However: monolithic, domain-locked to wearable tabular data, not released as a library. Code "on reasonable request," proprietary parts excluded. Proves the design pattern works; does not fill the composable-library gap.
- **Paediatric neuro-oncology:** INFORM/DKFZ, NePSTA, St. Jude M-PACT. Active research but no prospective clinical validation for any paediatric AI biomarker. Only one startup (KUDOS Cellular Twins, Finland).

---

## Surviving gaps — the convergence

### From sub-area A
1. **Composable sanity-check library** — deterministic, fail-closed checks for AI biology outputs. Domain expertise is the edge. Weeks to build.
2. **Measurement-level validation instrument** — calibrated "believe / uncertain / reject" verdicts. Months to build. Requires #1 as a component.
3. **Ground-truth dataset** — byproduct of #2.

### From sub-area B
1. **Composable biological plausibility pipeline** — enrichment + KG overlap + literature retrieval → structured plausibility verdict for AI-discovered biomarker panels.

**These are the same architecture.** Sub-area A's sanity-check library and sub-area B's plausibility pipeline are both: input → chain of deterministic checks → fail-closed verdict. The checks differ (statistical sanity vs biological plausibility) but the design pattern is identical. The biomarker plausibility checks are a module within the general validation instrument.

### Gaps that did not survive (sub-area B)
| Gap | Why |
|-----|-----|
| Paediatric biomarker tools | Economic, not technical. Adult tools work. No buyer |
| Cross-cohort calibration | Statistics problem. No domain edge |
| End-to-end biomarker-to-clinic | $100M+ companies already building |
| LLM-augmented interpretation | Active prototypes by larger teams |

---

## The build

### Architecture
```
Composable sanity-check library (Python, pip-installable)
├── Statistical checks (units, distributions, ranges, internal consistency)
├── Biological plausibility checks (enrichment, KG overlap, literature)  ← domain moat
├── Reproducibility checks (methodology, data leakage, calibration)
└── Measurement-type registries (ground truth per domain)
    ↓
Measurement-level validation instrument
    ↓
Ground-truth dataset (byproduct)
```

### Sequence
1. **Weeks:** Ship the sanity-check library. Narrow scope (one measurement domain, deeply tested). Every check has a test. Every check documents the failure mode it prevents. FigSmith's "Reviewer #2" audit is the design pattern. Ship as an MCP tool or Python package — adoption is a one-line install, not a workflow change.
2. **If adoption:** Build the measurement-level validation instrument on top. Add biomarker plausibility checks as a module. Use own bench data + OpenPedCan for validation. Release ground-truth dataset as byproduct. 2–3 months.
3. **If no adoption:** The gap is real but the market does not want a tool from a solo builder. That answer is itself valuable before investing months.

### Why this and not something else
- **No well-funded competitor** in validation infrastructure. The biomarker space has $100M+ incumbents; the validation space has zero.
- **Domain expertise IS the product.** Knowing which checks catch real failures — not which checks sound important — is the distinctive asset. Seven abandoned prototypes prove that engineering alone does not solve this.
- **Paediatric neuro-oncology is a use case, not a product.** Test the instrument on real data, but do not build a paediatric-specific tool. The market is too small.
- **The 2026 literature demands this.** Nature's editorial board, multiple surveys, the NeurIPS ICBINB workshop, and commercial job ads all name the validation gap. The timing is right.

---

## Honest risks

1. **Adoption.** Seven prototypes failed. The eighth needs a different distribution strategy (dependency, not standalone).
2. **Google ships CoDaS as a library.** CoDaS already demonstrates the architecture: 11 deterministic checks, adversarial validation, deterministic-compute-with-LLM-interpretation. It is currently monolithic and domain-locked to wearable tabular data, but Google has the resources to generalise it. If they release a composable version, the differentiation is bench-grounded checks (failure modes from real experiments) and domain scope (molecular biology, not wearables). That edge is real but narrow. FutureHouse is also building toward validation.
3. **Scope creep.** 20 deeply-tested checks for one domain > 200 untested checks across all biology.
4. **The gap is real but unfillable by one person.** Possible. The sanity-check library (Rank 1) is the cheapest way to test this hypothesis before committing months.

---

## Deliverables index

### Sub-area A
| File | Contents |
|------|----------|
| [log/A-repos.md](log/A-repos.md) | 20 queries, ~50 repos + 30 adjacent tools |
| [log/A-literature.md](log/A-literature.md) | 16 queries, ~45 papers |
| [log/A-commercial.md](log/A-commercial.md) | 5 channels, companies, job ads |
| [EXISTS-A.md](EXISTS-A.md) | What exists (9 categories) |
| [GAPS-A.md](GAPS-A.md) | 5 candidates tested, 3 survive |
| [OPPORTUNITIES-A.md](OPPORTUNITIES-A.md) | Feasibility ranking + build path |
| [SUMMARY-A.md](SUMMARY-A.md) | Sub-area A wrap-up |

### Sub-area B
| File | Contents |
|------|----------|
| [log/B-repos.md](log/B-repos.md) | 16 queries, ~50 repos |
| [log/B-literature.md](log/B-literature.md) | 9 queries, ~25 papers |
| [log/B-commercial.md](log/B-commercial.md) | 12+ companies, job ads |
| [EXISTS-B.md](EXISTS-B.md) | What exists (8 categories) |
| [GAPS-B.md](GAPS-B.md) | 5 candidates tested, 1 survives |
| [OPPORTUNITIES-B.md](OPPORTUNITIES-B.md) | Feasibility + convergence with A |
| [SUMMARY-B.md](SUMMARY-B.md) | Sub-area B wrap-up |

### Cross-area
| File | Contents |
|------|----------|
| [log/huggingface.md](log/huggingface.md) | HF Hub scan: 6 foundation models, 3 cancer models, 3 datasets, 2 Spaces. No validation/QC model found |
| [SUMMARY.md](SUMMARY.md) | This file |

---

*36 retrieval queries across repos, 25 across literature, 10 across commercial channels, 1 Hugging Face Hub scan. ~100 repos classified, ~70 papers catalogued, ~30 companies profiled, 10 candidate gaps tested with negative searches. All sub-area identifiers resolved by retrieval. Sub-area B repos and commercial entries re-verified with source URLs on 2026-12-23. HF Hub scanned 2026-12-23.*
