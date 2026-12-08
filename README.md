# single-cell-Analysis-

# Single-Cell RNA Sequencing Analysis
### A Computational Biology Portfolio Using Scanpy, AnnData, PertPy and GSEApy

**Author:** Benjamin Kumatsia  
**GitHub:** [BEK333](https://github.com/BEK333)  
**Focus:** Single-cell transcriptomics | Computational Biology | Functional Genomics | Cancer Biology

---

## Overview

This repository documents my ongoing exploration and implementation of computational workflows for single-cell RNA sequencing (scRNA-seq) analysis.

The project focuses on applying Python-based computational biology tools to publicly available single-cell datasets to investigate cellular heterogeneity, gene expression patterns, cellular differentiation, and treatment-associated transcriptional responses.

Using **Scanpy, AnnData, PertPy, and GSEApy**, I am developing practical experience with single-cell data processing, quality control, dimensionality reduction, cell clustering, differential gene expression, trajectory analysis, and biological pathway enrichment.

The repository is structured as a progressive learning and research portfolio. Initial analyses establish foundational single-cell workflows, with plans to expand into more advanced computational approaches and biologically driven investigations.

## Research Objectives

The main objectives of this project are to:

- Develop reproducible workflows for processing and analysing single-cell transcriptomic datasets.
- Explore cellular heterogeneity through dimensionality reduction and unsupervised clustering.
- Identify cell populations using established marker genes and transcriptional signatures.
- Investigate gene expression differences across cellular populations and experimental conditions.
- Explore cellular differentiation and developmental relationships.
- Examine transcriptional responses to pharmacological perturbations in cancer models.
- Connect differential gene expression findings to biological pathways and molecular mechanisms.

## Technology Stack

| Tool | Application |
|---|---|
| Python | Primary programming language |
| AnnData | Single-cell data representation and management |
| Scanpy | Single-cell preprocessing, clustering and visualization |
| PertPy | Perturbation analysis and single-cell datasets |
| GSEApy | Gene set and pathway enrichment analysis |
| Leiden | Graph-based community detection |
| Matplotlib | Data visualization |

## Analyses Completed

### 1. PBMC 3k: Immune Cell Clustering and Annotation

**Dataset:** Scanpy PBMC 3k

**Biological focus:** Identification and characterization of immune cell populations in peripheral blood mononuclear cells.

This analysis uses a publicly available human PBMC dataset to establish a foundational single-cell RNA-seq workflow.

**Methods implemented:**

- Cell and gene quality filtering.
- Total-count normalization and log transformation.
- Highly variable gene selection.
- Principal Component Analysis (PCA).
- Neighbourhood graph construction.
- Uniform Manifold Approximation and Projection (UMAP).
- Leiden community detection.
- Marker gene visualization.
- Cluster-based cell-type annotation.

**Biological interpretation:**

Immune cell populations are explored using established marker genes, including:

- T-cell markers: `IL7R`, `CD3D`, `CD8A`
- B-cell marker: `MS4A1`
- Monocyte markers: `CD14`, `LYZ`, `FCGR3A`
- NK-cell markers: `GNLY`, `NKG7`
- Platelet-associated marker: `PPBP`

Dot plots and UMAP visualizations are used to examine marker expression patterns across identified clusters.

**Key learning outcome:** Practical implementation of unsupervised clustering and marker-guided cell population annotation.

---

### 2. Paul et al. 2015: Hematopoietic Differentiation Analysis

**Dataset:** Scanpy Paul15

**Biological focus:** Transcriptional patterns associated with hematopoietic differentiation and lineage commitment.

This analysis explores a bone marrow progenitor cell dataset to investigate gene expression patterns across different hematopoietic cell populations.

**Methods implemented:**

- Preservation of the original expression data.
- Normalization and log transformation.
- Highly variable gene selection.
- Data scaling.
- PCA and neighbourhood graph construction.
- UMAP visualization.
- Differential gene expression analysis using the Wilcoxon rank-sum test.
- Partition-based graph abstraction (PAGA).

**Biological investigation:**

Differential expression analysis compares the `1Ery` and `15Mo` populations to identify transcriptional differences between erythroid and monocyte-associated cell populations.

Selected transcription factors and lineage-associated genes, including `Gata2`, `Klf1`, `Mpo`, and `Irf8`, are visualized to explore their expression patterns.

PAGA is additionally implemented to investigate relationships between annotated cell populations and explore potential developmental connectivity.

**Key learning outcome:** Practical exposure to differential expression analysis, transcriptional lineage markers, and graph-based exploration of cellular differentiation.

---

### 3. Aissa et al. 2021: Cancer Drug Perturbation Analysis

**Dataset:** Aissa et al. 2021, accessed through PertPy.

**Biological focus:** Transcriptional responses of PC9 non-small cell lung cancer cells to pharmacological perturbations.

This analysis explores single-cell gene expression data associated with cancer drug treatments, with an emphasis on understanding how different pharmacological perturbations are associated with transcriptional changes.

**Methods implemented:**

- Dataset loading and metadata exploration.
- Mitochondrial gene identification.
- Quality control and cell filtering.
- Preservation of original expression data.
- Normalization and log transformation.
- Highly variable gene selection.
- PCA and neighbourhood graph construction.
- UMAP dimensionality reduction.
- Leiden clustering.
- Differential gene expression analysis using the Wilcoxon rank-sum test.
- Gene set enrichment analysis using GSEApy.
- Dendrogram generation.
- Differential expression dot plots and heatmaps.

**Biological investigation:**

The analysis examines transcriptional differences between control and pharmacologically perturbed cancer cell populations.

Particular attention is given to treatment-associated expression changes involving EGFR/MET-targeted therapies, including:

- Erlotinib
- Crizotinib
- Osimertinib
- Osimertinib and crizotinib combination therapy

Differentially expressed genes from the combination treatment comparison are further investigated using MSigDB Hallmark gene sets to identify potentially associated cancer-related biological pathways.

**Key learning outcome:** Application of single-cell transcriptomic methods to a cancer drug perturbation dataset, integrating differential expression analysis with biological pathway enrichment.

---

## Current Workflow

The analyses completed so far cover several foundational components of single-cell transcriptomics.

```text
Single-cell Dataset Acquisition
            |
            v
      Data Inspection
            |
            v
      Quality Control
            |
            v
       Normalization
            |
            v
 Highly Variable Gene Selection
            |
            v
      Dimensionality Reduction
            |
            v
       Cell Clustering
            |
            v
 Differential Gene Expression
            |
            v
 Biological Interpretation
            |
            v
   Pathway Enrichment Analysis
```

Additional methods, including PAGA, are explored where relevant to the biological question.

## Future Development

This repository is actively being expanded. Planned areas of development include:

| Area | Planned analysis |
|---|---|
| Advanced quality control | More comprehensive cell and gene filtering strategies |
| Cell annotation | Reference-based and automated cell-type annotation |
| Batch correction | Integration of multiple samples and experimental batches |
| Differential expression | Expanded comparisons and statistical approaches |
| Trajectory inference | Investigation of cellular differentiation and state transitions |
| Gene regulatory networks | Exploration of transcriptional regulatory relationships |
| Pathway analysis | Expanded GO, KEGG, Reactome and Hallmark enrichment |
| Cell-cell communication | Investigation of potential intercellular signalling |
| Perturbation analysis | More detailed investigation of drug-induced transcriptional responses |
| Multi-dataset integration | Comparative analysis across independent single-cell datasets |

These are development goals rather than completed analyses.

## Repository Structure

The repository will progressively adopt the following organization:

```text
single-cell-analysis/
│
├── README.md
│
├── notebooks/
│   ├── 01_PBMC3K_Immune_Cell_Analysis.ipynb
│   ├── 02_Paul15_Hematopoietic_Differentiation.ipynb
│   └── 03_Aissa2021_Cancer_Perturbation.ipynb
│
├── data/
│   └── README.md
│
├── results/
│   ├── figures/
│   └── differential_expression/
│
├── scripts/
│
└── requirements.txt
```

*The directory structure represents the intended organization as the repository develops.*

## Reproducibility and Data Sources

The analyses use publicly available datasets accessed through Scanpy and PertPy dataset interfaces.

Most datasets are downloaded programmatically rather than manually included in the repository.

The software environment currently includes:

- Python
- Scanpy
- AnnData
- PertPy
- GSEApy
- Leidenalg

Individual notebooks contain the relevant analysis steps and visualizations.

## Research Interests

My broader research interests include:

- Cellular heterogeneity and gene expression regulation.
- Molecular mechanisms underlying cancer development and progression.
- Cellular signalling and pathway dysregulation.
- Functional genomics and transcriptomic analysis.
- Drug-induced transcriptional responses and therapeutic resistance.
- Host–pathogen interactions and molecular mechanisms of viral infection.

I am particularly interested in applying computational approaches to understand how molecular and transcriptional changes contribute to disease-associated cellular phenotypes.

## About the Author

I am a Medical Biochemistry and Molecular Biology graduate with research interests spanning molecular biology, cancer biology, functional genomics, and computational biology.

My previous research experience includes molecular diagnostic approaches, particularly RT-qPCR-based investigation of SARS-CoV-2, alongside developing computational workflows for gene expression analysis.

This repository represents part of my continued development in computational biology, with an emphasis on applying reproducible analytical approaches to biological questions.

**GitHub:** [BEK333](https://github.com/BEK333)

---

*This is an evolving research and computational learning portfolio. Analyses, workflows, and documentation will be updated as the project develops.*
