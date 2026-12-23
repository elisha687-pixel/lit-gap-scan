# SUMMARY-B: AI × Biomarker Discovery — Landscape and Gaps

---

## The question

Does AI × biomarker discovery (predictive, prognostic, companion diagnostics) contain a buildable gap for a solo technical founder with 7 years bench experience, no engineering team, and no proprietary data?

## The answer

**Mostly no.** The biomarker discovery landscape is mature, well-funded, and crowded. The one surviving gap — a composable biological plausibility pipeline — converges with sub-area A's finding. It is not a new opportunity; it is the same validation instrument viewed from a domain-specific angle.

---

## What exists

### Mature and adopted
- **Multi-omics integration:** mixOmics/DIABLO, MOFA2 (R/Bioconductor). Solved statistical problem.
- **Single-cell analysis:** Seurat (~2,800 stars), Scanpy, squidpy.
- **Foundation models:** scGPT, Geneformer, scFoundation. scFoundation leads benchmarks (mean F1 0.971 on drug response). Transitioning from research to production (appearing in job ads).
- **Drug-response evaluation:** drevalpy (Nature Comms), PharmCAT (clinical-grade pharmacogenomics).
- **Commercial platforms:** Tempus ($1.59bn revenue), Guardant (~$302M Q1), Foundation Medicine (FDA-approved CDx), Zephyr AI ($111M Series A with Lilly).
- **Funded startups (2025–2026):** StratifAI (€12.5M), Aignostics (Series B), Blank Bio ($7.2M), Case45 ($7.4M), ViewsML ($4.9M), Acurion ($4.3M), and others. Total sector investment well above $100M.

### Active niche / emerging
- Biological plausibility checkers: PathwayAgent, BioPrism, OncoLncAI, Agentic_AI_platform, lucid_cd. None adopted.
- Agentic workflows: TriAgent, IAN, OmicsClaw. Prototypes.
- Google CoDaS: multi-agent biomarker discovery with plausibility checks. Not released.

### Paediatric neuro-oncology specifically
- INFORM/DKFZ functional precision medicine (Cancer Res 2026). Strongest work found.
- NePSTA spatial transcriptomics (Nat Cancer 2025). 4-centre validation.
- St. Jude M-PACT liquid biopsy (Feb 2026). Academic.
- KUDOS Cellular Twins (Finland). Only startup found targeting paediatric oncology AI.
- **No prospective clinical validation** found for any paediatric AI biomarker.

---

## Candidate gaps tested

| # | Gap | Survives? | Reason |
|---|-----|-----------|--------|
| 1 | Composable biological plausibility pipeline | ✓ (narrowed) | Components exist; pipeline does not. Domain expertise is the edge |
| 2 | Paediatric biomarker tools | ✗ | Economic, not technical. Adult tools work. No commercial buyer |
| 3 | Cross-cohort calibration framework | ✗ | Statistics problem. No domain edge |
| 4 | End-to-end biomarker-to-clinic pipeline | ✗ | Being built by $100M+ companies |
| 5 | LLM-augmented interpretation | ✗ | Active prototypes by larger teams |

---

## The surviving gap and its relationship to sub-area A

The one surviving gap — a composable, fail-closed pipeline for checking biological plausibility of AI-discovered biomarker panels — is a domain-specific instance of sub-area A's Gap 3 (composable sanity-check library for AI-generated scientific results).

Both sub-areas converge on the same absence: **no tool systematically checks whether an AI-produced scientific result should be believed.**

- Sub-area A frames it as: AI output → measurement-level sanity checks → verdict.
- Sub-area B frames it as: biomarker panel → biological plausibility checks → verdict.
- The architecture is the same. The checks differ.

---

## What this means for the build

1. **Build the general validation instrument** (sub-area A's recommendation). The biomarker plausibility checks become a module within it, not a separate product.
2. **The biomarker module has the highest domain moat.** Knowing which enrichment checks catch real failures vs. circular validations is bench-scientist knowledge, not engineering knowledge.
3. **Do not build a biomarker discovery tool.** The field is crowded, well-funded, and the statistical integration problem is solved. The gap is downstream: validation, not discovery.
4. **Paediatric neuro-oncology is a use case, not a product.** Use it to test the validation instrument on real data (OpenPedCan), but do not build a paediatric-specific tool. The market is too small.

---

## Key evidence

- "An AI-identified biomarker can look accurate and still fail its biggest test" — Signal Transduction and Targeted Therapy, 2026
- "External validation of biomarker panels — essential for establishing biological and clinical relevance — is still rare" — Briefings in Bioinformatics, May 2026
- AI pathology models take "shortcuts" rather than understanding true biology — ASCO Post, March 2026
- "No single model provides a complete or universally stable biomarker set" — arXiv 2604.05478 (immunotherapy benchmark)
- Calibration collapse at locked thresholds across cohorts — PMID 42753521 (AD two-gene signature)
- SHAP features ≠ biology: no overlap between DE-identified and SHAP-identified genes in multi-omics colon cancer study

---

## Deliverables

| File | Contents |
|------|----------|
| log/B-repos.md | 16 queries, saturation reached. 50+ repos classified |
| log/B-literature.md | 6 PubMed queries, 3 arXiv queries. 25+ papers catalogued with PMIDs/DOIs |
| log/B-commercial.md | 12+ funded companies, job ads, conference signals |
| EXISTS-B.md | What exists: 8 categories from mature platforms to emerging prototypes |
| GAPS-B.md | 5 candidate gaps tested with negative searches. 1 survives (narrowed) |
| OPPORTUNITIES-B.md | Feasibility assessment and build path for surviving gap |
| SUMMARY-B.md | This file |
