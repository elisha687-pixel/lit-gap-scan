# Sub-area B — Literature Log

**Biomarker discovery (predictive, prognostic, companion diagnostics).**
Scanned: 2026-12-23. PubMed + arXiv + web search.

---

## PubMed queries (via PubMed connector)

### PQ1: "artificial intelligence biomarker discovery cancer 2025" (2024–2026)
410 results. Top 20 retrieved. High-relevance papers:

- **RABIT** — Seong et al., Sci Transl Med 2026. PMID 43084641. DOI: [10.1126/scitranslmed.aeh7963](https://doi.org/10.1126/scitranslmed.aeh7963). ML framework projects EHR histories into proteomic representation space. Externally validated (n=1,038,419). CLAIMS improved 5-year prediction across 14 conditions (mean AUPRC increase 70.3% in external cohort). Brain tumour outcome hypotheses generated. DEMONSTRATES: external validation on independent cohort with paired proteomics data. Notable: links CMV immune states to brain tumour outcome variation.

- **AI-driven multi-omics for breast cancer** — Kumari et al., Med Res Rev 2027 (online Jul 2026). PMID 42489168. DOI: [10.1002/med.70078](https://doi.org/10.1002/med.70078). Review. CLAIMS AI + multi-omics "revolutionise precision clinical medicine." DEMONSTRATES: comprehensive survey; no original experimental data.

- **China oncology drug development** — Chen & Shen et al., Cancer Discov 2026. PMID 42999985. DOI: [10.1158/2159-8290.CD-26-1628](https://doi.org/10.1158/2159-8290.CD-26-1628). Review. Notes persistent challenges in biomarker definition and globally interpretable evidence generation.

- **miRNA bioinformatics pipeline** — Dey et al., J Appl Genet 2026. PMID 41168533. DOI: [10.1007/s13353-025-01024-9](https://doi.org/10.1007/s13353-025-01024-9). Review proposing integrated NGS→ML→LLM pipeline for miRNA biomarker discovery. DEMONSTRATES: framework proposal, no original validation.

- **AI TILs assessment** — Rasic et al., Virchows Arch 2026. PMID 41055693. DOI: [10.1007/s00428-025-04283-3](https://doi.org/10.1007/s00428-025-04283-3). AI quantified TILs on H&E as predictive biomarker for neoadjuvant response in TNBC/HER2+ breast cancer. Discovery (273) + validation (245) cohorts. DEMONSTRATES: validated predictive biomarker with real patient outcomes.

### PQ2: "multi-omics integration biomarker predictive prognostic machine learning" (2024–2026)
333 results. Top 20 retrieved. Largely overlaps PQ1. Confirms high volume of work, majority review or single-dataset studies.

### PQ3: "biomarker validation reproducibility external cohort machine learning" (2024–2026)
146 results. Top 20 retrieved. Key papers:

- **DenseNet121 for meningioma bone invasion** — Wei et al., Magn Reson Imaging 2027 (online Oct 2026). PMID 42892405. DOI: [10.1016/j.mri.2026.110819](https://doi.org/10.1016/j.mri.2026.110819). External validation on 179 patients, AUC 0.82. DEMONSTRATES: validated imaging biomarker with clinical decision curve.

- **Two-gene AD signature (RPH3A, HIGD1B)** — Chen, Comput Biol Chem 2027 (online Sep 2026). PMID 42753521. DOI: [10.1016/j.compbiolchem.2026.109417](https://doi.org/10.1016/j.compbiolchem.2026.109417). Locked-model validation across 3 GEO cohorts. AUCs 0.818 and 0.974. Calibration drift observed in internal validation (specificity dropped to 0.000 at locked threshold). DEMONSTRATES: honest reporting of calibration failure across cohorts — exactly the kind of problem this sub-area's gaps are about.

- **CD3 deep learning for colon cancer** — Lécuelle et al., Oncoimmunology 2026. PMID 42100890. DOI: [10.1080/2162402X.2026.2668797](https://doi.org/10.1080/2162402X.2026.2668797). 1,737 patients across 3 international cohorts. DEMONSTRATES: multi-centre prognostic biomarker validated across staining and scanner variations.

### PQ4: "pediatric brain tumor biomarker AI machine learning" (2024–2026)
10 results. All retrieved. Key papers:

- **AIDPI prognostic model for paediatric gliomas** — Li et al., Front Immunol 2026. PMID 41878416. DOI: [10.3389/fimmu.2026.1704720](https://doi.org/10.3389/fimmu.2026.1704720). Nine-gene signature. C-index >0.85. CLAIMS outperformed 30 other glioma models. DEMONSTRATES: multi-dataset validation on transcriptomic data. Single-cell integration. No prospective clinical validation.

- **INFORM drug sensitivity profiling for paediatric solid tumours** — ElHarouni et al., Cancer Res 2026. PMID 41417259. DOI: [10.1158/0008-5472.CAN-24-1938](https://doi.org/10.1158/0008-5472.CAN-24-1938). Multi-omics + drug sensitivity on 81 paediatric solid tumour samples (incl. HGGs, medulloblastoma). Found navitoclax signature in neuroblastoma and MEK sensitivity signature in SIX1-mutant Wilms tumour. DEMONSTRATES: functional precision medicine approach linking multi-omics to drug response in paediatric tumours. From DKFZ/KiTZ.

- **Breath biopsy for PBT** — Li et al., EBioMedicine 2025. PMID 41205293. DOI: [10.1016/j.ebiom.2025.106010](https://doi.org/10.1016/j.ebiom.2025.106010). 12 VOC biomarkers for paediatric brain tumours. AUC 0.81 on SVM. Internal validation on 32 participants. DEMONSTRATES: non-invasive early detection approach. Small validation cohort.

- **pHGG single-cell plasticity** — Uthamacumaran, Comput Biol Med 2025. PMID 40848317. DOI: [10.1016/j.compbiomed.2025.110971](https://doi.org/10.1016/j.compbiomed.2025.110971). Graph-based DL on single-cell transcriptomics of pHGGs. Identified transition genes for phenotypic plasticity. DEMONSTRATES: biomarker discovery via network dynamics. Single-author, no external validation.

- **NePSTA spatial transcriptomics for CNS tumours** — Ritter & Sahm et al., Nat Cancer 2025. PMID 39880907. DOI: [10.1038/s43018-024-00904-z](https://doi.org/10.1038/s43018-024-00904-z). Graph neural networks on spatial transcriptomics. 130 participants across 4 centres. Predicts methylation-based subclasses from tissue sections too small for conventional molecular diagnostics. DEMONSTRATES: multi-centre spatial transcriptomics diagnostics validated across centres. From Heidelberg/DKFZ.

### PQ5: "liquid biopsy cfDNA ctDNA AI machine learning cancer detection" (2025–2026)
8 results. Confirms active field but PubMed maps "AI" to "antagonists and inhibitors," limiting retrieval.

### PQ6: "single cell foundation model drug response prediction" (2025–2026)
326 results (broad query). Confirms very active field. Not all relevant — PubMed expanded "single cell" broadly.

---

## arXiv queries (via web search)

### AQ1: "biomarker discovery machine learning multi-omics cancer 2025 2026"
~10 results.
- **Genetic algorithms for multi-omic feature selection** — Cattelani & Fortino, arXiv 2604.00065. Multi-view, multi-objective search for compact biomarker panels. Notes "need for further research to reduce overestimation in high-dimensional settings."
- **Hybrid ensemble feature selection in pancreatic cancer** — arXiv 2509.02648. hEFS identifies fewer, more stable biomarkers than CoxLasso with comparable discrimination.
- **GNN survey in multi-omics cancer research** — arXiv 2506.17234. Structured review. Growing trend toward hybrid and interpretable models.

### AQ2: "single cell foundation model biomarker prognosis treatment response 2025 2026"
~10 results.
- **PAST** — arXiv 2507.06418. Pan-cancer model trained on paired histopathology + single-cell transcriptomes. Ranked first in 4/6 TCGA survival datasets. Highest mean C-index (0.6953).
- **scDrugMap** — arXiv 2505.05612. First comprehensive benchmark of 10 foundation models for drug response. scFoundation best (mean F1 0.971).
- **Rossner et al.** — arXiv 2504.14361. scGPT embeddings in DeepCDR outperform original model.
- **scpFormer** — arXiv 2604.20003. Single-cell proteomics foundation model. Transferable to bulk-omics drug response.
- **Immunotherapy benchmark** — arXiv 2604.05478. Cross-cohort benchmark: "no single model provides a complete or universally stable biomarker set."

### AQ3: "AI biomarker validation biological plausibility external validation 2025 2026"
~10 results.
- **CoDaS** — Kim, Rahman, Schmidgall et al. (36 authors, mostly Google Research/DeepMind), arXiv 2604.14615 (v2, Jun 2026). Multi-agent system (Gemini 3.1 Pro + Flash) with **11 deterministic validation checks** (replication, stability, robustness, discriminative signal), critic-defender adversarial review for leakage/confounding/implausibility, literature-grounded mechanism agent, numeric verification pass, 5 output-suppression quality gates. Design principle: deterministic code computes, LLMs only interpret. Applied to wearable time-series, 3 cohorts (9,279 observations), depression and insulin resistance endpoints. Effects modest (max rho 0.252). "No single biomarker replicated in an independent cohort." 85% of reviewers demanded external validation. Clinician validity aligned with CoDaS confidence tiers (rho 0.67) but added clinical value rated low (2.37/5). **Architecturally closest to the intended composable validation pipeline** but monolithic: fixed agent topology, domain-specific thresholds, adapting to new modalities needs manual re-engineering (Section 8). Code "on reasonable request," proprietary parts excluded. Not a composable component.
- **Radiomics in glioblastoma** — arXiv 2610.08660. External AUC 0.543 for MGMT prediction. "Does not establish an externally validated diagnostic model."
- **Skill-augmented agents for NSCLC** — arXiv 2606.11830. Human-rated quality assessment. Lists biological validity requirements including external validation.

---

## Saturation check

PQ2 overlapped heavily with PQ1 and PQ3. AQ3 returned largely the same validation-gap theme as the web search commercial results. **Saturation reached: two consecutive queries returned no papers not already in the log or in the web search results.**

---

## Key themes from literature

1. **Volume is enormous**: 410 results for AI + biomarker + cancer in PubMed alone (2024–2026). The field is not short of papers.

2. **External validation remains rare**: The Briefings in Bioinformatics 2026 review confirms "external validation of biomarker panels — essential for establishing biological and clinical relevance — is still rare." The locked-threshold AD study (PMID 42753521) demonstrates calibration collapse across cohorts.

3. **Biological plausibility is the bottleneck**: Signal Transduction and Targeted Therapy 2026 (web search): "An AI-identified biomarker can look accurate and still fail its biggest test." ASCO Post 2026: AI pathology models take "shortcuts" rather than understanding biology.

4. **Paediatric neuro-oncology is active but small**: Only 10 PubMed results for paediatric brain tumour + AI + biomarker. The INFORM/DKFZ functional precision medicine work (PMID 41417259) and NePSTA spatial transcriptomics (PMID 39880907) are the strongest. The AIDPI glioma model (PMID 41878416) is computational only. No prospective clinical validation found for any paediatric AI biomarker.

5. **Foundation models for drug response are benchmarked but not clinically deployed**: scDrugMap (arXiv 2505.05612) benchmarks 10 models. scFoundation and scGPT lead. No clinical translation found.

6. **The gap between discovery and clinical use is well-documented**: Multiple reviews and benchmarks confirm it. No tool automates the bridge.
