# Exploratory Bioinformatic Analysis of Human Longevity-Associated Genes (GenAge)

## Project Overview
This repository contains a fully reproducible exploratory data analysis (EDA) of the **GenAge** database (*Human Ageing Genomic Resources*), focusing on the curation levels, multi-label experimental evidence tiers, and key molecular hallmarks of human aging and longevity.

## Objectives
* Parse and quantify individual experimental evidence tags (`why` multi-label annotation) across all curated human longevity-associated genes.
* Distinguish between genes inferred from cellular/animal models versus those with direct validation in humans.
* Screen for canonical longevity and geroscience hallmarks (*FOXO3*, *SIRT1*, *TP53*, *APOE*, *LMNA*, *MTOR*, *TERT*, *KL*).

## Key Findings
* Out of **307 curated human longevity-associated genes**, multi-label tag parsing reveals that evidence is predominantly derived from functional inferences (`n = 81`), putative annotations (`n = 80`), and mammalian models (`n = 62`).
* Only **8 genes** currently hold direct human validation (`human`: `n = 3`; `human_link`: `n = 5`) — namely *ERCC8*, *WRN*, *LMNA*, *FOXO3*, *APOE*, *ELN*, *CETP*, and *GDF11* — underscoring a critical translational gap in human geroscience.

![Evidence Distribution](genage_evidence_distribution%20(1).png)

## Repository Structure
* `01_GenAge_Longevity_Analysis.ipynb`: Reproducible Google Colab / Jupyter Notebook performing data ingestion, tag parsing, filtering, and visualization.
* `genage_human.csv`: Source dataset from GenAge (Build 21).
* `genage_evidence_distribution (1).png`: High-resolution bar chart (300 DPI) of parsed evidence frequencies.
* `human_validated_longevity_genes.csv`: Filtered output table containing the 8 genes with direct human evidence.

## Tools & Libraries
* **Python 3** (Google Colab)
* **pandas** for data ingestion, multi-label parsing (`explode`), and filtering
* **matplotlib** for publication-grade data visualization

## Data Source
* Tacutu et al., *Human Ageing Genomic Resources: new and updated databases*, Nucleic Acids Research ([GenAge Database](https://senescence.info)).
