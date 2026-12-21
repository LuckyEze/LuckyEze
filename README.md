# Lucky Eze

**Pharmacognosist | Computational Biology | Bioinformatics | Transcriptomics**

I am a pharmacognosist building a research career in computational biology and bioinformatics. My current work uses R and Bioconductor to analyse bulk and single-cell RNA-sequencing data, with an emphasis on clear biological interpretation and reproducible workflows.

I am particularly interested in **statistical genomics, transcriptomics and computational methods for high-dimensional biological data**. I want to develop the quantitative skills needed to turn complex omics datasets into reliable biological insight.

## Research interests

- Statistical genomics and computational biology
- Bulk and single-cell transcriptomics
- Differential gene-expression analysis
- Functional enrichment and gene annotation
- Reproducible analysis of high-dimensional biological data
- Quantitative methods for biological research

## Selected research projects

### 1. Bulk RNA-seq: airway smooth muscle response to dexamethasone

An exploratory analysis of the Bioconductor `airway` dataset, comprising eight samples across four human airway smooth muscle cell lines, with treated and untreated samples for each cell line.

**Analysis:** R, Bioconductor, DESeq2, clusterProfiler, ggplot2  
**Design:** DESeq2 model `~ cell + dex`, accounting for cell-line differences.

**Key outputs**
- 4,100 genes met the adjusted p-value threshold of 0.05.
- 2,223 genes had higher estimated expression in treated samples; 1,877 had higher estimated expression in untreated samples.
- After one-to-one Ensembl-to-Entrez mapping, GO Biological Process over-representation analysis identified 342 terms in the treated-associated gene set and 197 in the untreated-associated gene set.
- Mapping coverage, gene-level results, figures and an HTML report are included in the repository.

[View the RNA-seq repository](https://github.com/LuckyEze/rna-seq-exploratory-analysis) · [Read the HTML report](https://github.com/LuckyEze/rna-seq-exploratory-analysis/blob/main/RNAseq_Project_Report.html)

*Interpretation note: these are exploratory transcript-level and gene-set associations from a dataset with eight samples. They do not establish protein-level effects or biological causation.*

### 2. Single-cell RNA-seq: PBMC3K immune-cell analysis

An exploratory analysis of the 10x Genomics PBMC3K filtered gene-barcode matrix using Seurat.

**Analysis:** R, Seurat, SeuratObject, ggplot2  
**Workflow:** quality control, LogNormalize, variable-feature selection, PCA, graph-based clustering, UMAP, marker-gene analysis and provisional cell-type annotation.

**Key outputs**
- Started with 2,700 cells and retained 2,689 after quality control.
- Identified eight transcriptional clusters.
- Used marker-gene evidence to assign provisional labels to eight cell populations, including T-cell, B-cell, monocyte, NK-cell, dendritic-cell and platelet-associated populations.
- Generated marker tables, validation plots, annotated UMAP and cell-population summaries.

[View the PBMC3K repository](https://github.com/LuckyEze/single-cell-pbmc-analysis)

*Interpretation note: cell identities are computational and provisional. Small populations require cautious interpretation; experimental validation and dedicated doublet detection were not part of this analysis.*

## Technical toolkit

| Area | Tools and methods |
|---|---|
| Programming and data handling | R, dplyr |
| Bulk transcriptomics | DESeq2, Bioconductor |
| Single-cell transcriptomics | Seurat, SeuratObject |
| Functional analysis | clusterProfiler, gene annotation, GO over-representation |
| Visualisation | ggplot2, PCA, UMAP, heatmaps |
| Reproducible research | RStudio, Git, GitHub, renv |

My current experience is based on hands-on portfolio analyses. I am continuing to strengthen my foundations in R programming, statistical reasoning and computational analysis.

## Reproducibility

Both featured repositories include an `renv.lock` file to record their R package environments. I tested package restoration from fresh GitHub clones and reran the analysis workflows. The PBMC3K fresh-clone test completed all six analysis stages and regenerated the expected outputs. The RNA-seq fresh-clone workflow also completed and regenerated its HTML report and analysis outputs.

## Academic background and research direction

**Background:** Pharmacognosy, with a foundation in pharmaceutical and biological sciences.

**PhD research interests:** I am interested in doctoral research in computational biology, bioinformatics and statistical genomics, particularly projects that combine biological questions with quantitative analysis of genomic and transcriptomic data.

I am keen to build deeper expertise in statistical modelling, genomic data analysis and methods for extracting robust inference from complex biological datasets.

## Contact

- GitHub: [LuckyEze](https://github.com/LuckyEze)
- LinkedIn: [Lucky Eze](https://linkedin.com/in/luckyeze)
