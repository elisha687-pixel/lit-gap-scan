# Sub-area A — Closed/Commercial Scan Log

Sub-area: Validation and evaluation infrastructure for AI-generated scientific results.
Started: 2026-12-22.
Channels checked: company websites, funding announcements, conference exhibitor lists, job advertisements, big-company product announcements.

---

## Big companies

### Google — Gemini for Science / Computational Discovery / AI co-scientist
- Announced May 2026 at I/O. Prototype built on AlphaEvolve and ERA. Access rolling out at labs.google/science.
- Science Skills package integrates 30+ life-science databases (UniProt, AlphaFold, AlphaGenome, InterPro).
- Validation approach: **case-by-case wet-lab**. AI co-scientist predictions published alongside experimental results in Cell. Some predictions correct, some not. Quoted: "Even for the ones that were not correct, the thinking was extremely good."
- Peer review pilots with ICML, STOC, NeurIPS for "agentic peer review and scientific validation."
- **No standalone validation product.** Validation is embedded in the discovery loop, not offered as an independent instrument.
- Source: [Google blog](https://blog.google/innovation-and-ai/technology/research/gemini-for-science-io-2026/), [IEEE Spectrum](https://spectrum.ieee.org/ai-co-scientist)

### OpenAI — LifeSciBench
- June 2026: announced LifeSciBench, described as an expert-built benchmark for extracting, reconciling and auditing scientific evidence.
- No wet-lab validation product found. No further details on LifeSciBench beyond the announcement page.
- Source: [OpenAI](https://openai.com/cs-CZ/index/introducing-life-sci-bench/)

### Anthropic
- Biomni blind evaluation: protocol and design matched postdoc with 5+ years' experience.
- No standalone validation product.
- Source: [Anthropic research](https://www.anthropic.com/research/accelerating-scientific-research)

### Microsoft Research
- No relevant validation product or announcement found in search.

---

## Funded startups

### Polyphron (New York)
- **Funding:** $20M seed (Quiet Capital, Gradient, Haystack, Compound) + $81.5M Series A. Total ~$101.5M.
- **What they build:** "Physical verification layer for AI-driven biology." Lab-grown human tissue from donor-diverse sources to test AI-generated drug predictions before clinical trials.
- **Status:** Early-stage. No job postings found. No shipped product visible.
- **Team:** Matthew Osman (CEO), George Pilitsis (COO, ex-Ginkgo Datapoints).
- **Assessment:** Closest to SEED.md's "validation instrument" concept, but wet-lab physical verification, not computational. Well-funded but pre-product.
- Sources: [Dealroom](https://dealroom.co/news/182397-polyphron-lands-81-5m-series-a-to-verify-ai-drug-predictions-in-human-ti/), [StartupResearcher](https://www.startupresearcher.com/news/polyphron-raises-usd20-million-to-build-physical-verification-layer-for-ai-driven-biology), [HPCWire](https://www.hpcwire.com/off-the-wire/polyphron-raises-20m-to-build-physical-verification-layer-for-ai-driven-biology/)

### 10x Science
- **Funding:** $4.8M seed (Initialized Capital, Y Combinator).
- **What they build:** AI-powered platform to characterise and prioritise AI-generated drug candidates. Uses mass spectrometry data with AI agents.
- **Assessment:** Drug-candidate triage, not general scientific measurement validation.
- Sources: [BeamStart](https://beamstart.com/news/ai-is-spitting-out-more-17768743077787), [InforCapital](https://inforcapital.com/news/ai-is-spitting-out-more-potential-drugs-than-ever-this-startup-wants-to-figure-out-which-ones-matter/)

### FutureHouse / Edison Scientific
- **Platform:** Launched May 2025 with four agents (Crow, Falcon, Owl, Phoenix). Web interface and API.
- **Validation status:** MIT News reports FutureHouse "will soon get to a point where its agents can use the raw data from research papers to test the reproducibility of its results and verify conclusions." **Future aim, not shipped.**
- **Edison Scientific (FutureHouse's lab arm)** is hiring "Scientific Evals" — designing realistic biological benchmarks and curating datasets. $160K–$300K, in-office. **This confirms they are building evaluation infrastructure now.**
- LAB-Bench and LABBench2 benchmarks are FutureHouse products (open-source, academic benchmarks, not commercial validation tools).
- Sources: [FutureHouse](https://www.futurehouse.org/news/launching-futurehouse-platform-ai-agents), [MIT News](https://news.mit.edu/2025/futurehouse-accelerates-scientific-discovery-with-ai-0630), [Edison Scientific jobs](https://job-boards.greenhouse.io/edisonscientific/jobs/5003678007)

---

## Established platforms (adjacent, not validation-specific)

### Benchling
- Positioning as "scientific operating system." Moving toward AI-assisted regulatory validation.
- "Living validation packages" for biologics licence applications — maps experimental data to FDA requirements. **Regulatory compliance automation, not scientific ground-truth validation.**
- Hiring "Research Engineer, Model Evaluation and Improvement" — building evaluation tasks from scientific data, working with frontier AI labs. Multiple postings (Aug–Nov 2026).
- Sources: [Benchling blog](https://www.benchling.com/blog/benchling-automation-closing-the-lab-in-a-loop), [a16z jobs](https://jobs.a16z.com/jobs/benchling/6f74767c-0e7a-446b-84bf-5c04c270cb13--research-engineer-model-evaluation-and-improvement)

### Cloud labs (infrastructure for experimental validation, not validation tools)
- **Ginkgo Bioworks Cloud Lab:** Launched March 2026. Autonomous lab execution from $39/run. Infrastructure for anyone who wants to validate predictions experimentally.
- **Emerald Cloud Lab:** Second commercial facility opened 2026. Remote execution model.
- **Strateos:** Claims 8-day-to-6-hour cycle reduction with AI + cloud lab (company claim).
- These provide **execution infrastructure** — you could build a validation instrument on top of them, but they don't themselves validate AI outputs.
- Sources: [Scientific American](https://scientificamerican.com/article/openai-and-ginkgo-bioworks-show-how-ai-can-accelerate-scientific-discovery), [PDP Spectra](https://pdpspectra.com/blog/lab-automation-robotics-2026)

### MLOps trackers
- **Weights & Biases:** ML experiment tracking leader. Minimal biology-specific features. No scientific measurement validation.
- **Comet ML:** Similar. Opik product for LLM evaluation.
- **Neptune.ai:** Sunsetting March 2026, joining OpenAI.
- **Assessment:** These track ML training runs, not scientific experiments or measurements.

### Sequencing (company)
- Hiring "AI Bioinformatics Benchmarking Engineer" — validation infrastructure for genomics AI. VCF and genomic dataset experience required.
- Source: [Lerer Hippeau jobs](https://jobs.lererhippeau.com/companies/sequencing-2/jobs/78204388-ai-bioinformatics-benchmarking-engineer)

### Lila Sciences
- Hiring ML scientist co-op for biological reasoning evaluation and benchmark datasets.
- Source: [Greenhouse](https://job-boards.greenhouse.io/lilasciences/jobs/4294212009)

---

## Conference exhibitor scan

Searched: NeurIPS 2026, ISMB 2026, Bio-IT World 2026, SLAS 2026, Future Labs Live 2026, AI Engineering Biology & Beyond 2026.

- **ValGenesis** at KENX Europe 2026: AI-assisted validation for regulated workflows. Pharma GxP, not scientific ground truth.
- **Danu Insights** at London Lab Live: "accelerating and de-risking biotech R&D with AI." Not further characterised.
- **National Academies workshop (Sep 2026):** Agenda covers rigorous evaluation for scientific discovery, medicine, biology. Policy-level, not a commercial product.
- **MAQC2026 (Brescia, Sep 2026):** Measurement quality programme. Potentially relevant but no exhibitor data found.
- No exhibitor at any searched conference specifically marketed a validation instrument for AI-produced scientific measurements.

---

## Job advertisement signal

Job ads are the best public signal of what is being built and has not shipped (per CLAUDE.md).

| Company | Role | Signal |
|---|---|---|
| Edison Scientific (FutureHouse) | Scientific Evals | Building biological benchmarks and evaluation datasets. $160K–$300K. |
| Benchling | Research Engineer, Model Evaluation and Improvement | Building eval tasks from scientific data. Multiple postings. |
| Sequencing | AI Bioinformatics Benchmarking Engineer | Validation infrastructure for genomics AI. |
| Lila Sciences | ML Scientist (Co-Op) | Biological reasoning evaluation and benchmark datasets. |
| Turing | Research Engineer, Frontier Data | Evaluation harnesses and verifier-based training incl. biology. |
| Anthropic | Research Operations, External Artifacts | Ground truth across research teams. |

**Pattern:** At least 4 companies are actively hiring to build scientific evaluation infrastructure in biology (Edison Scientific, Benchling, Sequencing, Lila Sciences). None has shipped a product yet — these are build-phase roles.

---

## Summary

**What exists commercially:**
1. Case-by-case wet-lab validation of AI predictions (Google co-scientist → Cell paper, FutureHouse Robin → in vitro)
2. Regulatory compliance automation (Benchling "living validation packages")
3. Cloud lab infrastructure for experimental validation ($39/run Ginkgo, ECL, Strateos)
4. Well-funded startup building tissue-based verification (Polyphron, $101.5M, pre-product)
5. Drug candidate triage platform (10x Science, $4.8M)
6. Academic benchmarks from commercial entities (LAB-Bench/LABBench2 from FutureHouse)
7. ML experiment tracking platforms (W&B, Comet — not scientific validation)

**What does NOT exist commercially:**
No company offers a general-purpose instrument that:
- Takes an AI-produced scientific measurement
- Compares it against real experimental ground truth
- Returns a calibrated assessment of whether that measurement should be believed
- With documented failure modes and error characteristics

The closest approach (Polyphron) uses physical tissue, not computation, and has not shipped.

**Job ads confirm:** At least 4 companies are hiring now to build scientific evaluation infrastructure. This is an active construction site, not an empty field — but nothing is finished.

**The gap from SEED.md survives Phase 3.**
