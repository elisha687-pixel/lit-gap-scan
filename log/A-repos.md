# Sub-area A — Repository Landscape Log

Sub-area: Validation and evaluation infrastructure for AI-generated scientific results.
Started: 2026-12-21.
Method: Web search (GitHub domain-restricted) — `gh` CLI not available on this machine.
Repo verification: browser visits to key repos for stars, commits, licence.
Terminology source: SEED.md builders' terms list.

---

## Queries and results

### Q1: `"evaluation harness" scientific biology biomedical LLM` (GitHub)
Returned ~10 results. Key finds: howon52/llm-biomed-faithfulness, coco11563/BioHarness_Eval_Framework, EleutherAI/lm-evaluation-harness (+ OpenBioML fork), tajudeenn/ai-code-evaluation-harness, Udit013/biomed-llm-peft.

### Q2: `AI scientific benchmark validation biology 2024 2025` (GitHub)
Returned ~10 results. Key finds: subinium/Awesome-Scientific-LLM-Benchmarks, yuema137/scientific-eval-environments, Tencent-Hunyuan/HyBioBench, HKUST-KnowComp/Awesome-LLM-Scientific-Discovery, jang1563/LabCraft-Eval.

### Q3: `"uncertainty quantification" LLM scientific biology` (GitHub)
Returned ~10 results. Key finds: cvs-health/uqlm (JMLR 2026), MolecularAI/uq4dd, smartyfh/LLM-Uncertainty-Bench, zlin7/UQ-NLG, EdinburghNLP/awesome-hallucination-detection.

### Q4: `"agent evaluation" scientific research biology benchmark` (GitHub)
Returned ~10 results. Key finds: SEEK-Bio/DogmaBench, sualehalam/conformational-protein-interface, yuema137/scientific-eval-environments (again), westlake-autolab/BioKGBench, RDI-Foundation/awesome-agent-benchmarks.

### Q5: `"selective prediction" OR "abstention" LLM biology scientific` (GitHub)
Returned ~10 results. Key finds: raja-aiml/llm-abstention-research (JCDL '26), Tharun2908/mistral-medqa-abstention, ybaeus/abstain-dti, mariam-elelidy/Coverage-Abstention-Trade-offs-in-Selective-Prediction. No dedicated biology-LLM selective-prediction tool found.

### Q6: `"reproducibility" "AI" "scientific" framework verification 2024 2025` (GitHub)
Returned ~10 results. Key finds: mmint-lab/VERA, ValiChord/ValiChord, SOfTwareAiLab/awesome-se4ai4sci (lists CORE-Bench, REPRO-Bench), karan-sharma-aiml/ReproProof, szuananwar/ai-assisted-reproducibility-bssw.

### Q7: `"ground truth" dataset benchmark biology biomedical AI validation` (GitHub)
Returned ~10 results. Key finds: bioMate-AI/realbio-benchmark, irliampa/ClawBio, sayaneshome/bio-rl-environments, sammargolis/DrugTargetWorld, sammargolis/DrugTargetBench, Groundtruth-Data/Groundtruth-Data, sigrun-may/biomedical-data-generator.

### Q8: `"silent failure" OR "distribution shift" LLM scientific biology` (GitHub)
Returned ~10 results. Key finds: zuhalsicim/invaria, mustafasemi-ai/jevlike, Chinmay258/silent-failure-detection, microsoft/distribution-shift-latent-representations. Thin intersection between LLM silent failure and biology.

### Q9: `"provenance" OR "audit trail" AI scientific results biology verification` (GitHub)
Returned ~10 results. Key finds: HERRY423/BioNexus, infinityrising/bioverify, tltmgnt/ResearchOS, rotsl/biotrace, Eldergenix/Plato fork, YichuanAlex/BioDiscovery-3CA. Most do lineage/hashing, none validate the biology itself.

### Q10: `"ALCOA" OR "data integrity" AI laboratory scientific` (GitHub)
Returned ~10 results. Key finds: JAIdamodharan/LabOpsInsight, legruiz25/pharma-qc-analytical-validation-agents, kimbo128/aisig. All small projects. No widely adopted ALCOA+ tool for AI-driven labs.

### Q11: `"model monitoring" OR "verification layer" scientific biology LLM agent` (GitHub)
Returned 6 results. Key finds: ombharatiya/litmuz-agent (claim-level verification, MCP-native), xuyanqiu112/agent-verification-layer, DrSeed/llm-bioinformatics-code-verifier.

### Q12: `"human-in-the-loop" validation AI biology scientific measurement` (GitHub)
Returned ~10 results. Key finds: Omiii-215/SciLoop, mathesis-papers/human-in-the-loop-automated-research, UFerminJamie/HistoLoop.

### Q13: `LAB-Bench OR BixBench OR SciCode biology AI agent benchmark` (GitHub)
Returned ~10 results. Key finds: Future-House/LAB-Bench (verified), Future-House/BixBench (verified). SciCode not found as own repo. LABBench2 mentioned as 2026 successor.

### Q14: `"calibration" "LLM" "biomedical" OR "biology" OR "scientific" confidence` (GitHub)
Returned ~10 results. Key finds: pietromarcogallo/Conformal_Biomedical_LLM, molgorithmo/confidence-calibration, gbadedata/variant-calling-calibration-benchmark, triantafylliagiora/protein-function-calibration, microsoft/POLAR.

### Q15: `"hallucination" detection biomedical scientific biology fact-checking` (GitHub)
Returned ~10 results. Key finds: mitmedialab/medical_hallucination, ccavaliere1/CER-Fact-Checking, gianlucasb/hallucinator, mohamedab08/Medical-FactCheck-Audit, davidedm26/med-fact-check.

### Q16: `"wet lab" OR "experimental validation" AI agent benchmark biology` (GitHub)
Returned ~10 results. Key finds: kling01/biobench, UniPat-AI/SPU, shiyegao/TadA-Bench, latchbio/biosecbench-function. Most use retrospective data, not live lab execution.

### Q17: `"CORE-Bench" OR "REPRO-Bench" OR "CompBioBench" OR "BioBasicsBench"` (GitHub)
Returned ~10 results. Key finds: siegelz/core-bench (verified ~18 stars), Genentech/compbiobench-runner (verified ~24 stars). BioBasicsBench listed as closed access. REPRO-Bench: no repo found.

### Q18: `"scientific integrity" OR "result verification" AI agent biology tool 2025 2026` (GitHub)
Returned ~10 results. Key finds: Kayariyan28/ctxbio, fraware/verified-science-agent, natnew/SciVerify, andyed/science-agent. All small prototypes.

### Q19 (saturation test): `"scientific claim verification" OR "claim checking" biology AI LLM 2024 2025 2026` (GitHub)
Returned ~10 results. Mostly already-found repos (litmuz-agent, bioverify) plus RAG-on-SciFact student projects. **1 new substantial find:** NimunB/scientific-claim-verifier.

### Q20 (saturation test): `"AI measurement" validation biology "ground truth" harness benchmark eval` (GitHub)
Returned ~10 results. Mostly already-found repos (LabCraft-Eval, latchbio/biosecbench-function). **1 new find:** Frankl1sales/sinan-llm-eval (psychometric eval of LLMs, not biology-measurement specific).

**Saturation reached:** Q19 and Q20 each returned ≤1 repo not already in this log. Stopping search.

---

## Classified repositories

### ACTIVE AND ADOPTED

**EleutherAI/lm-evaluation-harness**
- URL: https://github.com/EleutherAI/lm-evaluation-harness
- What: General-purpose LLM evaluation framework. Includes medical tasks (MedMCQA, MedQA-USMLE, PubMedQA). The standard eval harness.
- Stars: 20,000+ (not re-verified this session; well-known)
- Licence: MIT
- Tests: Yes
- Classification: ACTIVE AND ADOPTED
- Relevance to sub-area A: Indirect. It evaluates LLM knowledge, not whether AI-produced measurements should be believed.

**cvs-health/uqlm**
- URL: https://github.com/cvs-health/uqlm
- What: Python library for LLM hallucination detection via uncertainty quantification. Black-box, white-box, judge-based, ensemble, and long-text scorers.
- Stars: 1,200 | Forks: 141 | Commits: 1,126
- Last activity: Active (v0.6.9, 14 open PRs)
- Licence: Apache-2.0
- Tests: Yes (tests/ directory)
- Publications: JMLR 2026 (Software), TMLR (Ensemble UQ), TMLR (Long-Text UQ), EMNLP (Code Gen UQ)
- Classification: ACTIVE AND ADOPTED
- Relevance to sub-area A: **High but generic.** General-purpose UQ for LLMs. Not biology-specific. Could be a building block for a domain-specific validation layer.

### ACTIVE NICHE

**Future-House/LAB-Bench**
- URL: https://github.com/Future-House/LAB-Bench
- What: Evaluation dataset for biology research capabilities. 8 categories, 30 subtasks (LitQA2, DbQA, FigQA, TableQA, ProtocolQA, SeqQA, SuppQA, Cloning Scenarios). MCQ format.
- Stars: 138 | Forks: 20 | Commits: 30 | Contributors: 5
- Licence: CC-BY-SA-4.0
- Tests: Yes
- Paper: arXiv:2407.10362
- Also on HuggingFace. 20% private test set for contamination monitoring.
- Classification: ACTIVE NICHE
- Relevance to sub-area A: **Moderate.** Evaluates LLM biology *knowledge*, not whether an AI-produced *measurement* is correct. MCQ format means it tests recognition, not generation quality.

**Future-House/BixBench**
- URL: https://github.com/Future-House/BixBench
- What: Benchmark for LLM agents on real bioinformatics tasks. 205 questions from 60 published Jupyter notebooks. Agents explore datasets, execute code, interpret results.
- Stars: 160 | Forks: 36 | Commits: 76
- Licence: Apache-2.0
- Tests: Yes
- Baseline scores: Claude 3.5 Sonnet 17%, GPT-4o 9% (open-answer setting)
- Classification: ACTIVE NICHE
- Relevance to sub-area A: **Higher than LAB-Bench.** Tests whether agents can produce correct computational biology results, not just answer questions. But ground truth is published notebook answers, not wet-lab measurements.

**Genentech/compbiobench-runner**
- URL: https://github.com/Genentech/compbiobench-runner
- What: 100 diverse, verifiable comp-bio questions for agents. Hosted scoring via HuggingFace leaderboard.
- Stars: ~24 (unverified) | Licence: MIT
- Classification: ACTIVE NICHE
- Relevance to sub-area A: Similar to BixBench. Tests agent performance on comp-bio tasks. Ground truth from published analyses. Genentech-backed, which gives it credibility.

**SEEK-Bio/DogmaBench**
- URL: https://github.com/SEEK-Bio/DogmaBench
- What: Execution-grounded benchmark for AI agents on biomolecular research across the Central Dogma. 46 expert-curated tasks (DNA, RNA, Protein, Cross-Modal). Each task has an offline verifier.
- Stars: 31 | Forks: 0 | Commits: 21
- Licence: Apache-2.0
- Tests: CI checks present
- Classification: ACTIVE NICHE
- Relevance to sub-area A: **Notable.** The offline-verifier approach checks scientific accuracy and CLI reproducibility, not just MCQ answers. Closest to measurement validation of the benchmarks, but tasks are computational, not wet-lab.

**westlake-autolab/BioKGBench**
- URL: https://github.com/westlake-autolab/BioKGBench
- What: Benchmark where agents check scientific claims against biomedical knowledge graphs.
- Stars: ~15 (unverified) | Licence: MIT
- Paper: arXiv:2407.00466
- Classification: ACTIVE NICHE
- Relevance to sub-area A: Tests agent ability to verify claims against structured knowledge. Claims are from the literature, not from measurements.

**siegelz/core-bench**
- URL: https://github.com/siegelz/core-bench
- What: Benchmark for computational reproducibility of scientific papers. 270 tasks from 90 papers. Tests whether agents can reproduce published results.
- Stars: ~18 (unverified)
- Note: README says the recommended harness is now the Holistic Agent Leaderboard's; original harness no longer actively maintained.
- Classification: ACTIVE NICHE (benchmark data active; harness maintenance unclear)
- Relevance to sub-area A: Tests reproduction of *published computational results*, not measurement validation.

### PAPER ARTIFACT / EARLY PROTOTYPE

**ombharatiya/litmuz-agent**
- URL: https://github.com/ombharatiya/litmuz-agent
- What: Claim-level verification for life-sciences research agents. Splits agent output into claims, checks each against PubMed/Crossref/PMC. Traffic-light verdicts. MCP-native.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified adoption or maintenance)
- Relevance to sub-area A: **Directly relevant concept** — checks whether claims are supported by literature. But checks literature consistency, not whether a measurement matches ground truth.

**infinityrising/bioverify**
- URL: https://github.com/infinityrising/bioverify
- What: Checks AI-generated biomedical claims against live APIs (PubMed, ClinVar, gnomAD, Ensembl, PDB). Fail-closed verification gate.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified)
- Relevance: Checks factual claims against databases. Not measurement validation.

**HERRY423/BioNexus**
- URL: https://github.com/HERRY423/BioNexus
- What: Reliability layer for AI-assisted biology. Claim–Evidence Ledger, PROV-O export.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified)
- Relevance: Provenance tracking, not measurement verification.

**rotsl/biotrace**
- URL: https://github.com/rotsl/biotrace
- What: Traces biological results from data/code to figures/claims. Flags stale outputs.
- Stars/activity: *unverified*
- Note: README explicitly says "BioTrace does not verify biological or clinical correctness."
- Classification: PAPER ARTIFACT ONLY (unverified)
- Relevance: Lineage tracking only.

**zuhalsicim/invaria**
- URL: https://github.com/zuhalsicim/invaria
- What: 15 deterministic checks for numerical, physical, biomolecular, statistical failures. Includes mirror-image amino acid detection, pocket indexing errors.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified)
- Relevance: **Interesting concept** — deterministic sanity checks for scientific computation. Not specifically for AI-generated measurements, but the approach is transferable.

**mmint-lab/VERA**
- URL: https://github.com/mmint-lab/VERA
- What: Autonomous agent that extracts and replays ML experiments from papers.
- Stars/activity: *unverified*
- Note: Self-reports 100% extraction accuracy on 4 papers. Proof of concept.
- Classification: PAPER ARTIFACT ONLY
- Relevance: Reproduces *published ML experiments*, not biology measurements.

**howon52/llm-biomed-faithfulness**
- URL: https://github.com/howon52/llm-biomed-faithfulness
- What: Eval harness for LLM faithfulness in interpreting biomedical literature. Overclaim detection, causality care, calibrated uncertainty. Built on Inspect AI.
- Stars/activity: *unverified*
- Note: n = 12 items, one sub-field (ageing omics), one journal family.
- Classification: PAPER ARTIFACT ONLY
- Relevance: **Directly relevant concept**, but tiny scale.

**pietromarcogallo/Conformal_Biomedical_LLM**
- URL: https://github.com/pietromarcogallo/Conformal_Biomedical_LLM
- What: Conformal prediction for biomedical LLM classification. Finds systematic overconfidence.
- Classification: PAPER ARTIFACT ONLY (student project)
- Relevance: Shows the problem (overconfidence) exists. Not a tool.

**bioMate-AI/realbio-benchmark**
- URL: https://github.com/bioMate-AI/realbio-benchmark
- What: 505 fixed items across 5 drug-dev/genomics tasks. Deterministic scorer, no AI judge.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified)
- Relevance: Interesting anti-AI-judge design. Unclear adoption.

**UniPat-AI/SPU (Science Prediction Universe)**
- URL: https://github.com/UniPat-AI/SPU
- What: Benchmark of hidden wet-lab outcomes. Agents rank candidates by measured outcome.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified)
- Relevance: **Closest to measurement validation** — agents predict real experimental results. But it's a prediction benchmark, not a validation harness for AI-produced measurements.

**kling01/biobench**
- URL: https://github.com/kling01/biobench
- What: Evaluates agents on wet-lab tasks with raw 16-bit artifacts and reagent budgets.
- Stars/activity: *unverified*
- Best model: 35.0% mean reward (self-reported).
- Classification: PAPER ARTIFACT ONLY (unverified)

**latchbio/biosecbench-function**
- URL: https://github.com/latchbio/biosecbench-function
- What: Agents must reach biological conclusions from experimental data. Deterministic grading.
- Stars/activity: *unverified*. Only 7 of 22 evaluations are public.
- Classification: PAPER ARTIFACT ONLY (unverified)
- Relevance: Tests agent conclusions against known answers. Partial release limits utility.

**shiyegao/TadA-Bench**
- URL: https://github.com/shiyegao/TadA-Bench
- What: Retrospective benchmark from 31 rounds of TadA directed evolution. Million-variant replay.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified)

**DrSeed/llm-bioinformatics-code-verifier**
- URL: https://github.com/DrSeed/llm-bioinformatics-code-verifier
- What: Assertions and reference implementations to check AI-generated bioinformatics code.
- Stars/activity: *unverified*
- Classification: PAPER ARTIFACT ONLY (unverified)

**Multiple claim-verification RAG pipelines** (NimunB/scientific-claim-verifier, AnarvaKamdar1/SciVerify, Zixin-Fan/CSI4900, ccavaliere1/CER-Fact-Checking, davidedm26/med-fact-check, mohamedab08/Medical-FactCheck-Audit, natnew/SciVerify)
- All built on SciFact or PubMed retrieval. All student or personal projects.
- Classification: PAPER ARTIFACT ONLY
- Relevance: Verify literature claims, not measurements.

**Multiple research-agent prototypes with verification gates** (Eldergenix/Plato, tltmgnt/ResearchOS, fraware/verified-science-agent, andyed/science-agent, Kayariyan28/ctxbio, zbyloveyj/BioAgentLab, Omiii-215/SciLoop)
- All early-stage prototypes. Most explicitly state they do not validate the biology.
- Classification: PAPER ARTIFACT ONLY

### Curated lists (not tools, but useful for completeness)

- subinium/Awesome-Scientific-LLM-Benchmarks — lists biology benchmarks
- yuema137/scientific-eval-environments — indexed 42 biology-domain works
- hflyzju/Awesome-AI-Scientist-Benchmarks
- EdinburghNLP/awesome-hallucination-detection
- SOfTwareAiLab/awesome-se4ai4sci — lists CORE-Bench, REPRO-Bench
- GoekeLab/awesome-genomic-skills
- RDI-Foundation/awesome-agent-benchmarks
- benchflow-ai/awesome-evals

---

## Summary of landscape

### What exists
1. **LLM knowledge benchmarks for biology** (LAB-Bench, BixBench, CompBioBench, BioKGBench): test whether LLMs *know* biology or can *do* computational biology tasks. Well-resourced (FutureHouse, Genentech). Active.
2. **Agent benchmarks with execution** (DogmaBench, CORE-Bench, BixBench): test whether agents can execute computational workflows and get correct results. Ground truth is published computational results.
3. **General LLM UQ tools** (UQLM): detect hallucinations via uncertainty quantification. Domain-agnostic. Mature.
4. **Claim-verification pipelines** (litmuz, bioverify, SciFact-based RAG): check whether LLM-generated claims are supported by literature. All small or student-scale.
5. **Provenance/lineage tracking** (BioNexus, BioTrace, various audit CLIs): track where results came from. Explicitly do not verify correctness.
6. **Wet-lab outcome benchmarks** (SPU, BioBench, TadA-Bench): use retrospective experimental data as ground truth. All small and unverified.

### What does NOT exist (from this search)
No repo was found that:
- Takes an AI-produced scientific **measurement** (not a claim, not an MCQ answer)
- Compares it against **real experimental ground truth** (not literature, not a published answer key)
- Produces a **calibrated confidence score or pass/fail verdict** on whether the measurement should be believed
- Is maintained, adopted, or backed by a credible group

The closest are SPU (predicts real outcomes but doesn't validate AI measurements) and DogmaBench (has offline verifiers but for computational tasks, not wet-lab measurements).

**This is the gap described in SEED.md. The negative search found no instrument.**

---

## Repos with unverified stars/activity

The following repos were found by search but not verified by visiting GitHub. Their classification as PAPER ARTIFACT ONLY is provisional — they could be active but unknown.

ombharatiya/litmuz-agent, infinityrising/bioverify, HERRY423/BioNexus, rotsl/biotrace, zuhalsicim/invaria, mmint-lab/VERA, howon52/llm-biomed-faithfulness, bioMate-AI/realbio-benchmark, UniPat-AI/SPU, kling01/biobench, latchbio/biosecbench-function, shiyegao/TadA-Bench, DrSeed/llm-bioinformatics-code-verifier.

---

## Saturation record

20 queries run. Last 2 (Q19, Q20) each returned ≤1 repo not already in this log. Saturation criterion met.

---

## Phase 5 — Additional repos found during negative searches (2026-12-23)

Repos not in original scan, found during candidate-gap negative searches:
- **bioground-site** (shnksi): "Verification, evals, and reliability tooling for Bio AI — live browser pre-flight verifier, Eval v3 explorer." Unverified adoption.
- **bioai-evidence-validator** (NingyuSUN; also PandaHUN777 fork): evidence structure/provenance checker. PyPI-listed. README: does not check biological truth.
- **ResearchOS** (tltmgnt): "AI research-assurance infrastructure for reproducibility and verification." Early prototype. Deterministic consistency checks for AI-generated biology claims. Does not validate experimental biology.
- **BioVeris** (SwastikShaw26): "AI-assisted biological simulation platform for reproducible experiments." Hash-based replay verification.
- **incerto** (GitHub): general ML UQ library. Not biology-specific.
All classified: PAPER ARTIFACT ONLY / UNVERIFIED ADOPTION. None changes the conclusion from Phase 1.

---

## Adjacent tools — not validation infrastructure, but ecosystem context (2026-12-23)

User-requested scan for biostatistics/analysis/lab tools with AI/MCP integration. These are execution or analysis infrastructure, not validation infrastructure for AI-generated results. Logged for completeness.

### Open-source Prism alternatives

- **SigCurve** (jameshyojaelee/SigCurve): MIT. TypeScript/Rust. Open-source GraphPad Prism replacement. Desktop (macOS/Windows/Linux), Web Studio, CLI, MCP server (37 tools, 11 AI client installer). 11 bench instrument auto-plot parsers (TapeStation, Qubit, NanoDrop, Bio-Rad CFX, QuantStudio, Seahorse XF, Incucyte, BMG LABTECH, BioTek Gen5). 49 algorithms verified against R 4.4 / SciPy / NIST StRD (26,262 public dataset checks, 37,734 oracle parity checks). `sigcurve verify --parity` checks its own computation correctness, not AI output validity. v0.3.2, 33 commits, first commit Dec 19 2026. 4 contributors. URL: https://github.com/jameshyojaelee/SigCurve. Classification: ACTIVE NICHE (very new, MCP-native, Prism interop). **Adjacent — analysis/graphing tool, not validation.**
- **FigSmith** (jameshyojaelee/FigSmith): MIT. Python/TypeScript/Rust. Biological figure & scientific animation studio. Desktop, Browser (WASM), CLI. 57,020 license-audited illustrations. 34 MCP tools for AI copilot integration. 16 journal presets (Nature, Science, Cell, PNAS, eLife, etc.). **Has "Reviewer #2" deterministic pre-submission audit (FIG-001–FIG-015):** checks scaled print font sizes, colourblind legibility (Viénot/Brettel), red/green adjacency, text collisions, calibrated scale bars, raster DPI, CC-BY attribution. `figsmith audit figure.figsmith --json` exits code 4 on blocking issues. Part of Open Science Infra (same ecosystem as SigCurve). v0.2.1, 50 stars, 6 forks, 30 commits, 3 contributors. URL: https://github.com/jameshyojaelee/FigSmith. Classification: ACTIVE NICHE. **Adjacent — figure production, not measurement validation. The "Reviewer #2" audit is a pattern example for Gap 3: deterministic domain-specific checks, composable, fail-closed. But checks figure formatting, not scientific content.**
- **CurveBook** (HauserGroup/curvebook): MIT OR Apache-2.0. Pure Rust. Clean-room biostatistics, nonlinear regression, graphing. Beta v0.1.0-beta.2. Imports .pzfx/.prism. Verified against R and Python. URL: https://github.com/HauserGroup/curvebook. Classification: ACTIVE NICHE.
- **Variance** (maximedeprince/variance): GPL-3.0. Rust. Desktop biostatistics and graphing, verified against R & NIST. Imports .prism/.pzfx. URL: https://github.com/maximedeprince/variance. Classification: ACTIVE NICHE.
- **OpenPrism** (ydv-amit-ydv/openPrism): Python/Flask. Free workbench. URL: https://github.com/ydv-amit-ydv/openPrism. Classification: UNVERIFIED.

### Biology MCP servers

- **biolab-mcp-server** (srikarjy): MIT. 0 stars, 167 commits. Research evidence workspace — PubMed/bioRxiv/medRxiv/ClinicalTrials.gov search, pgvector RAG, human review. **Has real SHA-256 hash-chained audit trail** (`biolab/audit.py`, `verify_project()` walks chain). Tests present. Provenance is for literature evidence retrieval, not measurement validation. URL: https://github.com/srikarjy/biolab-mcp-server. Classification: ACTIVE NICHE. **Notable: only repo found with real tamper-evident provenance (Gap 4 pattern).**
- **lab-instrument-mcps** (K-Dense-AI): Apache-2.0. 43 stars, 14 commits, 7 forks. MCP servers for operating physical lab instruments (balances, stirrers, pumps, spectrometers, etc.) with safety limits, read-only modes, audit trails, simulators. URL: https://github.com/K-Dense-AI/lab-instrument-mcps. Classification: ACTIVE NICHE. **Adjacent — execution infrastructure.**
- **BioMCP** (bio-mcp org / qgeng1465): 83 tools, 43 databases. Wraps BLAST, BWA, samtools, seqkit. pip-installable. URL: https://github.com/qgeng1465/bio-mcp. Classification: ACTIVE NICHE. Adjacent — data access.
- **BioModStack-StatsToolkit** (MolBioFreak): MIT. 0 stars, 77 commits. 34 statistical tools across 8 families. REST API + stdio MCP adapter + React/Plotly UI. SQLite + DuckDB + content-addressed artefacts. Tests present. URL: https://github.com/MolBioFreak/BioModStack-StatsToolkit. Classification: ACTIVE NICHE. Adjacent — statistical computation. QC tools (control limits, process capability) could be components of a sanity-check library.
- **jikeyan-research-mcp** (871922384): MIT + CC-BY-4.0 datasets. Clinical biostatistics MCP (27–44 tools). Sample size, meta-analysis, survival analysis. URL: https://github.com/871922384/jikeyan-research-mcp. Classification: UNVERIFIED.
- **stats-mcp** (Grav1ty666): SAS-like biostatistics MCP (ANOVA, mixed models, regression). URL: https://github.com/Grav1ty666/stats-mcp. Classification: UNVERIFIED.
- **bioassay-mcp** (SEOSiri-Official): Local-first MCP for HTS assay calculations. URL: https://github.com/SEOSiri-Official/bioassay-mcp. Classification: UNVERIFIED.
- **gget-mcp** (longevity-genie): Wraps gget bioinformatics library. URL: https://github.com/longevity-genie/gget-mcp. Classification: UNVERIFIED.
- **mcp-lab-analyzer** (JuanM94): FHIR-powered clinical lab results for AI agents. URL: https://github.com/JuanM94/mcp-lab-analyzer. Classification: UNVERIFIED. Clinical, not research.

### Summary

None of these tools fill the surviving gaps (measurement validation instrument, composable sanity-check library, ground-truth datasets). They are the ecosystem that validation infrastructure would sit alongside: analysis tools (SigCurve, CurveBook), execution infrastructure (lab-instrument-mcps, cloud labs), data access (BioMCP, gget-mcp), and statistical computation (BioModStack, stats-mcp). The biolab-mcp-server hash chain is the only real provenance implementation found across the entire scan.

### AI agents / copilots for biology (execution layer, not validation)

- **CopilotJ** (neurogeom/CopilotJ): Conversational multi-agent system for bioimage analysis. Turns natural language into executable ImageJ/Fiji workflows. Multi-agent backend (Leader, Kernel, Research, Enhancement agents). Vision-assisted self-reflection. Self-evolving knowledge bank. Workflow export and replay. Integrates Cellpose, StarDist, TrackMate, BioImage.IO, DeepImageJ, Python, PyTorch. From Guangdong Institute of Intelligence Science and Technology / Hong Kong PolyU / Beijing Normal University. URL: https://github.com/neurogeom/CopilotJ. Website: https://copilotj.chat. Classification: ACTIVE NICHE. **Adjacent — bioimage execution agent.**
- **Agentic-J** (LJMedPhys/Imagent_J): Containerised AI agent for Fiji/ImageJ microscopy analysis. Writes and executes Groovy macros. Saves project as folder of data, scripts, documentation. Quantitative results matched published references in two case studies (arXiv [2606.02080](https://arxiv.org/abs/2606.02080)). URL: https://github.com/LJMedPhys/Imagent_J. Classification: ACTIVE NICHE.
- **BIABench** (BIABench/BIABench): Benchmark for AI agents on bioimage analysis. Includes adapters for Claude Code, Codex, DeepSeek, Biomni, Agentic-J and CopilotJ. Already catalogued in literature log (arXiv [2609.34274](https://arxiv.org/abs/2609.34274)). URL: https://github.com/BIABench/BIABench. Classification: ACTIVE NICHE.
- **Biomni** (snap-stanford/Biomni): General-purpose biomedical AI agent (Stanford SNAP). ~11GB data lake. Already noted in commercial log as Anthropic's blind eval partner. URL: https://github.com/snap-stanford/Biomni. Classification: ACTIVE NICHE.
- **OpenScience** (synthetic-sciences/openscience): Open-source AI workbench for scientific research. Reads literature, runs code and experiments, records every step. Connectors to ChEMBL, UniProt, PubMed, arXiv. URL: https://github.com/synthetic-sciences/openscience. Classification: UNVERIFIED.
- **OLAF** (arXiv [2504.03976](https://arxiv.org/abs/2504.03976), 2025): Open Life Science Analysis Framework. LLM writes and runs bioinformatics code (e.g. scRNA-seq) from plain English. URL: paper only. Classification: PAPER ARTIFACT ONLY.
- **ClawBio** (ClawBio/ClawBio): Bioinformatics-native AI agent skill library. MIT. v0.7.1 (Sep 2026). URL: https://github.com/ClawBio/ClawBio. Classification: ACTIVE NICHE.
- **scientific-agent-skills** (K-Dense-AI): 177 procedural skill documents for research agents (genomics, chemistry, etc.). MIT. Compatible with Claude Code, Cursor, Codex. arXiv [2609.00065](https://arxiv.org/abs/2609.00065). URL: https://github.com/K-Dense-AI/scientific-agent-skills. Classification: ACTIVE NICHE.
- **BioAgent** (ai2lifescience/BioAgent): Layered bioinformatics agent. Database retrieval, sequence/structure analysis, Snakemake/Nextflow/WDL pipelines. CLI and web UI. URL: https://github.com/ai2lifescience/BioAgent. Classification: UNVERIFIED.
- **BioSeq AI** (kgonzales86/bioseq-ai): MIT. DNA/RNA sequence analysis. **Has a checker that flags numbers in AI output that no tool produced**, and a replay command for identical results. Hackathon project (2026). URL: https://github.com/kgonzales86/bioseq-ai. Classification: PAPER ARTIFACT ONLY (hackathon). **Notable: rudimentary output verification — closest to Gap 3 sanity-check concept among agent tools.**

### Ecosystem summary

The adjacent-tools scan confirms the ecosystem picture from EXISTS-A.md: a large and growing set of AI agents, skill libraries, MCP servers, and analysis workbenches for biology — all focused on **execution** (running analyses, accessing databases, controlling instruments). Validation/verification features are rare and rudimentary:
- BioSeq AI flags ungrounded numbers (one hackathon project)
- biolab-mcp-server implements hash-chained audit (one zero-star project)
- CopilotJ and Agentic-J export replayable workflows (reproducibility, not validation)
- SigCurve verifies its own computation against R/SciPy (self-verification, not AI output validation)

**None of these tools validates whether an AI-produced scientific measurement should be believed.** The gaps from GAPS-A.md remain intact.
