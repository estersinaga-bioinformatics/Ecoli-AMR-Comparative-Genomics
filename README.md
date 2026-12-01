# Comparative Analysis of Antimicrobial Resistance-Associated Genes in *Escherichia coli* Genome Assemblies

## Project overview

This project investigates the distribution of known antimicrobial resistance (AMR)-associated genes and features across eight publicly available *Escherichia coli* genome assemblies.

Genome assembly quality was assessed using QUAST, while AMR-associated features were identified using the Comprehensive Antibiotic Resistance Database (CARD) and Resistance Gene Identifier (RGI). The detected features were curated and compared across isolates using a gene-by-isolate presence/absence matrix.

This project provides a comparative genomic overview of AMR-associated features in the selected genomes. It is an in-silico analysis and does not establish phenotypic antimicrobial resistance.

## Research question

Which known antimicrobial resistance-associated genes and features are detected in the selected *E. coli* genome assemblies, and how do their detection profiles differ between isolates?

## Objectives

1. Assess the quality of selected *E. coli* genome assemblies.
2. Identify known AMR-associated features using CARD/RGI.
3. Compare detected features across the selected isolates.
4. Visualise the distribution of AMR-associated features and resistance mechanisms.
5. Interpret the findings in the context of published research.

## Dataset

Eight publicly available *E. coli* genome assemblies were retrieved from NCBI.

| Sample ID | Assembly accession |
|---|---|
| EC01 | GCF_003697165.2 |
| EC02 | GCF_002853715.1 |
| EC03 | GCF_000210475.1 |
| EC04 | GCF_053078305.1 |
| EC05 | GCF_048568945.1 |
| EC06 | GCF_024300685.1 |
| EC07 | GCF_040571355.1 |
| EC08 | GCF_044324875.1 |

**Data source:** [NCBI Assembly](https://www.ncbi.nlm.nih.gov/datasets/)

**Download date:** 23 November 2026.

Additional genome information is available in [`metadata/genome_metadata.xlsx`](metadata/genome_metadata.xlsx).

## Methods

The analysis consisted of four main stages:

1. **Genome assembly quality assessment:** QUAST v5.3.0 was used to obtain total assembly length, contig number, N50, and GC content.
2. **AMR-associated feature identification:** CARD/RGI v6.0.5 with CARD database v4.0.2 was used to screen genome assemblies. Perfect and Strict detections were retained, Loose detections were excluded, and only complete gene detections were included.
3. **Data curation and comparison:** Detection records were curated, and a gene-by-isolate presence/absence matrix was constructed.
4. **Visualisation:** Comparative figures were generated to illustrate feature counts, distribution across isolates, and resistance mechanisms.

## Key findings

- A total of **78 unique AMR-associated features** were identified across the eight genome assemblies.
- **47 features (60.3%)** were detected in all eight isolates.
- **17 features (21.8%)** were detected in only one isolate within the selected dataset.
- EC02 had the highest number of unique detected features (65), while EC03 and EC04 had the lowest (50 each).
- Antibiotic efflux was the most frequently represented resistance mechanism in the curated feature annotations.

These findings describe database-based genomic detections and should not be interpreted as confirmation of phenotypic antimicrobial resistance.

## Repository contents

| Folder/file | Description |
|---|---|
| `metadata/` | Genome metadata |
| `results/` | Curated AMR results, assembly quality statistics, and presence/absence matrix |
| `figures/` | Figures illustrating comparative analysis results |
| `report/` | Scientific project report |
| `README.md` | Project overview and navigation |

## Figures

### AMR-associated features per isolate

![AMR-associated features per isolate](figures/genes_per_isolate.png)

### Gene presence/absence heatmap

![Gene presence/absence heatmap](figures/gene_presence_absence_heatmap.png)

### AMR features by resistance mechanism

![AMR features by resistance mechanism](figures/amr_features_by_resistance_mechanism.png)

## Limitations

- The analysis includes only eight selected genome assemblies and does not represent the full diversity of *E. coli* populations.
- Genome assembly characteristics and database detection criteria may influence the identification of AMR-associated features.
- A feature not detected by CARD/RGI cannot necessarily be considered biologically absent.
- Gene detection does not confirm gene expression or phenotypic antimicrobial resistance.
- Matched antimicrobial susceptibility testing (AST) data were not included in this analysis.

## References and resources

- [NCBI Assembly and Datasets](https://www.ncbi.nlm.nih.gov/datasets/)
- [QUAST](https://quast.sourceforge.net/)
- [Comprehensive Antibiotic Resistance Database (CARD)](https://card.mcmaster.ca/)
- [Resistance Gene Identifier (RGI)](https://github.com/arpcard/rgi)

## Full scientific report

The complete scientific report, including the introduction, materials and methods, results, discussion, and conclusion, is available here:

📄 **[Read the full scientific report](report/final_report.md)**
