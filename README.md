# Metagenomics and Sequencing Quality Control

**Tasnim Ansari | University of Maryland | BIOI621 Genome Assembly | Summer 2026**

## Overview

This coursework portfolio examines sequencing quality control, read preprocessing and taxonomic interpretation of metagenomic communities. The project combines computational workflows with biological reasoning about microbial ecology.

## Sequencing quality control

The coursework involved FastQC, MultiQC and BBduk, with Linux and Zaratan HPC for computational processing. The project notes identify BioProject PRJNA919097 and runs SRR24464805–SRR24464814. These identifiers are recorded for provenance; the original QC reports, command logs and run-level metrics are not included or independently verified here.

## Manual metagenomic binning

BinaRena was used to explore metagenomic bins. The coursework report interpreted dominant taxa to propose possible environments rather than definitive sample origins.

| Data table | Proposed environment | Representative taxa |
|---|---|---|
| 10 | Human gastrointestinal tract | Bacteroides, Alistipes, Roseburia, Phocaeicola, Enterocloster |
| 14 | Human oral cavity | Streptococcus, Actinomyces, Clostridium |
| 16 | Human-associated or clinical environment | Serratia, Enterobacter, Escherichia, Pseudomonas, Stenotrophomonas |
| Fourth table (number unconfirmed) | Insect-associated microbiome | Sodalis, Karelsulcia, Anoplophora |

The final table number is provisional in the original report. Taxonomic composition alone cannot establish sample origin, and the clinical prediction does not establish pathogenicity or hospital provenance. Anoplophora is a beetle genus rather than a bacterial genus.

[Ecological interpretation and limitations](docs/metagenomic_binning.md)

## Reproducibility

Original bin assignments, contig tables, QC reports, trimming parameters and read counts are needed to reproduce the historical analyses. No raw sequencing data, instructor materials or unverified quantitative results are redistributed here. The supplementary tabular summary is a transcription of the coursework report, not a new taxonomic analysis.

[Research website](https://venusqueen.github.io/) · [Microbial Genome Assembly](https://github.com/VenusQueen/Microbial-Genome-Assembly)
