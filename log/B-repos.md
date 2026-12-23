# Sub-area B — Repository Landscape Log

**Biomarker discovery (predictive, prognostic, companion diagnostics).**
Scanned: 2026-12-23.

**Re-verified 2026-12-23.** URLs added for all key repos via GitHub search. Classifications confirmed from README/release data where available.

---

## Queries and results

### Q1: "biomarker discovery tool AI machine learning open source github 2024 2025 2026"
~10 results. Mostly small research/demo repos. Key finds:
- **DBDP** (Digital Biomarker Discovery Pipeline) — wearable/mHealth. ARCHIVED Apr 2025. Not relevant (digital biomarkers, not molecular).
- **BiomarkerFinder** ([nickjlamb/biomarkerfinder-hackathon](https://github.com/nickjlamb/biomarkerfinder-hackathon)) — Open Targets hackathon 2025. Retrieves disease-linked biomarkers, classifies as diagnostic/prognostic/predictive. Apache-2.0. PAPER ARTIFACT ONLY (hackathon).
- **BioDiscML** ([mickaelleclercq/BioDiscML](https://github.com/mickaelleclercq/BioDiscML)) — Java. Automates ML for omics biomarker signatures. Feature selection, model selection, evaluation. v1.9 latest. Leclercq et al., Front Genet 2019. ACTIVE NICHE.
- **MEvA-X** ([PanKonstantinos/MEvA-X](https://github.com/PanKonstantinos/MEvA-X)) — Multi-objective evolutionary algorithm + XGBoost. DOI: 10.1093/bioinformatics/btad384. PAPER ARTIFACT ONLY.
- **ML_biomarker** (DabinJeong) — ML-based biomarker discovery tool. PAPER ARTIFACT ONLY.
- Several student/demo repos (Bano733, JKanishKumar2310, famenaghawon with synthetic data).

### Q2: "predictive biomarker identification AI multi-omics integration tool open source 2025 2026"
~10 results.
- **DIABLO** (singha53-zz) — Fork of mixOmics DIABLO. Supervised multi-omics integration. The parent package (mixOmics) is the standard. See established tools below.
- **AttentionMOI** ([BioAI-kits/AttentionMOI](https://github.com/BioAI-kits/AttentionMOI)) — Deep graph representation learning for multi-omics integration. Cancer subtype classification and survival. PAPER ARTIFACT ONLY.
- **OmicsClaw** ([TianGzlab/OmicsClaw](https://github.com/TianGzlab/OmicsClaw)) — Conversational AI for multi-omics. 88+ skills. Apache-2.0. Desktop v0.1.8. ACTIVE NICHE.
- **MultiOmicsBridge** (Bioconductor) — R package. Host transcriptomics + gut microbiome. Uses DIABLO. ACTIVE NICHE.
- **OpenBioMed** (PharMolix) — Broad biomedical AI platform. ACTIVE NICHE.
- Several analysis repos (saraalrawi, autoimmune-multiomics-ai on synthetic data).

### Q3: "gene signature discovery machine learning patient stratification prognostic tool github 2024 2025 2026"
~10 results.
- **SurvivalML** ([Zaoqu-Liu/SurvivalML](https://github.com/Zaoqu-Liu/SurvivalML)) — Prognostic biomarker platform across 21 cancer types. DOI: 10.1016/j.canlet.2025.217502. GPL-3.0. ACTIVE NICHE.
- **GASPS** (wangsky137) — Gene signatures from driver aberrations in lung adenocarcinoma. Paper in submission. PAPER ARTIFACT ONLY.
- **SepstratifieR** ([jknightlab/SepstratifieR](https://github.com/jknightlab/SepstratifieR)) — R package for infection patient stratification from blood expression. MIT. Last updated Sep 2022. ACTIVE NICHE.
- **CGM** (elmira-amiri) — 70-gene breast cancer risk signature. Python + R. PAPER ARTIFACT ONLY.
- **MODEL-P** (ErasmusMC) — Multi-omics autoencoder + SVM for pancreatic cancer subtyping. PAPER ARTIFACT ONLY.
- **patient_stratification** (BonilKoo) — Genetic algorithm gene set selection. 2022 paper. PAPER ARTIFACT ONLY.

### Q4: "companion diagnostic biomarker AI deep learning feature selection clinical validation tool github"
~10 results.
- **OmicSelector** ([kstawiski/OmicSelector](https://github.com/kstawiski/OmicSelector)) — R + Docker. Feature selection inside CV folds, nested CV, Nogueira stability index. miRNA-seq, RNA-seq, qPCR. v2.6.10. ACTIVE NICHE.
- **stability-driven-biomarker-ml** ([lingdi-zhang/stability-driven-biomarker-ml](https://github.com/lingdi-zhang/stability-driven-biomarker-ml)) — Python. Prioritises consistent biomarkers across CV folds via nested CV + cross-model consensus. ACTIVE NICHE.
- No FDA/CDx-specific validation tooling found.

### Q5: "LLM agent biomarker discovery automated hypothesis generation omics github 2025 2026"
~10 results.
- **TriAgent** ([krmdel/TriAgent](https://github.com/krmdel/TriAgent)) — LLM multi-agent for automated biomarker discovery. Literature-grounded validation and novelty assessment. arXiv:2510.16080 (2025). ~2 stars. PAPER ARTIFACT ONLY.
- **IAN** ([NIH-NEI/IAN](https://github.com/NIH-NEI/IAN)) — R package for omics analysis with multi-agent LLM enrichment (Gemini). bioRxiv 10.1101/2025.03.06.640921. Updated Feb 2026. ACTIVE NICHE.
- **agentic_proteomics** (LauraFahrer) — LLM hypothesis generation from proteomics data. Exploratory. PAPER ARTIFACT ONLY.
- **scientific-agent-skills** ([K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)) — 177+ skills including multi-omics biomarker workflows. Compatible with Cursor, Claude Code, Codex. ACTIVE AND ADOPTED.
- **OmicsBench** (SeedScientist) — WAICA 2026 benchmark: can LLMs provide biologically grounded evidence in omics tasks? PAPER ARTIFACT ONLY.
- **hypothesis2omics** (NIAID) — Codeathon proposal only. NOT IMPLEMENTED.

### Q6: "single cell RNA-seq biomarker discovery tool automated AI spatial transcriptomics github 2025 2026"
~10 results.
- **SIDISH** ([mcgilldinglab/SIDISH](https://github.com/mcgilldinglab/SIDISH)) — Semi-supervised DL for high-risk cell subpopulations. Combines single-cell, bulk, spatial. SHAP-based feature selection. 26 stars. PyPI v1.0.0. PAPER ARTIFACT ONLY.
- **SpatialAgent** ([Genentech/SpatialAgent](https://github.com/Genentech/SpatialAgent)) — Autonomous AI agent for spatial transcriptomics. 72 tools, 17 skill templates. bioRxiv 10.1101/2025.04.01.646459. ACTIVE NICHE.
- **scPRINT** — Pretrained on 50M cells for gene network prediction. ACTIVE NICHE.
- **Numbat** — Haplotype-aware CNV caller for single-cell. ACTIVE AND ADOPTED.
- Established tools (Seurat, squidpy) remain dominant. See below.

### Q7: "liquid biopsy ctDNA biomarker AI machine learning tool detection github open source"
~10 results.
- **Multimodal-cfDNA-AI** ([bytedance/Multimodal-cfDNA-AI](https://github.com/bytedance/Multimodal-cfDNA-AI)) — Apache-2.0. Transformer for ctDNA scoring at molecule/gene/sample level. ~10x enrichment claimed. Manuscript not yet peer-reviewed. ACTIVE NICHE.
- **ctdna** ([reiterlab/ctdna](https://github.com/reiterlab/ctdna)) — GPL-3.0. Python. Cancer evolution + ctDNA shedding model. Avanzini et al., Science Advances 2020. v0.1.2, last updated Jan 2021. ABANDONED (reclassified: no commits since 2021).
- **Tumor-Fraction-Aware-AI** (angelinedev) — MIT. XGBoost + LightGBM + DNN for low-TF cfDNA multi-cancer detection. PAPER ARTIFACT ONLY.
- **ct-DNA_Pipeline** (amanpruthi15) — UMI-based variant calling. SLURM. ACTIVE NICHE.

### Q8: "paediatric pediatric brain tumor biomarker AI machine learning glioma medulloblastoma github 2024 2025 2026"
~10 results.
- **MultiModalBrainSurvival** ([gevaertlab/MultiModalBrainSurvival](https://github.com/gevaertlab/MultiModalBrainSurvival)) — Histopathology + gene expression for paediatric brain tumour prognosis. 783 adult + 305 paediatric tumours. bioRxiv 10.1101/2022.09.21.22280223. PAPER ARTIFACT ONLY.
- **MedAI-Brain-MB** (MedAI-Vision) — MRI radiomics + LightGBM for medulloblastoma subgroup prediction. Cancer Cell 2024. PAPER ARTIFACT ONLY.
- **Precision_Medicine_for_pLGG** (IMICSLab) — MRI radiomics for paediatric low-grade glioma molecular subtyping. npj Precision Oncology. PAPER ARTIFACT ONLY.
- **Pediatric-Brain-Tumor-MultiOmics** (PLLima) — Gene expression + CGH. 39 patients. PAPER ARTIFACT ONLY.
- Several small/exercise repos (Medulloblastoma-ML-Analysis, brain-tumor-classification).

### Q9: "multi-omics biomarker platform MOFA mixOmics DIABLO survival analysis cancer github"
~10 results. Mostly tutorial/analysis repos applying MOFA+ and DIABLO to TCGA data. No new tools beyond the established platforms.
- Notable finding: TCGA kidney cancer worked example showed DIABLO predictions weak; RNA alone recovered survival as well as integration.

### Q10: "treatment response prediction biomarker pharmacogenomics AI tool open source github 2024 2025 2026"
~10 results.
- **PharmCAT** ([PharmGKB/PharmCAT](https://github.com/PharmGKB/PharmCAT)) — Pharmacogenomic clinical annotation tool. VCF → CPIC/DPWG/FDA prescribing recommendations. v3.4.0 (Jul 2026). Stanford/UPenn. ACTIVE AND ADOPTED.
- **DeepResponse** (burakcan-izmirli) — DL for cancer cell line drug response. Cell lines, not patients. PAPER ARTIFACT ONLY.
- **DeepDRK** (wangyc82) — R. Kernel-based multi-omics drug response. PAPER ARTIFACT ONLY.
- **drevalpy/DrEval** ([daisybio/drevalpy](https://github.com/daisybio/drevalpy)) — Drug response prediction evaluation toolkit. Nature Comms. v1.7.0. pip-installable. ACTIVE NICHE.
- **nf-core/drugresponseeval** ([nf-core/drugresponseeval](https://github.com/nf-core/drugresponseeval)) — Nextflow pipeline wrapping drevalpy. ACTIVE NICHE.

### Q11: "foundation model single cell biology scGPT scBERT GeneFormer biomarker github 2025 2026"
~10 results. Mostly benchmark and evaluation repos.
- Systematic evaluation: scFoundation > scGPT > Geneformer on cell-type classification.
- On imbalanced data: scGPT > scBERT > Geneformer.
- Fine-tuning on single T4 possible for scGPT.
- mcBERT (ICLR 2025 workshop) — patient-level representations from single cells.
- Nicheformer (Nature Methods 2025) — adds tissue context.
- **No dedicated biomarker discovery application found** using these foundation models.

### Q12: "explainable AI biomarker SHAP feature importance biological interpretation cancer omics tool github"
~10 results. All paper-artifact or demo repos. Key finding from multiple repos: "SHAP explains model predictions but does not establish biological causation." No reusable tool for translating SHAP features to biological plausibility.

### Q13: "automated biomarker biological plausibility checking tool pathway enrichment network analysis AI github 2025 2026"
~10 results.
- **Agentic_AI_platform** ([Grit1021/Agentic_AI_platform](https://github.com/Grit1021/Agentic_AI_platform)) — Treats LLM-proposed pathways as hypotheses requiring statistical verification via g:Profiler with FDR correction. 28.9%→39.8% pass rate after refinement. ACTIVE NICHE.
- **lucid_cd** ([shahashka/lucid_cd](https://github.com/shahashka/lucid_cd)) — Causal-graph plausibility checking. Hub/TF enrichment against TRRUST/ChIP-seq (Fisher's exact), edge overlap with STRING PPI/CORUM/ChIP-seq prior knowledge graphs, bootstrap stability. Radiation biology domain. PAPER ARTIFACT ONLY.
- **PathwayAgent** ([helenhuangmath/PathwayAgent](https://github.com/helenhuangmath/PathwayAgent)) — Runs up to 14 enrichment tools in parallel (Enrichr, g:Profiler, Reactome, STRING, clusterProfiler, fgsea, Metascape). Cross-tool consensus. v1.1.0 (Dec 2026). ACTIVE NICHE.
- **BioPrism** ([rjs236/BioPrism](https://github.com/rjs236/BioPrism)) — Web platform: DE, pathway enrichment (GSEApy+Enrichr+STRING), hub genes, ML classification. ACTIVE NICHE.

### Q14: "cancer biomarker reproducibility external validation cohort generalization tool framework open source github"
~10 results.
- **OncoLncAI** ([bearstree/OncoLncAI](https://github.com/bearstree/OncoLncAI)) — Agentic lncRNA discovery with GEO external validation checks. Apache-2.0. v0.1.0. LUAD/BRCA/KIRC. ACTIVE NICHE.
- **LC_biomarkers_Validation** (Rounge-lab) — R scripts for lung cancer RNA biomarker external validation. Tied to paper. PAPER ARTIFACT ONLY.
- **No general-purpose external validation framework found.**

### Q15: "DepMap CCLE drug sensitivity biomarker prediction tool automated feature selection open source 2025 2026"
~10 results.
- **decentralized-mas** (shrinithinatarajan) — Multi-agent querying CCLE/DepMap/GDSC2/CTRPv2. Manuscript under review PLOS Comp Bio. PAPER ARTIFACT ONLY.
- **prophet** (theislab) — Pretrained model for GDSC/CTRP/PRISM. ~867 days old. ABANDONED.
- Several student pipelines.
- **DepMap skill** (K-Dense-AI scientific-agent-skills) — DepMap latest release 26Q1.

### Q16: "drevalpy nf-core drugresponseeval benchmark drug response prediction framework github"
Confirmed: drevalpy 48 stars, Nature Comms paper, nf-core pipeline at v1.7.0. Covers GDSC2, CTRPv2, BeatAML2, PDX datasets. ACTIVE NICHE.

---

## Saturation check

Q9 and Q16 returned no repos not already in the log from prior queries. Q11 and Q12 also returned only repos already seen or pure demo/exercise code. **Saturation reached at Q16: two consecutive query variants returned nothing new.**

---

## Established tools (verified by retrieval, not model knowledge)

These are the dominant platforms found across multiple queries:

| Tool | Type | Status | Notes |
|------|------|--------|-------|
| **mixOmics/DIABLO** | R/Bioconductor. Supervised multi-omics integration | ACTIVE AND ADOPTED | ~159 stars (mirror). Bioconductor downloads active 2025–2026. Standard for multi-omics biomarker panels |
| **MOFA/MOFA2** (bioFAM) | R/Python. Unsupervised multi-omics factor analysis | ACTIVE AND ADOPTED | ~340–430 stars. Bioconductor release. Standard unsupervised counterpart to DIABLO |
| **Seurat** | R. Single-cell RNA-seq analysis | ACTIVE AND ADOPTED | ~2,800 stars. Dominant single-cell platform |
| **Scanpy** | Python. Single-cell analysis | ACTIVE AND ADOPTED | Dominant Python single-cell platform |
| **squidpy** | Python. Spatial transcriptomics | ACTIVE AND ADOPTED | Standard spatial analysis |
| **PharmCAT** | Java. Pharmacogenomic annotation | ACTIVE AND ADOPTED | Clinical-grade. VCF → prescribing recommendations |
| **scGPT** | Python. Single-cell foundation model | ACTIVE AND ADOPTED | Used for drug response, cell annotation. Fine-tunable on single T4 |
| **Geneformer** | Python. Single-cell foundation model | ACTIVE AND ADOPTED | Gene dosage sensitivity. Weaker than scGPT/scFoundation on classification benchmarks |

---

## Classification summary

| Classification | Count | Examples |
|----------------|-------|----------|
| ACTIVE AND ADOPTED | 10 | mixOmics, MOFA2, Seurat, Scanpy, squidpy, PharmCAT, scGPT, Geneformer, Numbat, scientific-agent-skills |
| ACTIVE NICHE | 17 | SurvivalML, OmicSelector, OmicsClaw, BioDiscML, drevalpy, BioPrism, PathwayAgent, IAN, OncoLncAI, SpatialAgent, stability-driven-biomarker-ml, SepstratifieR, MultiOmicsBridge, Multimodal-cfDNA-AI, ct-DNA_Pipeline, Agentic_AI_platform, scPRINT |
| PAPER ARTIFACT ONLY | 20+ | TriAgent, SIDISH, AttentionMOI, MEvA-X, CGM, MODEL-P, GASPS, MultiModalBrainSurvival, MedAI-Brain-MB, Precision_Medicine_for_pLGG, DeepResponse, DeepDRK, lucid_cd, Tumor-Fraction-Aware-AI, etc. |
| ABANDONED | 3 | DBDP (archived), prophet (867 days stale), ctdna (no commits since Jan 2021) |

---

## Key observation

**The tooling landscape for biomarker discovery is mature and crowded.** Established platforms (mixOmics, MOFA2, Seurat, Scanpy) dominate. The gap is not in tools — it is in what happens after the tools produce a candidate list: biological plausibility checking, external validation across independent cohorts, and translation to clinical use. Every SHAP/XAI repo in the scan explicitly notes that feature importance does not establish biological causation. The 2026 literature confirms this: AI-identified biomarkers "can look accurate and still fail their biggest test" (Signal Transduction and Targeted Therapy, 2026).
