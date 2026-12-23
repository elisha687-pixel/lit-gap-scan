# What Exists — Sub-area A

**Validation and evaluation infrastructure for AI-generated scientific results.**
Written: 2026-12-23. Synthesised from log/A-repos.md, log/A-literature.md, log/A-commercial.md.

---

## 1. The field has converged on agent task benchmarks

The dominant approach to evaluating AI in biology is **benchmarking agent task performance**: give an agent a computational biology problem with a known answer, score whether it completes it correctly.

At least 12 benchmarks now exist for biology agents, all published 2024–2026:

| Benchmark | Tasks | Ground truth type | Best reported score | Source |
|---|---|---|---|---|
| BixBench | 50+ comp bio scenarios | Published notebook answers | ~17% open-answer | [2503.00096](https://arxiv.org/abs/2503.00096); [repo](https://github.com/Future-House/BixBench) |
| LABBench2 | 1,900+ biology tasks | Expert-curated MCQ answers | Not reported as single score | [2604.09554](https://arxiv.org/abs/2604.09554); [repo](https://github.com/Future-House/LAB-Bench) |
| OmicsBench | 97 tasks (662 subtasks) | Published paper results | 0.57 single-pass | [2610.21074](https://arxiv.org/abs/2610.21074) |
| BioDSA-1K | 1,029 hypothesis tasks | Published study conclusions | Not reported as single score | [2505.16100](https://arxiv.org/abs/2505.16100) |
| BIABench | 16 bioimage tasks | Published study results | 0.19 on 3D tasks | [2609.34274](https://arxiv.org/abs/2609.34274) |
| BioAgent Bench | Bioinformatics suite | Reference CSVs | Not reported | [2601.21800](https://arxiv.org/abs/2601.21800) |
| DogmaBench | 46 Central Dogma tasks | Offline verifiers | Not reported | [repo](https://github.com/SEEK-Bio/DogmaBench) |
| CompBioBench | 100 comp bio questions | HuggingFace leaderboard | Not reported | [repo](https://github.com/Genentech/compbiobench-runner) |
| CORE-Bench | 270 reproducibility tasks | Published paper results | 21% hardest tier | [2409.11363](https://arxiv.org/abs/2409.11363); [repo](https://github.com/siegelz/core-bench) |
| PaperBenchX | 93 cross-discipline tasks | Published paper results | 14% full reproduction | [2610.39744](https://arxiv.org/abs/2610.39744) |
| Codar-Bio-Bench | Open-ended bioinformatics | Multi-criterion scoring | Reproducibility weakest | [2612.25928](https://arxiv.org/abs/2612.25928) |
| DISCERN | 203 life-science tasks | Three-level integrity checks | Aggregate scores hide level failures | [2609.33357](https://arxiv.org/abs/2609.33357) |

**Who is building them:** FutureHouse (BixBench, LABBench2), academic groups at multiple institutions, Genentech (CompBioBench). OpenAI announced LifeSciBench in June 2026 (log/A-commercial.md). Google's Gemini for Science benchmarks internally but does not offer a standalone product (log/A-commercial.md).

**Where the field agrees:** agents score poorly across all benchmarks. Best results are 14–57% on the hardest tiers. Performance degrades on later turns, dependent subtasks, and tasks requiring scientific validation specifically (PaperBenchX: agents weakest at validation; Codar-Bio-Bench: reproducibility weakest criterion).

**What these benchmarks do NOT test:** whether an AI-produced *measurement* should be believed. They test *task completion* — can the agent execute the analysis and get the published answer? The ground truth is always a published result or expert-curated answer key, never an independent experimental measurement.

---

## 2. Abstention and uncertainty quantification exist but are thin in biology

A parallel line of work addresses when LLMs should refuse to answer:

- **UQLM** (cvs-health/uqlm): the most adopted tool. 1,200 stars, JMLR 2026, Apache-2.0. General-purpose LLM hallucination detection via uncertainty quantification. Black-box, white-box, judge-based, ensemble, and long-text scorers. Not biology-specific. (log/A-repos.md)
- **Abstention-aware scientific reasoning** (arXiv [2602.14189](https://arxiv.org/abs/2602.14189)): abstention matters more to reliability than model choice on SciFact and PubMedQA. (log/A-literature.md)
- **MedAbstain** (Cocchieri et al. 2026): medical abstention benchmark, widely cited in the literature. (log/A-literature.md)
- **CLUES** (PMID 40574695, [DOI](https://doi.org/10.1093/jamia/ocaf099)): LLM + uncertainty quantification for clinical phenotype validation. (log/A-literature.md)
- **Guardrail erosion** (arXiv [2611.08780](https://arxiv.org/abs/2611.08780)): domain fine-tuning degrades already-low abstention rates. (log/A-literature.md)
- **Conformal prediction for biomedical LLMs** (pietromarcogallo/Conformal_Biomedical_LLM): finds systematic overconfidence. Student project. (log/A-repos.md)

**Where the field agrees:** LLMs are poorly calibrated for scientific claims and domain fine-tuning makes it worse. Abstention is an underexplored lever.

**What is contested:** whether abstention gains from training reflect better abstention decisions or just stronger answering ability (arXiv [2610.16318](https://arxiv.org/abs/2610.16318), log/A-literature.md).

---

## 3. The verification gap is named and surveyed but not filled

Multiple 2026 papers explicitly name and characterise the gap between agent capability and verification:

- **"Autonomous Research Agents: the Verification Gap"** (arXiv [2608.05179](https://arxiv.org/abs/2608.05179)): survey. Finds code release common, execution traces rare. Non-forgeable provenance and drift monitoring partial or absent. (log/A-literature.md)
- **"The Age of AI Agents Demands A New Scientific Paradigm"** (arXiv [2607.26064](https://arxiv.org/abs/2607.26064)): position paper arguing the gap between output and verifiability is widening. (log/A-literature.md)
- **"Sound Agentic Science Requires Adversarial Experiments"** (arXiv [2604.22080](https://arxiv.org/abs/2604.22080), ICLR Workshop): argues for falsification-first evaluation. (log/A-literature.md)
- **"Are We Measuring Scientific Intelligence?"** (arXiv [2610.04915](https://arxiv.org/abs/2610.04915)): Claude agents scored 95% on single-cell questions without data, 41% when answers had to be grounded in evidence. Prior knowledge substituted for analysis. (log/A-literature.md)
- **FEV framework** (PMID 43084574, [DOI](https://doi.org/10.1093/bib/bbag650)): maps 319 agentic system records + 35 benchmarks. Function–Evidence–Validation taxonomy. Peer-reviewed. (log/A-literature.md)

**What these demonstrate:** the gap is documented, the taxonomy exists, the demand is stated. No paper in this group builds the instrument.

---

## 4. Provenance and audit approaches are early and limited

A handful of 2026 papers attempt provenance tracking or auditing of agent-produced biology:

- **BioAgent-DF** (arXiv [2611.01527](https://arxiv.org/abs/2611.01527)): swaps saved tool values and finds verdicts stable while cited evidence changes. Demonstrates audits must track both evidence and answers. (log/A-literature.md)
- **"Beyond fabrication"** (arXiv [2610.38691](https://arxiv.org/abs/2610.38691)): presence-checking accepts 87–95% of misattributed numbers. The obvious automated verification fails. (log/A-literature.md)
- **Plato-Bio** (arXiv [2607.23975](https://arxiv.org/abs/2607.23975)): verification-first agent with provenance records. Checks are heuristic, not independent re-execution. (log/A-literature.md)
- **Traxia** (arXiv [2606.08256](https://arxiv.org/abs/2606.08256)): framework for verifiable, agent-native scientific publishing. (log/A-literature.md)
- **BioNexus, BioTrace, Invaria** (log/A-repos.md): open-source prototypes for lineage tracking, deterministic checks, and claim–evidence ledgers. All unverified adoption. BioTrace explicitly states: "does not verify biological or clinical correctness."

**What is contested:** whether heuristic provenance checks (Plato-Bio) are better than nothing, or give false assurance. BioAgent-DF's finding — that the verdict survives while the evidence shifts — suggests heuristic checks may not catch the failures that matter.

---

## 5. Claim verification checks literature consistency, not measurement truth

Multiple repos and tools verify AI-generated claims against the literature:

- **litmuz-agent** (log/A-repos.md): claim-level verification against PubMed/Crossref/PMC. MCP-native.
- **bioverify** (log/A-repos.md): checks against ClinVar, gnomAD, Ensembl, PDB. Fail-closed.
- **BioKGBench** (log/A-repos.md): agents check claims against biomedical knowledge graphs.
- **Multiple SciFact-based RAG pipelines** (log/A-repos.md): student and personal projects.

**Where the field agrees:** checking whether a claim is consistent with published literature is feasible and useful. Tools exist.

**What these do NOT do:** verify that an AI-produced *measurement* matches experimental reality. Literature consistency is not measurement validity — a claim can be consistent with all published work and still produce a wrong number in a new context.

---

## 6. The reference-anchored evaluation methodology exists

One worked example shows how to do multi-judge, reference-anchored evaluation with human calibration and reproducibility protocols:

- **Ohnuma et al.** (PMID 43209276, [DOI](https://doi.org/10.1021/acs.jcim.6c02900)): cross-LLM, cross-judge RAG evaluation for materials science. 12 generators, 48 questions, 1,982 records, 3 commercial + 2 open-weight judges + 2 human experts. Per-question agreement r = 0.845–0.989 for correctness. Protocol released. (log/A-literature.md)
- **Measurement validation for AI-generated variables** (arXiv [2608.23524](https://arxiv.org/abs/2608.23524)): statistical methodology for validation samples — AI outputs need not be unbiased if errors are characterised. (log/A-literature.md)

These provide **methodology templates**, not tools. The statistical framework for validation exists. What is missing is the instrument that runs it in a biology context.

---

## 7. Commercial validation is case-by-case, not systematic

**Big companies** validate AI predictions case-by-case inside their own discovery loops:

- Google AI co-scientist predictions published alongside wet-lab results in Cell. Some correct, some not. (log/A-commercial.md)
- FutureHouse Robin validated ripasudil in vitro — by humans at a bench, not by the system. (PMID 42156546, [DOI](https://doi.org/10.1038/s41586-026-10652-y); log/A-literature.md)
- ERA/Google Research: validation where a scorable metric exists (CDC forecasting, scRNA-seq leaderboards). (DOI [10.1038/s41586-025-09761-x](https://doi.org/10.1038/s41586-025-09761-x); log/A-literature.md)

**Startups building toward validation:**

- Polyphron ($101.5M): "physical verification layer" with lab-grown tissue. Pre-product. (log/A-commercial.md)
- 10x Science ($4.8M): drug-candidate triage with mass spectrometry. Narrow scope. (log/A-commercial.md)
- Edison Scientific (FutureHouse lab arm): hiring for "Scientific Evals" — building biological benchmarks now. (log/A-commercial.md)

**Established platforms with adjacent moves:**

- Benchling: "living validation packages" for regulatory compliance, not scientific ground truth. Hiring model evaluation engineers. (log/A-commercial.md)
- Cloud labs (Ginkgo $39/run, ECL, Strateos): provide execution infrastructure for experimental validation. Do not themselves validate AI outputs. (log/A-commercial.md)

**Job ads** from Edison Scientific, Benchling, Sequencing, and Lila Sciences confirm evaluation infrastructure is being built now but has not shipped. (log/A-commercial.md)

---

## 8. Where the field has converged

1. **Agent task benchmarks are the established evaluation paradigm.** At least 12 exist. They score task completion against published results.
2. **Agents perform poorly.** 14–57% on hard tiers across all benchmarks. Scientific validation is the weakest dimension.
3. **The verification gap is acknowledged.** Multiple surveys, position papers, and an editorial board (Nature) have named it.
4. **Abstention and UQ are known to matter but are under-built.** UQLM is the only adopted tool; nothing biology-specific is widely used.
5. **Case-by-case wet-lab validation is the current approach** at Google, FutureHouse, and startups. No computational validation instrument exists.

## 9. Where the field is contested

1. **Whether heuristic provenance is better than nothing.** Plato-Bio says yes; BioAgent-DF's evidence-swap attack says the checks can be gamed.
2. **Whether abstention training actually improves abstention decisions.** arXiv 2610.16318 argues the gains mostly reflect stronger answering.
3. **Whether benchmark scores measure what matters.** arXiv 2610.04915 found agents scoring 95% without data, and arXiv 2610.36510 found scores depending on record identity rather than evidence reasoning.
4. **Whether "published results as ground truth" is sufficient.** The spatial transcriptomics audit (arXiv 2611.11796) found agents exploiting ground-truth files. "Beyond fabrication" (arXiv 2610.38691) found that checking numbers against source files accepts 87–95% of misattributed values.

---

*Every statement above cites a logged record from log/A-repos.md, log/A-literature.md, or log/A-commercial.md. No claim rests on model knowledge.*
