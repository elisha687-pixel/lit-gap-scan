# GAPS-B: Candidate gaps in AI × biomarker discovery

---

## Candidate Gap 1: Automated biological plausibility checking for AI-discovered biomarkers

**The claim:** No tool takes a machine-learning-selected biomarker panel and systematically checks whether the features are biologically plausible — against pathway databases, prior knowledge graphs, literature, and known biology.

**Negative search (NS1):**
- Searched: "automated biological plausibility biomarker validation tool AI" across web, repos, literature.
- **Found:**
  - Google's CoDaS (arXiv 2604.14615, v2 Jun 2026, 36 authors mostly Google Research/DeepMind): multi-agent system (Gemini 3.1 Pro + Flash) with **11 deterministic validation checks** (replication, stability, robustness, discriminative signal), critic-defender adversarial debate for leakage/confounding/implausibility, literature-grounded mechanism agent, numeric verification pass, and 5 output-suppression quality gates. Design principle: deterministic code computes, LLMs only interpret. **Architecturally the closest thing found to the intended composable validation pipeline.** However: monolithic (fixed agent topology, domain-specific to wearable tabular data, Section 8 says adapting to new modalities needs manual re-engineering), code "on reasonable request" with proprietary parts excluded, effects modest (max rho 0.252), "no single biomarker replicated in an independent cohort." Not a reusable component — a self-contained pipeline that shares design principles with a generic sanity-check layer.
  - Grit1021/Agentic_AI_platform: g:Profiler + FDR for LLM pathway hypotheses. ACTIVE NICHE.
  - lucid_cd: causal-graph plausibility against TRRUST/ChIP-seq. PAPER ARTIFACT ONLY.
  - PathwayAgent: 14-tool enrichment consensus. ACTIVE NICHE.
  - BioPrism: DE + enrichment + STRING + ML. ACTIVE NICHE.
  - Briefings in Bioinformatics 2026: tested panels against CTD, HMDD, GeneCards, EWAS-ATLAS, g:Profiler. First structured multi-database validation attempt found.
  - arXiv 2506.07591: LLM rubric scoring plausibility 0–5. Prototype.
- **Verdict:** Gap is **narrower than claimed**. Individual components exist (enrichment tools, knowledge-graph overlap checks, LLM scoring). Google's CoDaS demonstrates the architecture — 11 checks, adversarial validation, deterministic computation with LLM interpretation — but is monolithic, domain-locked to wearable tabular data, and not released as a reusable library. What is missing is a **composable, fail-closed pipeline** that chains checks across domains: ML features → enrichment → KG overlap → literature retrieval → plausibility verdict. CoDaS proves the design pattern works; it does not fill the composable-library gap.

**Persistence reason:** The components come from different communities (ML, bioinformatics, NLP). No one has glued them together because the biomarker discovery community solves this by expert judgement, and the AI community treats it as out of scope.

**Who pays:** Pharma biomarker teams who need reproducible justification for regulatory submissions. CROs validating AI-discovered panels. Academic groups publishing biomarker papers who want to avoid desk rejection for lack of biological grounding.

**Assessment:** ✓ SURVIVES (narrowed). The gap is the composable library, not the concept. CoDaS proves the concept works (11 checks, adversarial validation, deterministic computation) but is monolithic and domain-locked. Domain expertise (knowing which checks catch real failures) is an edge, but a thinner one than it was before reading CoDaS properly. The design differentiation is composability: pip-installable checks that chain into any pipeline, versus a monolithic 36-author Google system that needs manual re-engineering per domain. If Google releases CoDaS as a library, the gap narrows further.

---

## Candidate Gap 2: Paediatric oncology-specific biomarker discovery tools

**The claim:** No AI biomarker discovery tool is built for or validated on paediatric tumours. Adult tools are applied ad hoc.

**Negative search (NS2):**
- Searched: "paediatric pediatric oncology biomarker discovery platform tool AI open source" across web, repos, literature, commercial.
- **Found:**
  - OpenPedCan: open-source harmonised multi-omic dataset, 6,000+ tumours, 100+ types. NOT a tool, but data exists.
  - GAIPO: graph AI on CCDI data for paediatric biomarkers. Conference abstract only. Code not confirmed.
  - M-PACT (St. Jude): paediatric brain tumour liquid biopsy classification. Academic.
  - INFORM/DKFZ: functional precision medicine on 81 paediatric solid tumours. Academic.
  - NePSTA: spatial transcriptomics for CNS tumours. 4-centre validation.
  - KUDOS Cellular Twins: only startup found (Finland, pre-commercial).
  - 10 PubMed results total for paediatric brain tumour + AI + biomarker (2024–2026).
- **Verdict:** Gap is **real but persists for economic reasons, not technical ones**. Data exists (OpenPedCan). Methods exist (all adult tools work on paediatric data). The gap persists because paediatric populations are small and commercial returns are limited. No company invests at scale.

**Persistence reason:** Economics. Paediatric oncology has small patient numbers, long development timelines, and limited commercial incentive. Orphan drug economics apply but tools don't attract orphan incentives the way drugs do.

**Who pays:** No clear commercial buyer. Academic grant funders (NCI CCDI, CRUK, DOE). Hospital research groups. This is a **research topic, not a commercial opportunity.**

**Assessment:** ✗ DOES NOT SURVIVE as a buildable gap. The issue is not that no tool exists — it's that adult tools work, the data exists, and the bottleneck is biological expertise applied to paediatric contexts, not a software gap. A "paediatric biomarker tool" that wraps standard methods around OpenPedCan data is a convenience layer, not a gap-filling product.

---

## Candidate Gap 3: Cross-cohort biomarker panel calibration framework

**The claim:** Biomarker panels calibrated on discovery cohorts fail on external cohorts. No tool automates calibration checking and correction across cohorts.

**Negative search (NS3):**
- Searched: "biomarker panel external validation automated cross-cohort calibration tool framework" across web, literature.
- **Found:**
  - CalibrationCurves R package: clustered calibration plots across centres. Published 2025. ACTIVE NICHE.
  - COMBIO (arXiv 2611.09102): automated composite biomarker with locked formula. Calibration slopes 0.69–0.70 in external cohort. Shows the problem but not the solution.
  - AD two-gene signature (PMID 42753521): calibration drift to 0.000 specificity at locked threshold. Honest demonstration of the failure mode.
  - ESMO EBAI framework (Annals of Oncology 2025): recommends multiple calibration metrics. Framework, not a tool.
  - Duke AUC transportability (Nov 2025): extends calibration weighting to AUC. Method, not a tool.
  - Lung cancer RNA study (Cancer Epidemiology etc., 2025): median validation AUC 0.50–0.66 vs discovery 0.62–0.76. Seven recommendations. Not a tool.
- **Verdict:** Gap is **real but narrow and methodological**. The problem is well-documented. CalibrationCurves partially addresses it. The gap is a software engineering problem: automate calibration checking, flag drift, suggest recalibration. It's statistics tooling, not domain expertise.

**Persistence reason:** Statistics problem. The people who discover biomarkers are biologists; the people who build calibration tools are statisticians. Neither builds the pipeline for the other.

**Who pays:** Same as Gap 1 but narrower scope. Pharma and CRO validation teams.

**Assessment:** ✗ DOES NOT SURVIVE for us. It's a real gap but it's a **statistics/engineering problem against better-resourced teams** (the same companies doing clinical trials). No domain edge. And it's narrower than Gap 1.

---

## Candidate Gap 4: End-to-end biomarker-to-clinical-use pipeline

**The claim:** No pipeline takes an AI-discovered biomarker from discovery through biological validation, external validation, clinical validation, and regulatory preparation.

**Negative search (NS4):**
- **Did not need a formal search.** The commercial scan (log/B-commercial.md) already answers this:
  - Tempus ($1.59bn revenue): does exactly this
  - Guardant ($302M Q1): does exactly this for liquid biopsy
  - Zephyr AI ($111M Series A): building this with Lilly backing
  - StratifAI (€12.5M): building this for breast cancer
  - Aignostics (Series B): building this with Bayer
- **Verdict:** Gap ✗ DOES NOT SURVIVE. This is being built by companies with capital ($100M+), data access (millions of patients), and regulatory expertise. A solo builder cannot compete.

**Persistence reason:** N/A — it's being built by well-funded incumbents.

**Who pays:** N/A.

**Assessment:** ✗ DOES NOT SURVIVE. Not a gap — it's a funded commercial activity.

---

## Candidate Gap 5: LLM-augmented biomarker biological interpretation

**The claim:** LLMs could automate the biological interpretation step (pathway analysis, literature grounding, mechanism hypotheses) that is currently done by experts.

**Negative search (NS5):**
- Already covered in NS1 and repos scan:
  - TriAgent (arXiv 2510.16080): multi-agent biomarker discovery with literature grounding.
  - IAN (NIH-NEI): multi-agent LLM enrichment for omics.
  - agentic_proteomics: LLM hypothesis generation from proteomics.
  - OmicsClaw: 88 agent skills for multi-omics.
  - Google CoDaS: multi-agent with Mechanism agent.
  - arXiv 2506.07591: LLM rubric for plausibility scoring.
- **Verdict:** Gap is ✗ DOES NOT SURVIVE. Multiple prototypes exist and larger teams (Google, NIH, academic groups, OmicsClaw) are actively building. This is an ML-engineering problem against better-resourced teams.

**Persistence reason:** N/A — actively being built.

**Who pays:** N/A.

**Assessment:** ✗ DOES NOT SURVIVE for us. The engineering is happening. Domain expertise gives no edge over LLM engineers with access to the same databases.

---

## Summary

| Gap | Survives? | Reason |
|-----|-----------|--------|
| 1. Composable biological plausibility pipeline | ✓ SURVIVES (narrowed) | Components exist; pipeline does not. Domain expertise is the edge |
| 2. Paediatric biomarker tools | ✗ | Economic, not technical. Adult tools work. Research topic, not tool gap |
| 3. Cross-cohort calibration framework | ✗ | Real but statistics problem. No domain edge |
| 4. End-to-end biomarker-to-clinic | ✗ | Being built by $100M+ companies |
| 5. LLM-augmented interpretation | ✗ | Active prototypes by larger teams |

**One gap survives: a composable, fail-closed biological plausibility pipeline for AI-discovered biomarker panels.** And it overlaps directly with sub-area A's surviving Gap 3 (composable sanity-check library).
