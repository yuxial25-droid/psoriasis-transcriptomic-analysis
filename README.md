# **Transcriptomic profiling of psoriatic skin**

## **Project Overview**

This project analyzes publicly available bulk RNA-sequencing data from patients with psoriasis. The analysis identifies differentially expressed genes in psoriatic skin lesions. The analysis also identifies biological pathways that associate with these lesions. The analysis compares lesional skin with paired adjacent non-lesional skin. Each pair comes from the same patient. The goal is clear. The project characterizes gene expression changes in lesional skin. The project also explores the immune and inflammatory processes that associate with psoriasis.

## **Dataset**

- GEO accession: GSE244679
- Data type: bulk RNA-seq
- Samples: 48 skin samples from 24 patients
- Experimental groups: 24 lesional skin samples and 24 paired adjacent non-lesional skin samples
- Data source: Gene expression omnibus

The adjacent non-lesional skin samples come from patients with psoriasis. They are not samples from healthy individuals.

## **Analysis Workflow**

I performed the analysis in R. I used a Jupyter Notebook with an R kernal. The notebook ran in CoCalc environment. The workflow included the following steps:

1. Data processing: I import raw gene-level read counts. I then construct the count matrix. I also organize the sample metadata.
2. Quality control: I examine library sizes. I check normalized expression distributions. I assess sample correlations and also run principle component analysis(PCA). 
3. Differential expression analysis: I use DESeq2 for this step. The model uses a paired design(~ patient_id + condition). The model compares lesional skin with adjacent non-lesional skin.
4. Visualization: I generate PCA plots and volcano plots. The plots show sample patterns and differentially expressed genes.
5. Functional enrichment: I use Gene Ontology(GO) Biological Process enrichment analysis. The analysis uses clusterProfiler. The analysis identifies biological processes that associate with upregulated genes. The analysis also identifies biological processes that associate with downregulated genes.

I applied a clear significance rule. Genes with an adjusted p-value below 0.05 counted as statistically significant in the differential expression analysis.

## **Key results**

The differential expression analysis identified:

- 16760 significantly differentially expressed genes
- 6096 upregulated genes in lesional skin
- 10664 downregulated genes in lesional skin

The enrichment analysis highlighted changes in immune-related processes. These processes include leukocyte-mediated immunity. These processes also include regulation of T-cell activation. The analysis also found changes in cell-adhesion-related processes.

These findings give insight into transcriptional differences. The differences separate psoriatic lesional skin from adjacent non-lesional skin.

## **Repository Structure**

```text
P00_Final_Project/
├── Data_processing.ipynb
├── README.md
├── .gitignore
├── Final_writeup.pdf
└── results/
    ├── psoriasis_gene_count_matrix.tsv
    ├── gene_annotation.tsv
    ├── sample_metadata.tsv
    ├── DESeq2_all_results.tsv
    ├── DESeq2_significant_genes.tsv
    ├── qc/
    │   └── QC plots
    └── enrichment/
        ├── GO enrichment results
        └── enrichment plots
```

The original raw data files sit in a local folder. The folder is psoriasis_data/. The repository excludes this folder. The exclusion avoids uploading large raw data files.

## How to reproduce the analysis

1. You can clone or download this repository.
2. You can download the raw data file GSE244679_RAW.tar from the GEO dataset page.
3. You can place the downloaded archive in the project root directory.
4. You can extract the raw files into a folder named psoriasis_data/.
5. You can open Data_processing.ipynb in a Jupyter environment with an R kernel.
6. You can install the required R and Bioconductor packages. The packages include DESeq2, clusterProfiler and org.Hs.eg.db.
7. You can run the notebook cells in order. This step reproduces the data processing. This step also reproduces the differential expression analysis. This step also reproduces the visualizations and the enrichment analysis.

## **Limitation**

This analysis compares lesional skin with paired adjacent non-lesional skin. Both sample types come from psoriasis patients. The analysis does not use healthy control skin. 

