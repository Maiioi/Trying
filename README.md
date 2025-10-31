
# 🧬 Integrative Multi-Omics Analysis of Stress Tolerance in Fruit Crops

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Made with R](https://img.shields.io/badge/Made%20with-R-276DC3.svg)](#environment--dependencies)
[![Quarto](https://img.shields.io/badge/Docs-Quarto-4B8BBE.svg)](reports/Final_Analysis_Report.qmd)

> **TL;DR** — We executed the **full bioinformatics pipeline** (RNA-seq + UPLC-MS): QC → stats → integration → **publication-ready figures & report**.

<img src="reports/figs/final_overview.png" alt="Project overview" width="760"/>

---

## 🚀 Highlights

- **6,000+** differentially expressed genes (DEGs)  
- **500+** significantly altered metabolites  
- Convergent pathways: vitamin cofactors, carbohydrate metabolism, membrane lipids, antioxidant defenses  
- Reproducible **Quarto** report and curated figures

---

## 📦 Quick Start

```bash
# (A) Restore environment (R renv)
R -q -e "if (!requireNamespace('renv', quietly=TRUE)) install.packages('renv'); renv::restore()"

# or (B) Conda/Mamba
# mamba env create -f env/environment.yml && mamba activate fruit-omics

# 1) Optional QC/preprocessing (customize scripts as needed)
bash/bash_run_qc.sh
bash/bash_preprocess.sh

# 2) Analyses
Rscript R/01_transcriptomic_DE.R
Rscript R/02_metabolomic_signatures.R
Rscript R/03_multiomics_integration.R

# 3) Render final report
quarto render reports/Final_Analysis_Report.qmd
````

---

## 🗂️ Repository Structure

| Path                                | What’s inside                                        |
| ----------------------------------- | ---------------------------------------------------- |
| `R/01_transcriptomic_DE.R`          | DESeq2, log2FC shrinkage, PCA, GO/KEGG enrichment    |
| `R/02_metabolomic_signatures.R`     | Preprocessing, FDR, clustering, summaries            |
| `R/03_multiomics_integration.R`     | Pathview/KEGG mapping, joint gene–metabolite visuals |
| `reports/Final_Analysis_Report.qmd` | Quarto report → HTML/PDF                             |
| `reports/figs/`                     | PCA, volcano, heatmaps, UpSet, pathway maps          |
| `data/raw/`                         | Raw counts / peak tables *(not tracked)*             |
| `data/processed/`                   | Normalized matrices & results                        |
| `data/metadata/`                    | `sample_sheet.csv`, `contrasts.csv`                  |
| `env/`                              | `renv.lock` or `environment.yml`                     |
| `QC/`, `bash/`                      | QC outputs & shell helpers                           |

---

## 🧩 Overview

This project integrates **RNA-seq differential expression** with **untargeted UPLC-MS metabolomics** to define coordinated molecular signatures of stress tolerance in fruit crops. The pipeline standardizes preprocessing, modeling, enrichment, **multi-omics integration**, and produces manuscript-ready figures.

---

## 🔧 Environment & Dependencies

**R ≥ 4.2** (key packages):

* `DESeq2`, `apeglm`, `tidyverse`, `ggplot2`, `pheatmap`, `patchwork`
* `clusterProfiler`, `enrichplot`, `org.Xx.eg.db` *(replace with your organism DB)*
* `KEGGREST`, `pathview`, `ComplexUpset`
* `readr`, `data.table`, `janitor`

**System tools (if starting from FASTQ):**

* `fastqc`, `multiqc`, aligner (`STAR`/`HISAT2`)
* `quarto`, `pandoc`

**Install (once):**

```r
install.packages(c("tidyverse","data.table","ggplot2","pheatmap","ComplexUpset","patchwork"))
if (!requireNamespace("BiocManager", quietly=TRUE)) install.packages("BiocManager")
BiocManager::install(c("DESeq2","apeglm","clusterProfiler","enrichplot","KEGGREST","pathview","org.At.tair.db"))
# ↑ Replace org.At.tair.db with your organism DB (or work directly with Entrez IDs).
```

---

## 🗃️ Data Layout

* `data/raw/transcriptome_counts.tsv` *(gene × sample or tidy)*
* `data/raw/metabolites_peak_table.tsv` *(feature × sample)*
* `data/metadata/sample_sheet.csv` *(sample_id, group, batch, tissue, genotype, …)*
* `data/metadata/contrasts.csv` *(e.g., stress_vs_control; tolerant_vs_susceptible)*

> Ensure **sample IDs match** across omics and metadata.

---

## 📈 Results & Outputs (expected)

* `reports/figs/pca_transcriptome.png`, `volcano_rnaseq.png`
* `reports/figs/heatmap_topDEGs.png`, `heatmap_metabolome.png`
* `reports/figs/upset_DEGs.png`
* `reports/figs/pathview/*RNAseq*.png`, `*Metabolome*.png`
* `data/processed/DE_results_*.tsv`, `metabolite_signatures_*.tsv`
* `data/processed/integrated_pathways_ranked.tsv`

---

## 🔁 Reproducibility

* **Version locking:** `renv.lock` (R) or `env/environment.yml` (conda)
* **Randomness:** `set.seed(123)` in scripts
* **Config:** centralize contrasts/covariates/paths under `data/metadata/`
* **Reports:** render with `quarto` for a one-click narrative of all results

---

## 🧯 Troubleshooting

* **Batch effects visible in PCA:** verify design matrix; re-check normalization/batch correction.
* **Annotation mismatches:** ensure correct organism DB; harmonize gene/compound IDs (Entrez/KEGG).
* **Pathview missing nodes:** confirm ID types and pathway codes; check species code.

---

## 📜 Citation

If you use or adapt this workflow, please cite:

```
<Your Team>. Integrative Multi-Omics Analysis of Stress Tolerance in Fruit Crops: End-to-End Bioinformatics Workflow. <Year>. <Repository URL/DOI>.
```

---

## 📄 License

Code is released under the **MIT License** (see `LICENSE`).
Optionally license docs/figures under **CC BY 4.0** with a `LICENSE-docs` file.

---

## 📨 Contact

Maintainer: **<Your Name>** ([your.email@example.com](mailto:your.email@example.com))
Issues and contributions are welcome via **GitHub Issues/PRs**.

