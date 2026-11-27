# Exploratory Bioinformatic Analysis of Human Longevity-Associated Genes (GenAge)

## Project Overview
This repository contains an exploratory data analysis (EDA) of the **GenAge** database (*Human Ageing Genomic Resources*), focusing on the curation levels, experimental evidence tiers, and key molecular hallmarks of human aging and longevity.

## Objectives
* Quantify the distribution of experimental evidence supporting human aging-related genes (`why` annotation).
* Distinguish between genes inferred from animal/cellular models versus those with direct validation in humans.
* Screen for canonical longevity and geroscience hallmarks (*FOXO3*, *SIRT1*, *TP53*, *APOE*, *LMNA*, *MTOR*, *TERT*, *KL*).

## Key Findings
* Out of **307 curated human longevity-associated genes**, the vast majority are supported by putative (`n = 53`), functional (`n = 51`), or mammalian model (`n = 43`) evidence.
* Only **8 genes** currently possess direct validation evidence in humans (`human` / `human_link`), including *APOE*, *FOXO3*, and *LMNA*, highlighting a major translational gap in human geroscience.

![Evidence Distribution](genage_evidence_distribution.png)

## Tools & Libraries
* **Python 3** (Google Colab)
* **pandas** for data filtering and aggregation
* **matplotlib** for publication-grade data visualization

## Data Source
* Tacutu et al., *Human Ageing Genomic Resources: new and updated databases*, Nucleic Acids Research ([GenAge Database](https://senescence.info)).

