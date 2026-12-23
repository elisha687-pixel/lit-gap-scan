# Opportunities — Sub-area A

**Ranked by what one person could actually build.**
Written: 2026-12-23. Inputs: GAPS-A.md (three surviving gaps), SEED.md (profile and distinctive asset).

The ranking criterion from SEED.md: buildability for one person with strong biology, moderate coding, no engineering team and no proprietary data. Not importance.

---

## Rank 1 — Composable sanity-check library for AI biology outputs

**From:** Gap 3 (narrowed).

### Does it need data we can get?

No proprietary data needed. The checks come from domain knowledge — what can go wrong when an AI produces a biological measurement or analysis. The eleven failure modes in SEED.md are the initial check list. Additional checks come from published benchmarks' failure analyses (BioConfoundBench 1.7% failure-class pass rate; "Beyond fabrication" 87–95% false acceptance; BioAgent-DF evidence-swap stability) and from the abandoned prototypes' own check inventories (Invaria's 15 checks, bioverify's database lookups).

### Does domain expertise give a real edge?

**Yes — this is the strongest match to the distinctive asset.** The hard part is not engineering (each check is a simple function). The hard part is knowing WHICH checks matter, what failure modes actually occur in practice, and what a "correct" result looks like for each measurement type. Seven prototypes have been built and abandoned or unadopted — the pattern is clear: ML engineers build checks they think should exist; bench scientists know which checks actually catch real failures. The SEED.md case — where every integrity check passed and the answer was still wrong because the property verified was not the property that mattered — is exactly the kind of knowledge that makes this library worth building and hard to replicate from outside the lab.

### Could a useful v1 be built solo in weeks?

**Yes.** The scope for v1:
- A Python package (pip-installable).
- Checks organised by measurement type (initially: the domain you know best from bench work).
- Each check is a pure function: input → pass/fail/warning + reason.
- Checks are composable: chain them into a pipeline, fail-closed by default.
- Tests for every check (this is what distinguishes it from the prototypes — a check without a test is not a check, it is a claim).
- Documentation that explains not just WHAT each check does but WHY it exists — the failure mode it prevents, with a concrete example.

The engineering is weeks of work. The domain knowledge behind the check selection is years of bench experience, already in hand.

### What would validate it cheaply?

1. **Run it against published benchmark outputs.** Take BixBench, CORE-Bench or PaperBenchX results. Show: (a) which AI outputs the library flags, and (b) whether flagged outputs are actually wrong. If the library catches failures that the benchmarks' own scoring misses, that is a compelling demonstration.
2. **Run it against one's own bench data.** The SEED.md workflow with eleven failure modes is a ready-made validation set.
3. **Offer it to the agent-building teams.** Edison Scientific (FutureHouse), Benchling and the academic groups behind BixBench, LABBench2, CORE-Bench are all building agents and need exactly this. If one team adopts it, the library is validated by use.

### What is the honest failure mode?

**Adoption.** Seven prototypes already exist and none has traction. The risk is building the eighth abandoned prototype. The mitigation is:
1. Start narrow (one domain, deeply tested) rather than broad (many domains, shallow).
2. Ship as a dependency, not a standalone tool — integrate with an existing agent framework (MCP tool, LangChain tool, or direct import) so adoption is a one-line install, not a workflow change.
3. Write checks from bench experience, not from what sounds important. The prototypes that failed were written by people guessing at what might go wrong. Checks grounded in documented real failures are qualitatively different.

**Second failure mode: scope creep.** The temptation is to cover every biology domain. Don't. A library of 20 deeply-tested checks for one measurement type, with concrete failure examples, is more useful than 200 untested checks across all of biology.

### Verdict

**Build this first.** It is the fastest path to something useful, the strongest domain-expertise match, needs no proprietary data, and has the clearest validation path. It also becomes the foundation for Rank 2.

---

## Rank 2 — Measurement-level validation instrument

**From:** Gap 1 (the core SEED.md gap).

### Does it need data we can get?

**Partially.** The instrument needs ground truth — real experimental measurements to compare against AI outputs. Sources:
- **Own bench data:** the SEED.md workflow provides ground truth for one measurement type. Available immediately.
- **Public structural data:** PDB crystal structures for protein structure prediction validation. AlphaFold vs PDB is well-explored, but the validation *instrument* (not just the comparison) is not.
- **Public imaging data:** some cell imaging datasets have expert-curated ground truth.
- **Collaborator data:** paediatric neuro-oncology colleagues may share measurement data with known outcomes.

A v1 for one measurement type is feasible. A general-purpose instrument across measurement types requires Gap 5 (ground-truth datasets), which is data-access-blocked.

### Does domain expertise give a real edge?

**Yes, at the junction.** This requires both domain knowledge (what constitutes valid ground truth, what failure modes matter) and ML engineering (calibration, uncertainty quantification). The SEED.md profile sits at this junction. However, the ML-engineering side is non-trivial — building proper calibration requires statistical expertise beyond "moderate coding". This is where the difficulty increases relative to Rank 1.

### Could a useful v1 be built solo in weeks?

**Months, not weeks.** The components:
1. Ground-truth registry for one measurement type (days).
2. Comparison engine: measurement-type-aware comparison with appropriate distance metrics (days).
3. Calibration layer: convert raw comparison to calibrated confidence (weeks — requires the statistical methodology from arXiv [2608.23524](https://arxiv.org/abs/2608.23524) and Ohnuma et al.).
4. Sanity-check pipeline: integrate Rank 1's library as a pre-filter (days, if Rank 1 is built first).
5. Verdict output: calibrated "believe / uncertain / reject" with reasons (days).

Total: 2–3 months for a narrow-domain v1. This is realistic for one person, but it is a project, not a weekend.

### What would validate it cheaply?

1. **Run it on own bench data.** Take AI-generated measurements from the SEED.md workflow. Show: (a) the instrument correctly identifies which measurements should not be believed, and (b) it identifies them before they reach the bench.
2. **Run it against AlphaFold vs PDB.** Well-understood domain, but show the instrument gives calibrated confidence (not just RMSD), and that calibration is reliable.
3. **Submit as a tool paper.** The methodology exists (measurement validation framework, Ohnuma protocol). A working implementation with demonstrated calibration on real data is publishable.

### What is the honest failure mode?

**Too narrow to matter, or too broad to finish.** A v1 for one measurement type may be useful only to the person who built it. A general instrument requires ground truth across many measurement types (Gap 5), which is blocked by data access.

**Second failure mode: the big companies get there first.** Edison Scientific, Polyphron and Google AI for Science are all building toward this. If they ship a measurement validation tool in 2027, a solo effort becomes irrelevant. The mitigation: Rank 1 (the checks library) has standalone value regardless. Build it first, then assess whether the instrument still needs building.

**Third failure mode: the statistical calibration is harder than it looks.** Proper calibration requires a substantial validation set. With limited ground truth for one measurement type, the calibration may be unreliable. The mitigation: start with fail-closed deterministic checks (Rank 1) and add probabilistic calibration only where the data supports it.

### Verdict

**Build this second, after Rank 1 is shipped.** The sanity-check library (Rank 1) is a component of this instrument and de-risks the broader project. If Rank 1 gains adoption, Rank 2 is the natural next step — with a user base providing data and feedback.

---

## Rank 3 — Ground-truth datasets from real experiments

**From:** Gap 5 (conditional).

### Does it need data we can get?

**This IS the data problem.** Sources:
- Own bench data: available, but narrow (one measurement type, one lab, one disease context).
- PDB: protein structures with crystallographic resolution. Widely available.
- Published raw data: some journals mandate data deposition. Quality varies.
- Collaborator data: requires agreements, ethics approvals, time.

### Does domain expertise give a real edge?

**For annotation, yes.** Labelling failure modes — why an AI got this measurement wrong, what category of error it is, whether the failure is detectable — requires bench experience. For curation and infrastructure, no — dataset hosting and formatting is engineering.

### Could a useful v1 be built solo in weeks?

**Only if using own bench data.** A curated dataset of AI-generated measurements vs hand-generated ground truth from one's own experiments, annotated with failure modes, is feasible. It is also very narrow — one measurement type from one workflow. Whether "narrow but real" beats "nothing" for the community depends on whether others can contribute data in the same format.

### What would validate it cheaply?

Release on HuggingFace with a datasheet (what it covers, what it does not, known limitations). If benchmark builders (BioConfoundBench, ICBINB workshop) or agent teams cite or extend it, that is validation.

### What is the honest failure mode?

**Too narrow.** One person's data from one measurement type does not generalise. The community needs datasets across measurement types, organisms and experimental contexts. A single-lab dataset may be useful as a demonstration but not as a standard.

**Second failure mode: scooped by a consortium.** The NeurIPS ICBINB workshop and similar efforts may produce community-curated datasets in 2027. A solo effort is likely absorbed into a larger initiative, which is fine for the field but provides no defensible position.

### Verdict

**Build this as a component of Rank 2, not as a standalone project.** The ground-truth data curated for the measurement validation instrument (Rank 2) can be released as a dataset. This is more useful as a byproduct of building the instrument than as a standalone deliverable.

---

## Build path

```
Rank 1: Sanity-check library          → weeks, ship as Python package
         ↓ (becomes a component of)
Rank 2: Measurement validation instrument → months, narrow-domain v1
         ↓ (releases as a byproduct)
Rank 3: Ground-truth dataset           → released alongside Rank 2
```

**Start with Rank 1.** It is the fastest, least risky, strongest domain-match, and de-risks everything that follows. If it gains adoption, the build path continues. If it does not, the honest answer is that the gap is real but the market does not want a tool from a solo builder — and that information is itself valuable before investing months in Rank 2.

---

## Should we scan sub-area B (biomarker discovery)?

Sub-area A is conclusive. Three opportunities, a clear build path, and a strong match to the distinctive asset. Sub-area B has a different profile:
- **Domain moat:** genuine (paediatric neuro-oncology is narrow enough that domain knowledge is rare).
- **Data:** public (GEO, TCGA, cBioPortal).
- **Competition:** crowded — many teams with more data, more compute, and more engineering.
- **Buildability:** a biomarker discovery tool is a research project, not a product. The output is a paper, not a tool.

**Recommendation:** Sub-area B is worth scanning only if Rank 1 from sub-area A does not work out. The distinctive asset (documented failure modes, bench validation experience) is better deployed on validation infrastructure than on biomarker discovery.

---

*Every statement cites a logged record or the SEED.md profile. No claim rests on model knowledge.*
