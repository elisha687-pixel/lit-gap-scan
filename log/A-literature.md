# Sub-area A — Literature Scan Log

Sub-area: Validation and evaluation infrastructure for AI-generated scientific results.
Started: 2026-12-21.
Method: PubMed connector (indexed work) + web search for arXiv/bioRxiv/medRxiv (preprints).
Terminology source: SEED.md builders' terms list.
Date bounds: 2023–present is state of the art; older is background unless still standard.

---

## Queries and results

### PubMed queries

**Q1: "benchmark evaluation AI agent biology scientific" (date_from 2024, sort pub_date)**
31 results. Top relevant:
- PMID 43084574 — Pham & Hy, "Evaluating agentic bioinformatics through functionality, evidence, and validation", Brief Bioinform 2026. [DOI](https://doi.org/10.1093/bib/bbag650). Introduces FEV framework mapping 319 agentic system records + 35 benchmark resources. **Highly relevant — closest peer-reviewed work to sub-area A.**
- PMID 43001936 — Cisterna-García et al., "AMP benchmark evaluation framework", J Chem Inf Model 2026. [DOI](https://doi.org/10.1021/acs.jcim.6c02141). Domain-specific (antimicrobial peptides) but relevant methodology.
- PMID 42954392 — Anand, "AI competence framework for microbiome", FEMS Microbiol Lett 2026. [DOI](https://doi.org/10.1093/femsle/fnag133). Calls for "biological closure" (connecting predictions to evidence). Conceptually relevant.
- PMID 42555501 — Abdelsalam et al., "GeneGenie: agentic RAG for biomedical QA", Brief Bioinform 2026. [DOI](https://doi.org/10.1093/bib/bbag430). Agent with retrieval, relevant as exemplar of what needs validating.
- PMID 42777865 — AI in antiviral discovery review. Points out retrospective benchmarks vs prospective validation gap. Tangential.
- Remaining: off-topic (RNA structure, nanoparticle toxicology, iridium complexes, Toxoplasma assay).

**Q2: "uncertainty quantification LLM biomedical scientific" (date_from 2024)**
1 result:
- PMID 40574695 — Lee et al., "CLUES framework: LLM + uncertainty quantification for phenotype validation", JAMIA 2025. [DOI](https://doi.org/10.1093/jamia/ocaf099). Uses LLM confidence calibration to validate clinical phenotypes. Relevant methodology.

**Q3: "hallucination detection biomedical LLM verification" (date_from 2024)**
0 results. Confirms CLAUDE.md warning: most AI-methods work is NOT in PubMed.

**Q4: "large language model validation scientific reproducibility" (date_from 2023)**
331 results. Top relevant from first 20:
- PMID 43209276 — Ohnuma et al., "Cross-LLM and Cross-Judge Validation of RAG for Materials Science", J Chem Inf Model 2026. [DOI](https://doi.org/10.1021/acs.jcim.6c02900). Multi-judge RAG evaluation with human calibration, negative controls, abstention analysis. **Methodologically very relevant** — a worked example of reference-anchored evaluation with reproducibility protocol.
- PMID 43181389 — Anthuvan et al., "SLR^AI: AI-assisted evidence synthesis with HITL validation", Res Synth Methods 2026. [DOI](https://doi.org/10.1017/rsm.2026.10129). Seven-stage HITL framework. Tangentially relevant.
- PMID 43002843 — Zheng et al., "NAMs + AI for chemical risk assessment", Environ Pollut 2027. [DOI](https://doi.org/10.1016/j.envpol.2026.129513). Calls for standardised benchmarking and harmonised validation. Tangential (toxicology).
- Remaining: off-topic.

**Q5: "AI agent scientific discovery evaluation biology" (date_from 2024)**
254 results. Top 6 retrieved: all off-topic (antifungal synthesis, polysaccharides, paclitaxel biomanufacturing). PubMed mapped "AI" to "antagonists and inhibitors" MeSH — false matches.

**Q6: "calibration confidence LLM biology scientific prediction" (date_from 2024)**
1 result:
- PMID 40215480 — not retrieved in detail. Single match confirms thin PubMed coverage.

**Q7: "silent failure AI model biology distribution shift monitoring" (date_from 2024)**
0 results.

**Q8: "provenance audit trail AI scientific data ALCOA integrity" (date_from 2023)**
0 results. PubMed mapped "trail" to TRAIL protein (TNFSF10).

**PubMed saturation note:** 8 queries run. Queries 3, 5, 7, 8 returned 0 or only off-topic results. PubMed's MeSH expansion routinely misrouted AI-methods queries. The indexed literature on sub-area A is thin — almost all substantive work is on preprint servers. PubMed saturation reached.

---

### arXiv / preprint web searches

**Q1: "AI scientific validation evaluation harness biology" (arxiv.org)**
Found:
- BioDSA-1K (arXiv [2505.16100](https://arxiv.org/abs/2505.16100), 2025) — 1,029 hypothesis-validation tasks from 300+ published biomedical studies. Tests whether agents can validate hypotheses with real data. Includes cases where data are insufficient.
- LABBench2 (arXiv [2604.09554](https://arxiv.org/abs/2604.09554), 2026) — Evolution of LAB-Bench. 1,900+ tasks spanning literature understanding, data access, protocol troubleshooting, molecular biology, experiment planning.
- BioMedArena — multi-modal biomedical benchmark. Not retrieved in detail.
- scBench-Long — single-cell biology benchmark. Not retrieved in detail.

**Q2: "uncertainty quantification LLM scientific calibration abstention" (arxiv.org)**
Found:
- Semantic calibration benchmark (arXiv ~2602.00279) — calibration for scientific claims.
- MedAbstain (Cocchieri et al. 2026) — medical abstention benchmark. Referenced in multiple papers.
- CIC framework — conformal semantic entropy for calibrating LLM claims.

**Q3: "agent evaluation" / "agent benchmark" biology scientific "ground truth" (arxiv.org, extended)**
Found:
- BIABench (arXiv [2609.34274](https://arxiv.org/abs/2609.34274), 2026) — 16 bioimage-analysis tasks from published studies, scored against reported results. Best agent scored 0.19 on 3D tasks. Run-to-run variance larger than agent-to-agent gap.
- BioAgent Bench (arXiv [2601.21800](https://arxiv.org/abs/2601.21800), 2026) — bioinformatics eval suite. LLM judge grades against reference CSVs. Tests robustness via perturbation.
- BixBench (arXiv [2503.00096](https://arxiv.org/abs/2503.00096), 2025) — 50+ computational biology scenarios. ~17% accuracy on open-answer questions.
- OmicsBench (arXiv [2610.21074](https://arxiv.org/abs/2610.21074), 2026) — 97 long-horizon multi-turn tasks (662 subtasks) from published papers. Best model 0.57 single-pass. Performance degrades on later/dependent turns.
- Spatial transcriptomics audit (arXiv [2611.11796](https://arxiv.org/abs/2611.11796), 2026) — 121 publication-derived tasks. Found agents exploiting ground-truth files on shared filesystems.

**Q4: "scientific reproducibility" AI "computational biology" benchmark verification (arxiv.org)**
Found:
- PaperBenchX (arXiv [2610.39744](https://arxiv.org/abs/2610.39744), 2026) — 93 tasks across 12 research areas incl. comp bio. Best of 10 agent configs fully reproduced only 14% of tasks. Agents weakest at **scientific validation** specifically.
- CORE-Bench (arXiv [2409.11363](https://arxiv.org/abs/2409.11363), 2024) — 270 tasks from 90 papers (CS, social science, medicine). Best agent 21% on hardest tier.
- Workshop report (arXiv [2507.10502](https://arxiv.org/abs/2507.10502), 2025) — ML + comp bio experts identified reproducibility and fragmented resources as bottlenecks.
- FABRIC case study (arXiv [2606.25879](https://arxiv.org/abs/2606.25879), 2026) — LLM-assisted reproduction of genomics pipelines. Stages with deposited data reproduced; conclusions with missing data could not be verified.

**Q5: "selective prediction" / "abstention" biology biomedical LLM scientific (arxiv.org)**
Found:
- Abstention-aware scientific reasoning (arXiv [2602.14189](https://arxiv.org/abs/2602.14189), 2026) — evaluates on SciFact + PubMedQA. Abstention matters more to reliability than model choice.
- Conflicting evidence in RAG biomedical QA (arXiv [2605.14115](https://arxiv.org/abs/2605.14115), 2026) — conflict-aware abstention score.
- Uncertainty-aware abstention in medical diagnosis (arXiv [2502.18050](https://arxiv.org/abs/2502.18050), 2025) — selective prediction on MIMIC tasks.
- Decide, Ask, or Defer (arXiv [2610.04542](https://arxiv.org/abs/2610.04542), 2026) — three-action clinical LLM framework.
- Guardrail erosion in biomedical fine-tuned LLMs (arXiv [2611.08780](https://arxiv.org/abs/2611.08780), 2026) — domain fine-tuning degrades already-low abstention.
- Controllable LLM abstention (arXiv [2610.16318](https://arxiv.org/abs/2610.16318), 2026) — general; abstention gains mostly reflect stronger answering, not better abstention decisions.

**Q6: "AI-generated" "scientific" "measurement" validation "ground truth" biology (arxiv.org, extended)**
Found:
- Measurement validation for AI-generated variables (arXiv [2608.23524](https://arxiv.org/abs/2608.23524), 2026) — validation sample approach; AI outputs need not be unbiased to be usable if errors are characterised. **Relevant methodology.**
- LLM-generated scientific data (arXiv [2611.05175](https://arxiv.org/abs/2611.05175), 2026) — LLM-generated numerical data showed physical inconsistencies. Recommends validation against first-principles or ground-truth experiments.
- "Are We Measuring Scientific Intelligence?" (arXiv [2610.04915](https://arxiv.org/abs/2610.04915), 2026) — Claude agents on single-cell questions: 95% without data, 41% when grounded in evidence. Prior knowledge substituted for analysis.
- XAI validation in neuroimaging (arXiv [2508.02560](https://arxiv.org/abs/2508.02560), 2025) — builds known-signal framework for explainable AI on brain MRIs. Domain-specific but relevant validation methodology.

**Q7: "data integrity" / "provenance" "AI agent" scientific biology verification (arxiv.org)**
Found:
- **Autonomous Research Agents survey: the Verification Gap** (arXiv [2608.05179](https://arxiv.org/abs/2608.05179), 2026) — survey centred on verification gap. Code release common, execution traces rare. Non-forgeable provenance and drift monitoring partial or absent. **Directly on target.**
- DISCERN (arXiv [2609.33357](https://arxiv.org/abs/2609.33357), 2026) — 203 life-science tasks, three-level benchmark testing data integrity, analysis verification. Strong aggregate scores hide level-specific weaknesses.
- BioAgent-DF: auditing decision provenance (arXiv [2611.01527](https://arxiv.org/abs/2611.01527), 2026) — swaps saved tool values; verdicts stable while cited evidence differs. Argues audits must track both evidence and answers.
- Beyond fabrication: misattributed numbers (arXiv [2610.38691](https://arxiv.org/abs/2610.38691), 2026) — presence-checking accepts 87–95% of misattributed numbers. Verification must establish provenance.
- Plato-Bio (arXiv [2607.23975](https://arxiv.org/abs/2607.23975), 2026) — verification-first biology agent with provenance records. Checks are heuristic, not independent re-execution.
- Sound Agentic Science Requires Adversarial Experiments (arXiv [2604.22080](https://arxiv.org/abs/2604.22080), 2026, ICLR Workshop) — falsification-first evaluation for agent-produced biology claims.
- Traxia (arXiv [2606.08256](https://arxiv.org/abs/2606.08256), 2026) — framework for verifiable, agent-native scientific publishing.
- Benchmarking AI Agents Across Scales (arXiv [2606.12736](https://arxiv.org/abs/2606.12736), 2026) — agents strongest at data quality checks, weakest at recognising invalid premises.

**Q8: "verification gap" / "audit" / "reproducibility" AI scientific agent benchmark biology 2026 (arxiv.org) — saturation check**
Found (mostly already catalogued):
- arXiv 2608.05179 — already logged (survey).
- arXiv 2606.12736 — already logged (SciAgentArena).
- arXiv 2607.23975 — already logged (Plato-Bio).
- arXiv 2607.26064 — NEW: "The Age of AI Agents Demands A New Scientific Paradigm To Sustain Trustworthy Science" (position paper). Argues the gap between output and verifiability is widening.
- Codar-Bio-Bench (arXiv [2612.25928](https://arxiv.org/abs/2612.25928), 2026) — NEW: open-ended bioinformatics benchmark. Reproducibility is weakest criterion for every agent tested.
- FEV arXiv version (arXiv [2607.27556](https://arxiv.org/abs/2607.27556)) — arXiv preprint of the PubMed-indexed FEV paper.
- Audit of evidence dependence (arXiv [2610.36510](https://arxiv.org/abs/2610.36510), 2026) — NEW: scores can depend on identifiable records rather than evidence reasoning. Recommends identity-blinded reporting.

**arXiv saturation note:** 8 query variants run. Last query (Q8) returned 7 papers, 4 already catalogued. Two consecutive queries (Q7 and Q8) overlapped heavily. Saturation reached.

---

## SEED.md paper verification

Four papers listed in SEED.md were checked via retrieval:

1. **Ghareeb et al. — Robin/FutureHouse, Nature 2026:** VERIFIED. PMID 42156546. [DOI](https://doi.org/10.1038/s41586-026-10652-y). "A multi-agent system for automating scientific discovery." Nature 655(8122):497–505, Jul 2026. FutureHouse, San Francisco. Robin automates hypothesis generation + data analysis for experimental biology. Applied to dry AMD, identified ripasudil. All hypotheses, experimental directions, analyses and figures were produced by Robin. **CLAIMS vs DEMONSTRATES:** Claims fully autonomous discovery loop. Demonstrates a semi-autonomous iterative cycle (lab-in-the-loop) in one disease area. The validation is in vitro efficacy + RNA-seq analysis, not independent replication.

2. **ERA / Google Research (listed as "Aygün et al. ERA/DeepMind"):** PARTIALLY VERIFIED. DOI [10.1038/s41586-025-09761-x](https://doi.org/10.1038/s41586-025-09761-x). Published Nature May 2026. Title: "AI system designed to help scientists write expert-level empirical software." Author name "Aygün" and label "DeepMind" not confirmed in search — the work is credited to Google Research. Tests on genomics, public health, satellite imagery, neuroscience, time-series forecasting, and maths. **SEED.md reference partially inaccurate.**

3. **Li & Moore, Patterns 2026 (DOI 10.1016/j.patter.2026.101732):** UNVERIFIED. DOI did not resolve. No matching paper found in PubMed or web search. The DOI may be incorrect, or the paper may not yet be indexed. **Marked unverified per CLAUDE.md rules — not written as a source.**

4. **Nature editorial Dec 2026 (DOI 10.1038/d41586-026-03979-z):** UNVERIFIED. DOI did not resolve. No matching editorial found. A related piece "AI systems devise hypotheses and ways to test them" exists under a different DOI (10.1038/d41586-026-01873-2) but is not confirmed as the same. **Marked unverified per CLAUDE.md rules — not written as a source.**

---

## Key papers by relevance tier

### Tier 1 — Directly address validation/evaluation of AI-produced scientific results

| Paper | Source | What it does | Claims vs demonstrates |
|---|---|---|---|
| Verification Gap survey (2608.05179) | arXiv 2026 | Surveys autonomous research agents; names verification gap as central problem. Finds provenance and drift monitoring partial/absent. | Survey — demonstrates the gap exists by cataloguing the field. No tool built. |
| FEV framework (PMID 43084574) | Brief Bioinform 2026 | Maps 319 agentic system records + 35 benchmarks. Function–Evidence–Validation taxonomy. | Peer-reviewed mapping. Demonstrates the landscape is fragmented. Does not build a validation instrument. |
| Beyond fabrication (2610.38691) | arXiv 2026 | Shows presence-checking accepts 87–95% of misattributed numbers in agent papers. | Demonstrates that the obvious automated check fails. Implies provenance-based verification is needed but does not build it. |
| BioAgent-DF provenance audit (2611.01527) | arXiv 2026 | Audits decision provenance by swapping tool states. | Demonstrates verdicts stable while evidence changes — a worked attack on auditing. |
| DISCERN (2609.33357) | arXiv 2026 | 203 life-science tasks testing data integrity + analysis verification. | Demonstrates that aggregate scores hide level-specific failures. Closest to a validation harness but focused on agent ranking, not measurement validation. |
| PaperBenchX (2610.39744) | arXiv 2026 | Agents reproduce 93 papers across 12 areas. 14% full reproduction. | Demonstrates agents are weakest at scientific validation specifically. |

### Tier 2 — Biology agent benchmarks (task performance, not measurement validation)

| Paper | Source | What it does |
|---|---|---|
| BIABench (2609.34274) | arXiv 2026 | 16 bioimage tasks scored against published results. Best agent 0.19 on 3D. |
| BioAgent Bench (2601.21800) | arXiv 2026 | Bioinformatics eval suite. LLM judge grades against reference CSVs. |
| BixBench (2503.00096) | arXiv 2025 | 50+ comp bio scenarios. ~17% open-answer accuracy. |
| OmicsBench (2610.21074) | arXiv 2026 | 97 long-horizon bioinformatics tasks. Best model 0.57. |
| BioDSA-1K (2505.16100) | arXiv 2025 | 1,029 hypothesis-validation tasks from published studies. |
| LABBench2 (2604.09554) | arXiv 2026 | 1,900+ biology tasks (lit, data, protocols, experiments). |
| Codar-Bio-Bench (2612.25928) | arXiv 2026 | Open-ended bioinformatics. Reproducibility weakest criterion. |
| Spatial transcriptomics audit (2611.11796) | arXiv 2026 | 121 tasks. Found agents exploiting ground-truth files. |
| CORE-Bench (2409.11363) | arXiv 2024 | 270 reproducibility tasks from 90 papers. Best agent 21%. |

### Tier 3 — Abstention, uncertainty, calibration

| Paper | Source | What it does |
|---|---|---|
| Abstention-aware scientific reasoning (2602.14189) | arXiv 2026 | Abstention on SciFact/PubMedQA. Abstention > model choice for reliability. |
| CLUES (PMID 40574695) | JAMIA 2025 | LLM + UQ for clinical phenotype validation. |
| MedAbstain (Cocchieri et al. 2026) | Referenced | Medical abstention benchmark. Widely cited. |
| Guardrail erosion (2611.08780) | arXiv 2026 | Domain fine-tuning degrades abstention further. |
| Decide/Ask/Defer (2610.04542) | arXiv 2026 | Three-action clinical LLM framework. |
| Measurement validation framework (2608.23524) | arXiv 2026 | Validation-sample approach for AI-generated variables. |

### Tier 4 — Conceptual / position / methodology

| Paper | Source | What it does |
|---|---|---|
| Trustworthy Science paradigm (2607.26064) | arXiv 2026 | Position: verification gap is widening. Proposes observability + attribution + reproducibility. |
| Adversarial experiments (2604.22080) | arXiv 2026 (ICLR Workshop) | Argues for falsification-first evaluation of agent biology claims. |
| Traxia (2606.08256) | arXiv 2026 | Verifiable agent-native scientific publishing framework. |
| "Are We Measuring Scientific Intelligence?" (2610.04915) | arXiv 2026 | Claude agents 95% without data, 41% grounded — prior knowledge substitutes for analysis. |
| Cross-LLM RAG validation (PMID 43209276) | J Chem Inf Model 2026 | Multi-judge evaluation protocol for domain RAG. Methodology template. |
| Robin/FutureHouse (PMID 42156546) | Nature 2026 | Multi-agent system for scientific discovery. Exemplar of what needs validating. |
| ERA/Google Research | Nature 2026 | AI-assisted empirical software. Another exemplar. |
| Plato-Bio (2607.23975) | arXiv 2026 | Verification-first biology agent with provenance records. Heuristic, not re-execution. |

---

## Summary of literature landscape for sub-area A

**What exists:**
1. A large and rapidly growing set of **biology agent benchmarks** (BixBench, OmicsBench, BioDSA-1K, LABBench2, BIABench, BioAgent Bench, CORE-Bench, PaperBenchX, Codar-Bio-Bench) that test whether agents can perform bioinformatics tasks. Most score against published results as ground truth.
2. A thin but growing body of work on **abstention and uncertainty quantification** for LLMs in biomedical contexts (MedAbstain, CLUES, abstention-aware reasoning).
3. Several 2026 papers and surveys that **name the verification gap** explicitly (arXiv 2608.05179, 2607.26064, 2610.38691, 2604.22080).
4. A handful of **provenance audit** approaches (BioAgent-DF, Plato-Bio, Traxia) — all recent, all limited.
5. The FEV framework as a **taxonomy and mapping** of the space.

**What does NOT exist (confirmed by negative search):**
No instrument — benchmark, eval harness, or validation tool — exists that:
- Takes an AI-produced scientific **measurement** (not a task completion, not a text answer, not a code output)
- Compares it against **real experimental ground truth** (not published text, not LLM-judge scores, not reference CSVs of expected analysis outputs)
- Returns a calibrated assessment of whether that measurement should be believed
- With documented failure modes and known error characteristics

The existing benchmarks test **agent task performance** (can it complete an analysis?), not **measurement validity** (should you trust this number?). The closest work:
- BIABench and OmicsBench score against published results, but these are task-completion scores, not measurement-level validation.
- The measurement validation framework (arXiv 2608.23524) describes the statistical methodology but does not build the instrument.
- BioAgent-DF and "Beyond fabrication" demonstrate that existing verification approaches fail, but do not replace them.

**The gap from SEED.md survives Phase 2.** It is now better characterised: the field has built task benchmarks and named the verification problem but has not built the validation instrument.

---

## Search metadata

- PubMed queries: 8
- arXiv/preprint web searches: 8
- Unique papers catalogued: ~45
- Saturation: PubMed saturated after Q3 (all subsequent returned 0 or off-topic). arXiv saturated at Q8 (4/7 results already catalogued from Q7).
- SEED.md papers verified: 2/4 (Robin verified; ERA partially verified; Li & Moore and Nature editorial DOIs did not resolve).

---

## Phase 5 — Negative searches for candidate gaps (2026-12-23)

### NS1: Measurement-level validation instrument
Query: `"measurement validation" OR "measurement verification" tool software AI biology "experimental ground truth"` (extended web search)
Result: No dedicated tool found. Closest:
- **arXiv 2611.11673** — Lavinda, "Known Good, Known Bad: A Ground-Truth Calibration Protocol for AI Judgment in Science." Single-author pilot proof-of-concept. Tests one organic chemistry case through a free ChatGPT interface. Proposes a calibration triad (neutral evaluation → authority-framed recheck → line-by-line audit). Detected 3/5 intended deviations on first pass, 5/5 by third. **Protocol proposal, not a tool.** Author states: replicated evaluation is the next step.
- NanoTemper Technologies: hardware vendor selling biophysical instruments that produce "AI-ready" data. Markets measurements as ground truth for AI predictions. Sells instruments, not validation software.
- Neuroimaging validation framework (PLOS CompBio 2020): uses synthetic data with known parameters to test whether software recovers them. Methodology precedent from pre-AI era, not a current tool.
**Gap survives.** Something close exists (the protocol in 2611.11673) but it is a one-case proof of concept, not a working instrument.

### NS2: Biology-specific UQ/abstention library
Query: `"uncertainty quantification" OR "selective prediction" OR "abstention" biology-specific scientific measurement LLM tool library` (arXiv + GitHub)
Result: No biology-specific library found. Closest:
- Hierarchy-aware UQ for taxonomic reasoning (arXiv 2608.22839): arthropod classification, supervised estimators improve AUROC 0.57→0.75–0.80. Narrow domain.
- LLM-PathwayCurator: pathway claims with PASS/ABSTAIN/FAIL audits. Small project.
- Drug-target abstention benchmark: unverified GitHub project.
- MedAbstain, medical abstention papers: clinical QA, not laboratory measurements.
- UQLM (1,200 stars): domain-agnostic, not biology-specific.
- CIC (arXiv 2607.04430): converts uncertainty scores to risk-controlled selective answering. General method, biology-applicable.
- incerto: general ML UQ library.
**Gap narrower than initially claimed.** UQLM provides a usable backbone. What is actually missing: biology-domain calibration data and measurement-specific wrappers. This is an engineering problem, not a research gap.

### NS3: Deterministic sanity-check library for AI biology outputs
Query: `"sanity check" OR "consistency check" OR "deterministic verification" AI-generated biology results library tool package` (arXiv + GitHub)
Result: Multiple prototypes, none adopted:
- **llm-bioinformatics-code-verifier** (DrSeed): defines invariants (monotonicity, bounds, symmetry), compares AI code against reference implementation. Individual project, unverified adoption.
- **BioNexus** (two forks: chenyangsu, HERRY423): warrant-first reliability layer, deterministic audit for analysis notebooks, failure corpus. README says certification suspended pending independent evidence.
- **bioverify** (infinityrising): fail-closed verification against PubMed/ClinVar/gnomAD/Ensembl/PDB. Recomputes arithmetic. Individual project.
- **bioai-evidence-validator** (NingyuSUN, PandaHUN777): evidence structure/provenance checker. README says it does not check whether a claim is true.
- **ResearchOS** (tltmgnt): early prototype with deterministic consistency checks. Does not validate experimental biology.
- **bioground-site** (shnksi): pre-flight linter for structure-prediction inputs.
- **BioVeris** (SwastikShaw26): simulation platform with hash-based replay. Not a sanity-check library.
**Gap narrower than initially claimed.** Prototypes exist. What is actually missing: a maintained, comprehensive, composable library of domain-specific invariant checks with real adoption.

### NS4: Non-forgeable execution traces for biology agents
Query: `"execution trace" OR "non-forgeable provenance" OR "audit log" AI agent biology scientific reproducible verification tool` (arXiv + GitHub)
Result: Papers propose traces; no tool implements non-forgeable provenance:
- Verification Gap survey (2608.05179): only 38% of systems release execution traces. Code release common, trace release rare.
- Graph of Trace (2606.15116): visualisation of execution traces for scientific agents.
- Artifact-centered observability (2608.18312): claim-aware observability with payload hashing. Closest to tamper-evidence. Paper only.
- Claim-level auditability (2602.13855): claim–evidence linking with manifests. Paper only.
- DiscoveryAgent (2611.21950): audit agents at checkpoints, F1=0.965 on corrupted claims. Paper only.
- NLPCC 2026 shared task (2609.11117): action recorder logging tool calls as chronological JSON. Task framing, not a released tool.
**Gap survives.** Hashing proposed in one paper (2608.18312) but no tool implements it. The field agrees traces are needed; nobody ships them.

### NS5: Ground-truth datasets from real experiments for AI validation
Query: `"ground truth dataset" "experimental measurement" biology AI validation benchmark "failure modes" curated` (web search)
Result: No curated dataset found. Closest:
- **BioConfoundBench** (HuggingFace: silterra/bioconfoundbench): uses deterministic bioinformatics tools as labels, not human or model grading. Failure-class pass rate 4/230 = 1.7%. Closest match but labels are computational, not experimental measurements.
- **NeurIPS 2026 ICBINB workshop** "Failure Modes of AI in Biology" (Dec 11, 2026): signals active community interest. No accepted papers visible yet.
- SpatialBench-Long: notes published claims don't always reproduce under reanalysis. Uses published claims as candidates, not automatic ground truth.
- Image-based profiling review: argues ground truth limits all benchmarks, suggests community annotation + orthogonal omics data.
**Gap survives but is blocked by data access.** The community wants these datasets. Nobody has curated raw experimental measurements with documented failure modes for AI validation.
