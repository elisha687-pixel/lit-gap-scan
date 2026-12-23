# Gaps — Sub-area A

**Validation and evaluation infrastructure for AI-generated scientific results.**
Written: 2026-12-23. Each candidate gap below was subjected to a negative search using the builders' terminology across literature, repositories and products. The search evidence is logged in log/A-literature.md (Phase 5 section) and log/A-repos.md (Phase 5 section).

---

## Candidate gaps considered

Five candidate gaps were proposed from EXISTS-A.md. Three survive. Two are narrower than initially framed — something close exists, and the gap is in what is actually missing.

---

## GAP 1 — Measurement-level validation instrument ✓ SURVIVES

**Claim:** No instrument exists that takes an AI-produced scientific measurement, compares it against real experimental ground truth, and returns a calibrated assessment of whether that measurement should be believed.

**Negative search:**
- Extended web search: `"measurement validation" OR "measurement verification" tool software AI biology "experimental ground truth"`. No tool found.
- Phases 1–3 searched 20 repo queries, 16 literature queries, 5 commercial channels. No instrument found.
- Closest match: arXiv [2611.11673](https://arxiv.org/abs/2611.11673) (Lavinda 2026) — "Known Good, Known Bad: A Ground-Truth Calibration Protocol for AI Judgment in Science." Single-author pilot. One organic chemistry case, free ChatGPT interface. Proposes a protocol (calibration triad: neutral evaluation → authority-framed recheck → line-by-line audit). **Protocol proposal, not a tool.** Author states replicated evaluation is the next validation step.
- Adjacent: NanoTemper sells biophysical instruments producing ground-truth data for AI predictions — hardware, not validation software. Measurement validation framework (arXiv [2608.23524](https://arxiv.org/abs/2608.23524)) provides the statistical methodology (AI outputs need not be unbiased if errors are characterised) — methodology, not a tool. Ohnuma et al. (PMID 43209276) demonstrates multi-judge reference-anchored evaluation with protocol — methodology template, not a tool for biology measurements.

**What is actually missing:** The statistical frameworks and protocols exist. The instrument that wraps them — takes a measurement, looks up or generates the right ground truth, runs the comparison, returns a calibrated verdict — does not.

**Why it persists:**
1. **Technically hard at the junction.** Requires both domain expertise (what constitutes ground truth for each measurement type) and ML engineering (calibration, uncertainty quantification). Few people sit at both.
2. **Benchmarkers took the easier path.** Task-completion benchmarks (12+ exist) are buildable from published papers. Measurement validation requires experimental ground truth, which is harder to curate and harder to scale.
3. **Wet-lab validation is expensive.** Google, FutureHouse and Polyphron validate case-by-case with real experiments. This is correct but does not scale and cannot be distributed as software.
4. **The gap was only named in 2026.** The verification gap survey (arXiv [2608.05179](https://arxiv.org/abs/2608.05179)), the FEV framework (PMID 43084574), and "Beyond fabrication" (arXiv [2610.38691](https://arxiv.org/abs/2610.38691)) all appeared mid-2026. The demand is 6 months old.

**Who pays:**
- **Pharma companies deploying AI for discovery** (immediate). They need to know when to trust AI-generated measurements before committing wet-lab resources. Current approach is case-by-case human validation, which is a bottleneck.
- **Journals and preprint servers** (medium-term). Nature's editorial board has named the problem. Automated measurement validation at submission would reduce retraction risk.
- **Regulatory bodies** (longer-term). FDA and EMA will eventually require validation infrastructure for AI-derived endpoints.
- **AI biology companies** (immediate). FutureHouse, Google AI for Science, and startups are already hiring for scientific evaluation roles (log/A-commercial.md). They are building this in-house; a shared tool saves each from rebuilding.

---

## GAP 2 — Biology-specific uncertainty quantification ✗ DOES NOT SURVIVE as stated

**Claim (original):** No biology-specific UQ/abstention tool exists for AI-generated scientific outputs.

**Negative search:**
- Web search: `"uncertainty quantification" OR "selective prediction" OR "abstention" biology-specific scientific measurement LLM tool library` (arXiv + GitHub). Found general tools and several biology-adjacent projects.
- UQLM (1,200 stars, JMLR 2026, Apache-2.0) is domain-agnostic but actively maintained and extensible.
- CIC (arXiv [2607.04430](https://arxiv.org/abs/2607.04430)) converts arbitrary uncertainty scores to risk-controlled selective answering — biology-applicable without modification.
- LLM-PathwayCurator provides pathway-specific PASS/ABSTAIN/FAIL.
- Taxonomy-specific UQ (arXiv [2608.22839](https://arxiv.org/abs/2608.22839)) shows domain-specific calibration improves AUROC from 0.57 to 0.75–0.80.

**Why it does not survive:** The backbone tooling exists (UQLM, CIC). What is missing is biology-domain calibration data and measurement-type wrappers. This is an ML-engineering problem: adding a domain adapter to an existing library. Better-resourced teams (CVS Health built UQLM; CIC authors at a major lab) could add biology calibration easily. **Our domain edge is weak here, and the gap is an engineering task against better-resourced competitors.** It is subsumed by Gap 1 — a measurement validation instrument would include appropriate UQ as a component.

---

## GAP 3 — Composable sanity-check library for AI biology outputs ✓ SURVIVES (narrowed)

**Claim (revised):** No maintained, comprehensive, composable library of deterministic domain-specific checks exists for AI-generated biology results — despite multiple prototypes.

**Negative search:**
- Web search: `"sanity check" OR "consistency check" OR "deterministic verification" AI-generated biology results library tool package` (arXiv + GitHub). Found 7 prototypes, all individual or student projects, none adopted:
  - llm-bioinformatics-code-verifier (DrSeed): invariant checks (monotonicity, bounds, symmetry) for AI-generated bioinformatics code.
  - BioNexus (chenyangsu; HERRY423 fork): warrant-first reliability layer. Certification suspended.
  - bioverify (infinityrising): fail-closed against PubMed/ClinVar/gnomAD. Arithmetic recomputation.
  - bioai-evidence-validator (NingyuSUN): evidence structure checker. Does not check truth.
  - ResearchOS (tltmgnt): early prototype, deterministic consistency checks. Does not validate experiments.
  - Invaria (zuhalsicim): 15 checks (mirror-image amino acids, pocket indexing). Paper artefact.
  - bioground-site (shnksi): pre-flight linter for structure-prediction inputs.
- Phase 1 found the same pattern: multiple prototypes, no standard.

**What is actually missing:** Not the concept (everyone builds ad-hoc checks) but the shared, maintained, composable library. Each prototype covers a narrow slice. No one has aggregated checks across domains (genomics, proteomics, structural biology, imaging) into a reusable package with tests, documentation and community adoption.

**Why it persists:**
1. **Domain fragmentation.** Each biology subdomain has different invariants. A genomics person writes genomics checks; a structural biology person writes structural checks. Nobody packages them together because nobody works across all domains.
2. **Checks seem trivial individually.** "pH must be 0–14" or "gene coordinates must be on the right chromosome" look too simple to publish. So people write them ad-hoc and throw them away.
3. **No publication incentive.** A library of deterministic checks is not a novel algorithm. It is unglamorous infrastructure that journals do not reward.
4. **Failed attempts exist.** BioNexus suspended certification; Invaria is abandoned; ResearchOS is an early prototype. The pattern is: someone builds a prototype for their own use case, then abandons it.

**Who pays:**
- **Biology AI agent developers** (immediate). Every team building agents runs into the same failure modes (SEED.md enumerates eleven). A shared check library saves each team from rediscovering them.
- **Pharma and biotech running AI pipelines** (immediate). Fail-closed checking before expensive downstream work (synthesis, assays) is obvious cost avoidance.
- **This is the gap where domain expertise gives the clearest edge.** Knowing WHICH checks matter — from bench experience with real failure modes — is the hard part. The engineering is straightforward.

---

## GAP 4 — Non-forgeable execution traces for biology agents ✗ DOES NOT SURVIVE for us

**Claim:** No tool produces tamper-evident execution traces that let a third party audit a biology agent's work.

**Negative search:**
- Web search: `"execution trace" OR "non-forgeable provenance" OR "audit log" AI agent biology scientific reproducible verification tool` (arXiv + GitHub).
- Verification Gap survey (2608.05179): only 38% of systems release traces. The gap is real and documented.
- Artifact-centered observability (arXiv [2608.18312](https://arxiv.org/abs/2608.18312)): proposes payload hashing for tamper-evidence. Paper only.
- DiscoveryAgent (arXiv [2611.21950](https://arxiv.org/abs/2611.21950)): audit agents at checkpoints, F1=0.965. Paper only.
- Graph of Trace (arXiv [2606.15116](https://arxiv.org/abs/2606.15116)): trace visualisation. Paper only.

**Why it does not survive for us:** The gap is real — no one ships tamper-evident traces. But this is a **systems-engineering and cryptography problem**, not a domain-expertise problem. Building it requires distributed-systems engineering (hash chains, verifiable logs, cryptographic commitments). Domain knowledge adds little. Better-resourced infrastructure teams (the cloud labs, Benchling, or any company with security engineers) are better positioned. **This is real but not ours to fill.**

---

## GAP 5 — Ground-truth datasets from real experiments ✓ SURVIVES (conditional)

**Claim:** No curated dataset exists of raw experimental measurements with documented failure modes, suitable for validating AI-generated biology outputs.

**Negative search:**
- Web search: `"ground truth dataset" "experimental measurement" biology AI validation benchmark "failure modes" curated`. No curated dataset found.
- BioConfoundBench (HuggingFace: silterra/bioconfoundbench): closest match. Uses deterministic bioinformatics tools as labels, not experimental measurements. Failure-class pass rate 1.7%.
- NeurIPS 2026 ICBINB workshop "Failure Modes of AI in Biology": signals active community interest. No datasets released yet.
- SpatialBench-Long: notes published claims don't always reproduce. Uses claims as candidates, not automatic ground truth.
- Image profiling review: argues ground truth limits all benchmarks, suggests community annotation.

**What is actually missing:** A dataset where the ground truth is a real experimental measurement (not a published claim, not a computational label, not an expert answer key), paired with AI outputs for the same measurement, annotated with the specific failure mode when the AI is wrong.

**Why it persists:**
1. **Blocked by data access.** Most labs do not release raw data with failure annotations. Negative results (where the AI was wrong) are especially unpublished.
2. **Annotation is expensive.** Labelling failure modes requires domain expertise and time.
3. **No incentive to curate failure data.** Positive results get published; failures get discarded.

**Who pays:**
- Same buyers as Gap 1 — this dataset is a component of the measurement validation instrument.
- **Benchmark builders** (NeurIPS ICBINB community, FutureHouse, OpenAI LifeSciBench team).

**Conditional survival:** This gap is real but **blocked by data access**. It is buildable only if one has access to raw experimental data with known failure modes — either from one's own bench work, from collaborators, or from the small number of datasets where raw measurements are publicly available (e.g., protein crystal structures in PDB, some imaging datasets). **For someone with bench experience in a specific domain, a narrow-domain v1 is feasible.**

---

## Summary

| # | Gap | Survives? | Persistence reason | Buyer | Buildable by one person? |
|---|-----|-----------|-------------------|-------|--------------------------|
| 1 | Measurement-level validation instrument | ✓ Yes | Junction of domain + ML expertise; benchmarkers took easier path; gap only named in 2026 | Pharma, journals, regulators, AI bio companies | Partially — narrow-domain v1 feasible |
| 2 | Biology-specific UQ | ✗ No | Subsumed by Gap 1; backbone exists (UQLM); engineering problem against better-resourced teams | — | Not our edge |
| 3 | Composable sanity-check library | ✓ Yes (narrowed) | Domain fragmentation; checks seem trivial; no publication incentive; failed prototypes | Agent devs, pharma, biotech | **Yes — domain expertise IS the edge** |
| 4 | Non-forgeable execution traces | ✗ No (for us) | Real gap but systems-engineering problem, not domain problem | — | Not our edge |
| 5 | Ground-truth datasets | ✓ Conditional | Blocked by data access; annotation expensive; no incentive for failure data | Benchmark builders, same as Gap 1 | Only with access to bench data |

**Three gaps survive. Two (1 and 3) are buildable. One (5) is conditional on data access.**

Gaps 1 and 3 are complementary: the sanity-check library (Gap 3) is a component of the measurement validation instrument (Gap 1). A plausible build path is: start with Gap 3 (the checks themselves, from bench experience), then layer Gap 1 on top (the instrument that uses those checks plus statistical calibration against ground truth, drawing on Gap 5 data where available).

---

*Every statement above cites a logged record from log/A-repos.md, log/A-literature.md, or log/A-commercial.md. No claim rests on model knowledge. Negative search evidence is logged in the Phase 5 sections of both logs.*
