# Hugging Face Hub Scan

**Both sub-areas.** Scanned: 2026-12-23.

Channels checked: HF model hub, HF Spaces, HF datasets. Searched via web search
(HF has no structured API for catalogue search from CLI). The `site:` operator was
unreliable; results supplemented with direct URL searches.

---

## Sub-area A: Validation infrastructure

**No dedicated validation, sanity-check, or QC model found on HF.**

The closest hit is **HybridQC** (arXiv:2507.08058), an R package pairing fixed-threshold
filtering with Isolation Forest for scRNA-seq QC. It links to HF under demos but is not
itself a HF-hosted model. Standard QC remains Bioconductor/OSCA (library size, gene count,
MT fraction).

**Conclusion:** The validation infrastructure gap identified in sub-area A is not filled
by anything on Hugging Face. No model, Space, or dataset addresses the question "should
this AI-produced scientific measurement be believed?"

---

## Sub-area B: Biomarker discovery

### Foundation models (single-cell)

| Model | HF repo | Params | Training data | Licence | Notes |
|-------|---------|--------|---------------|---------|-------|
| **Geneformer** | [ctheodoris/Geneformer](https://huggingface.co/ctheodoris/Geneformer) | 10M / 104M / 316M variants | Genecorpus-30M (updated to 100M+ cells) | Apache-2.0 | Official. Fill-mask, single-cell, genomics. Active (153+ commits). Gene dosage sensitivity |
| **scGPT** | [apliko/scGPT](https://huggingface.co/apliko/scGPT) | ~50M | 33M+ cells | — | Community re-upload, not official. Cell annotation, batch integration, perturbation response |
| **scFoundation** | [genbio-ai/scFoundation](https://huggingface.co/genbio-ai/scFoundation) | 100M | 50M+ scRNA-seq cells | — | Encoder only (decoder disabled). BioMap/Tsinghua/MBZUAI |
| **BMFM-RNA** | [ibm-research/biomed.rna.bert.110m.*](https://huggingface.co/ibm-research/biomed.rna.bert.110m.mlm.rda.v1) | 110M | scRNA-seq (multiple datasets) | Apache-2.0 | IBM. Whole-cell expression decoding. Claims parity with scGPT |

### Foundation models (pathology)

| Model | HF repo | Scale | Licence | Notes |
|-------|---------|-------|---------|-------|
| **UNI** | [MahmoodLab/UNI](https://huggingface.co/MahmoodLab/UNI) | ViT-L/16 | CC-BY-NC-ND-4.0 | Gated access. SOTA on 25/26 pathology tasks (2024 benchmark) |
| **UNI2-h** | [MahmoodLab/UNI2-h](https://huggingface.co/MahmoodLab/UNI2-h) | ViT-H | CC-BY-NC-ND-4.0 | Successor. 200M+ pathology images from 350K+ WSIs |
| **CONCH** | [MahmoodLab/CONCH](https://huggingface.co/MahmoodLab/CONCH) | ViT-B/16 + text encoder | CC-BY-NC-ND-4.0 | Vision-language. Gated. No commercial use without approval |
| **CONCHv1.5** | [MahmoodLab/conchv1_5](https://huggingface.co/MahmoodLab/conchv1_5) | ViT-L | CC-BY-NC-ND-4.0 | Restored from UNI checkpoint, fine-tuned CONCH-style |
| **Prov-GigaPath** | [prov-gigapath/prov-gigapath](https://huggingface.co/prov-gigapath/prov-gigapath) | 1.3B tiles, 171K WSIs | Research-only | Gated. Microsoft/Providence. WSI-level foundation model |
| **GigaPath-Flash** | [prov-gigapath/prov-gigapath-flash](https://huggingface.co/prov-gigapath/prov-gigapath-flash) | Lighter variant | Apache-2.0 | Faster inference. Requires HF token |

### Cancer-specific models

| Model | HF repo | Type | Notes |
|-------|---------|------|-------|
| **CancerTranscriptome-Mini-48M** | [alvawalt/CancerTranscriptome-Mini-48M](https://huggingface.co/alvawalt/CancerTranscriptome-Mini-48M) | Bulk RNA-seq encoder | MIT. BulkFormer derivative. ARCHS4 training data. Tumour subtype + survival prediction |
| **DeepSpot-M** | [ratschlab/DeepSpotM](https://huggingface.co/ratschlab/DeepSpotM) | Histology → spatial gene expression | Research-only. Zero-shot gene prediction from H&E tiles |
| **PARSE** | [xusinuo/PARSE](https://huggingface.co/xusinuo/PARSE) | Spatial gene expression | MIT. Cell-type deconvolution, WSI expression prediction |

### Datasets

| Dataset | HF repo | Scale | Notes |
|---------|---------|-------|-------|
| **SingleCell-Unseen-Benchmark** | [SiatBioInf/SingleCell-Unseen-Benchmark](https://huggingface.co/datasets/SiatBioInf/SingleCell-Unseen-Benchmark) | 1.6M cells, 21 cancer types, 2,225 samples | CC-BY-4.0. Evaluates Geneformer, scFoundation, scGPT, UCE, scLONG on binary classification |
| **precancer-omics-data** | [wei82/precancer-omics-data](https://huggingface.co/datasets/wei82/precancer-omics-data) | Multi-omics | Precancerous → early → advanced. scRNA-seq + spatial. Curated mirror (cite originals) |
| **scCAFM-data** | [kaichenxu/scCAFM-data](https://huggingface.co/datasets/kaichenxu/scCAFM-data) | Tutorial data | Causality-aware foundation model. Mostly stem/perturbation, less cancer-specific |

### Spaces

| Space | HF link | Notes |
|-------|---------|-------|
| **Cancer-Research-Suite** | [K-RnD-Lab/Cancer-Research-Suite_03-2026](https://huggingface.co/spaces/K-RnD-Lab/Cancer-Research-Suite_03-2026) | Gradio app. Pulls PubMed, OpenTargets, ClinicalTrials.gov. "Druggable Orphans" tab for essential cancer genes with no approved drug. Research/educational |
| **oncology-ai-insights** | [zhangju2023/oncology-ai-insights](https://huggingface.co/spaces/zhangju2023/oncology-ai-insights) | Streamlit demo on synthetic data. Patient subgroup clustering. Not real data |

---

## Saturation check

Searches covered: "biomarker discovery/prediction", "gene signature", "sanity check/validation/QC + biology",
"scGPT/Geneformer/scFoundation/scBERT", "drug response/companion diagnostic/liquid biopsy/ctDNA",
"pathology foundation model UNI/CONCH/GigaPath", "RNA foundation model", "quality control scRNA-seq",
"H&E biomarker MIL CLAM". Two consecutive variant searches (QC models, MIL pathology) returned
no new HF-hosted results. **Saturation reached.**

---

## Key observations

1. **HF is a weight-hosting platform, not a tool marketplace.** Foundation model weights
   (Geneformer, scGPT, UNI, CONCH, GigaPath) are the dominant content. These are building
   blocks for downstream biomarker discovery, not discovery tools themselves.

2. **Pathology models are gated and non-commercial.** UNI, CONCH, and Prov-GigaPath all
   require registration and are CC-BY-NC-ND or research-only. GigaPath-Flash (Apache-2.0)
   is the exception. This matters for anyone building a commercial tool on top.

3. **No validation/QC model exists on HF.** The gap identified in sub-area A is confirmed:
   no model on the Hub addresses whether an AI-produced scientific result should be believed.

4. **Cancer-specific models are emerging but immature.** CancerTranscriptome-Mini-48M and
   DeepSpot-M are research artifacts. The SingleCell-Unseen-Benchmark is the most useful
   dataset for evaluating foundation models on cancer tasks.

5. **Nothing changes the gap analysis.** The surviving gap (composable sanity-check library)
   is not addressed by any HF-hosted model, dataset, or Space.
