# Sub-area A — Final Summary

**Validation and evaluation infrastructure for AI-generated scientific results.**
Completed: 2026-12-23. Six phases plus adjacent-tools scan.

---

## The question

> Has anyone built the instrument — a benchmark, eval or validation harness for whether an AI-produced scientific measurement should be believed, with real ground truth behind it?

## The answer

**No.** Across 20 repository queries (~50+ repos classified), 16 literature queries (~45 papers catalogued), 5 commercial channels, and an adjacent-tools scan of 30+ AI-for-biology tools, no such instrument exists. The gap is not unnoticed — it was named by multiple 2026 surveys, demanded by Nature's editorial board, and four companies are hiring to build toward it — but nothing has shipped.

## What does exist

- **12+ agent task benchmarks** score whether an AI completes a computational biology task correctly. Ground truth is always a published result or expert answer key, never an independent experimental measurement. Best scores: 14–57% on hard tiers.
- **UQLM** (1,200 stars) is the only adopted uncertainty quantification tool. Domain-agnostic.
- **Multiple surveys and position papers** (2026) name the verification gap explicitly.
- **Case-by-case wet-lab validation** at Google, FutureHouse, and Polyphron. Correct but does not scale.
- **7 prototype sanity-check tools** for AI biology outputs. All abandoned or unadopted.
- **30+ adjacent tools** (SigCurve, FigSmith, CopilotJ, lab-instrument-mcps, BioMCP, etc.) form a large execution ecosystem. Validation features are rare and rudimentary.

## What survives as buildable

| Rank | Gap | Build time | Edge | Risk |
|------|-----|-----------|------|------|
| 1 | **Composable sanity-check library** | Weeks | Domain expertise IS the edge — knowing which checks catch real failures | Adoption (7 prototypes already failed) |
| 2 | **Measurement-level validation instrument** | Months | Junction of bench + ML | Too narrow or scooped by big companies |
| 3 | **Ground-truth dataset** | Byproduct of #2 | Failure-mode annotation from bench experience | Too narrow from one lab |

## Build path

Start with **Rank 1** (sanity-check library). It is the fastest, least risky, strongest domain match, needs no proprietary data, and becomes a component of Rank 2. FigSmith's "Reviewer #2" audit is the design pattern: deterministic, composable, fail-closed checks with clear exit codes.

If Rank 1 gains adoption → build Rank 2 (the instrument) on top of it, using own bench data for ground truth. Release ground-truth dataset (Rank 3) as a byproduct.

If Rank 1 does not gain adoption → the gap is real but the market does not want a tool from a solo builder. That answer is itself valuable before investing months.

## On sub-area B

Sub-area A is conclusive. The distinctive asset (documented failure modes, bench validation experience) maps to validation infrastructure. Sub-area B (biomarker discovery) has genuine domain moat but is a crowded research problem, not a tool-building opportunity. Worth scanning only if Rank 1 doesn't work out.

## Deliverables

| File | Contents |
|------|----------|
| [log/A-repos.md](log/A-repos.md) | Repository landscape: 20 queries, ~50 classified repos, 30+ adjacent tools |
| [log/A-literature.md](log/A-literature.md) | Literature scan: 16 queries, ~45 papers, negative search evidence |
| [log/A-commercial.md](log/A-commercial.md) | Commercial scan: 5 channels, companies, startups, job ads |
| [EXISTS-A.md](EXISTS-A.md) | What exists: 9 sections, every claim traceable to a logged retrieval |
| [GAPS-A.md](GAPS-A.md) | 5 candidates, 3 survive negative search, persistence reasons, buyers |
| [OPPORTUNITIES-A.md](OPPORTUNITIES-A.md) | Feasibility ranking, build path, honest failure modes |

*No claim in any deliverable rests on model knowledge. Every identifier was resolved by retrieval before being written.*
