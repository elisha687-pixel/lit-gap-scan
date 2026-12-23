# Seed — read this first, every session

Written 2026-12-21. This file exists so a fresh session starts informed instead of
re-deriving what is already settled. Do not re-argue anything here; add to it.

## Goal

Find gaps in AI × life sciences that are real, buildable **by one person with strong
biology, moderate coding, no engineering team and no proprietary data**, and not already
filled. Buildability for that person is the ranking criterion, not importance.

## Who this is for

A translational oncology scientist (paediatric neuro-oncology, 7 years at the bench) who
also builds the analysis tooling for his own experiments. The distinctive asset is **not**
oncology domain knowledge — plenty of people have that. It is having validated
AI-produced measurements against hand-generated ground truth and documented where they
fail: eleven enumerated points in one workflow where a model's judgement rather than code
determines the output, four with no check of any kind, and a case where every integrity
check passed and the answer was still wrong because the property verified was not the
property that mattered.

Rank candidate gaps against **that**, not against the oncology background.

## What four papers already establish (read 2026-12-21)

**Li & Moore, Patterns (2026), "The anatomy of AI agents for in silico biomedical
research", doi 10.1016/j.patter.2026.101732.** Component-level taxonomy of agentic
biomedical systems. Names **"the web-laboratory validation gap"** directly, and frames the
researcher's emerging role as agent engineers who develop, direct and set guardrails.
*Consequence: the gap is articulated in the literature. It is not unnoticed.*

**Nature editorial, 17 Dec 2026, "Is biology AI's biggest challenge?" (Nature 660:617),
doi 10.1038/d41586-026-03979-z.** States that researchers have begun to systematically
explore the limits of AI tools by "categorizing the ways in which an AI model might make a
mistake", and that next year the field "must go further": agree and standardise benchmarks
for predictive tools, and answer *what data are needed to verify that the results in silico
match those in the real world*.
*Consequence: demand is established by the field's own editorial board, four days before
this scan began.*

**Ghareeb et al., Nature 655:497 (2026), "A multi-agent system for automating scientific
discovery" (Robin, FutureHouse).** Hypothesis generation plus data analysis in a
lab-in-the-loop; proposed ripasudil for dry AMD, confirmed in vitro. Literature agents
(Crow, Falcon) and a data-analysis agent (Finch).
*Consequence: literature synthesis is occupied by a well-funded team. Do not enter it.
Also: Robin's validation was performed by humans at a bench, not by the system.*

**Aygün et al., Nature 654:909 (2026), "An AI system to help scientists write expert-level
empirical software" (ERA, Google DeepMind).** LLM plus tree search over code, optimising a
quality metric; beat the CDC ensemble on COVID forecasting, produced 40 scRNA-seq methods
above leaderboard state of the art.
*Consequence: ERA optimises a **scorable** metric — it only works where ground truth is
supplied in advance. That is precisely the condition absent from most wet-lab measurement.*

## What this means for the search

The gap is **not** "nobody noticed". It is "articulated, demanded, and no instrument
exists". That is a better gap, and it changes the single most important query:

> Has anyone built the instrument — a benchmark, eval or validation harness for whether an
> AI-produced scientific measurement should be believed, with real ground truth behind it?

If one exists, this whole exercise is a duplication and must be reported as such.

## Sub-areas to scan, revised

1. **Validation and evaluation infrastructure for AI-generated scientific results.**
   Lead with this. It matches the distinctive asset and the field has just asked for it.
   Not on the original twelve-item list.
2. **Biomarker discovery** (predictive, prognostic, companion diagnostics). Second.
   Genuine domain moat; bottleneck is biological interpretation rather than ML engineering;
   public data abundant.

Explicitly **not** scanned, and why:
- Literature synthesis — FutureHouse owns it (Robin/Crow/Falcon).
- Clinical trial design — no experience, no edge.
- Drug design — an ML arms race against Recursion and Isomorphic.
- Pathology/imaging AI — needs proprietary slides and regulatory clearance.
- EHR mining — blocked by data access.
- Lab automation — needs hardware.
- Regulatory writing — being absorbed by incumbents.

## Terminology the builders would use

For the negative searches, search their words, not ours: evaluation harness, benchmark
suite, agent evaluation, verification layer, provenance, audit trail, data integrity,
ALCOA+, reproducibility framework, ground truth dataset, calibration, selective
prediction, abstention, refusal, uncertainty quantification, human-in-the-loop validation,
model monitoring, silent failure, distribution shift.

"Selective prediction" and "abstention" are the machine-learning terms for what a
biologist would call refusing to answer. Searching only the biology vocabulary will
manufacture a false gap.
