# EXISTS-B: What exists in AI × biomarker discovery

---

## 1. Established multi-omics integration platforms

The tooling is mature and adopted. **mixOmics/DIABLO** (R/Bioconductor, ~159 stars) is the standard for supervised multi-omics biomarker panel selection. **MOFA/MOFA2** (~340–430 stars) is the unsupervised counterpart for factor discovery. Both are actively maintained (Bioconductor releases 2026). **Seurat** (~2,800 stars) and **Scanpy** dominate single-cell analysis. **squidpy** covers spatial transcriptomics.

These tools solve the statistical problem of multi-omics integration. They do not solve the biological interpretation problem.

*Sources: log/B-repos.md Q1–Q9; Bioconductor download stats.*

## 2. Single-cell foundation models

**scGPT**, **Geneformer**, and **scFoundation** are the leading pretrained models. scDrugMap (arXiv 2505.05612) benchmarked 10 foundation models for drug response prediction; scFoundation led (mean F1 0.971). scGPT embeddings improved DeepCDR drug-response prediction (arXiv 2504.14361). **PAST** (arXiv 2507.06418) achieved the highest mean C-index (0.6953) for TCGA survival across 6 datasets using paired histopathology + single-cell transcriptomes.

However: systematic evaluation shows scFoundation > scGPT > Geneformer on classification, with Geneformer performing worst across nearly all scenarios (log/B-repos.md Q11). And a cross-cohort immunotherapy benchmark found "no single model provides a complete or universally stable biomarker set" (arXiv 2604.05478).

**Foundation model expertise now appears in job ads** (Zifo posting: "fine-tuning scGPT"), confirming transition from research to production.

*Sources: log/B-repos.md Q11; log/B-literature.md AQ2.*

## 3. Drug response prediction tools

**DrEval/drevalpy** (48 stars, Nature Comms) is the only adopted evaluation framework for drug-response prediction — it ensures evaluations are "statistically sound, biologically meaningful, and reproducible." **PharmCAT** is the clinical-grade pharmacogenomic annotation tool (VCF → prescribing recommendations). **nf-core/drugresponseeval** wraps drevalpy in a Nextflow pipeline.

Most drug-response prediction repos model cancer cell lines (GDSC, DepMap), not patient outcomes. The gap between cell-line sensitivity and patient treatment response remains unresolved.

*Sources: log/B-repos.md Q10, Q15, Q16.*

## 4. AI-driven clinical biomarker discovery

The commercial landscape is dominated by well-capitalised players:
- **Tempus** ($1.59bn revenue 2025): AI-native platform with real-world data + organoids + AI
- **Guardant Health** (~$302M Q1 2026): liquid biopsy, Zephyr AI partnership ($111M Series A)
- **StratifAI** (€12.5M, Oct 2025): Polaris breast cancer recurrence risk, pursuing EU/US approval
- **Aignostics** (Series B in progress): pathology AI, Bayer co-development
- 10+ additional funded startups in 2025–2026

CLAIMS across the field are strong. DEMONSTRATIONS with external validation are rare. The 2026 Briefings in Bioinformatics review confirms: "external validation of biomarker panels — essential for establishing biological and clinical relevance — is still rare."

*Sources: log/B-commercial.md; log/B-literature.md PQ3.*

## 5. Paediatric neuro-oncology biomarkers specifically

A small but active research area:
- **INFORM/DKFZ functional precision medicine** (PMID 41417259, Cancer Res 2026): multi-omics + drug sensitivity on 81 paediatric solid tumours. Found navitoclax signature in neuroblastoma, MEK sensitivity in SIX1-mutant Wilms tumour.
- **NePSTA spatial transcriptomics** (PMID 39880907, Nat Cancer 2025): graph neural networks on spatial transcriptomics. 130 participants, 4 centres. Predicts methylation subclasses from minimal tissue.
- **AIDPI prognostic model** (PMID 41878416, Front Immunol 2026): nine-gene signature for paediatric gliomas. C-index >0.85.
- **Breath biopsy** (PMID 41205293, EBioMedicine 2025): 12 VOC biomarkers for PBT. AUC 0.81.
- **pHGG plasticity** (PMID 40848317, Comput Biol Med 2025): single-cell transition genes.
- **St. Jude M-PACT** (Feb 2026): AI-powered paediatric brain tumour classification from liquid biopsy.
- **KUDOS Cellular Twins** (Finland): only startup found targeting paediatric oncology AI.

No prospective clinical validation found for any paediatric AI biomarker.

*Sources: log/B-literature.md PQ4; log/B-commercial.md.*

## 6. Biological plausibility checking tools

Emerging but fragmented:
- **Agentic_AI_platform** (Grit1021): treats LLM-proposed pathways as hypotheses requiring g:Profiler statistical verification.
- **lucid_cd**: causal-graph plausibility via TRRUST/ChIP-seq edge overlap.
- **PathwayAgent**: consensus across 14 enrichment tools.
- **BioPrism**: DE + pathway enrichment + STRING networks + ML.
- **OncoLncAI**: agentic lncRNA discovery with GEO external validation checks.

None of these is adopted. All are ACTIVE NICHE or PAPER ARTIFACT ONLY.

*Sources: log/B-repos.md Q13, Q14.*

## 7. Where the field has converged

1. **Multi-omics integration is a solved statistical problem.** mixOmics, MOFA2, and their successors handle it.
2. **Foundation models are the new feature extractors.** scGPT and scFoundation are replacing hand-crafted features for drug response and cell annotation.
3. **External validation is the acknowledged standard.** Every serious review demands it. Most papers still do not do it.
4. **AI biomarker discovery is a venture-funded commercial sector.** $100M+ has been deployed in 2024–2026.
5. **The discovery-to-clinical-use gap is named and unfilled.** Signal Transduction and Targeted Therapy 2026, Briefings in Bioinformatics 2026, and multiple arXiv preprints all describe it.

## 8. Where the field is contested

1. **Whether foundation models outperform classical ML for biomarker discovery.** Benchmarks disagree: scFoundation leads on some tasks; on others, random oversampling of classical models matches it.
2. **Whether multi-omics integration improves over single-omic models for prognosis.** TCGA kidney cancer: RNA alone = integration. TCGA-LUAD: MOFA beats early fusion but DIABLO was excluded because it misframes survival.
3. **Whether SHAP/XAI features map to biology.** Multiple repos note SHAP ≠ causation. No overlap between DE-identified and SHAP-identified genes in colon cancer multi-omics study.
4. **Whether the discovery-to-clinic gap is a tool problem or a data/regulatory problem.** Commercial players bet on data + regulatory expertise. Academics frame it as a methodology gap.
