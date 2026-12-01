# Analysis workflow notes

## Project overview

This document records the computational workflow used for the comparative analysis of antimicrobial resistance-associated genes in eight *Escherichia coli* genome assemblies.

## 1. Genome data collection

- Data source: NCBI Assembly.
- Number of genome assemblies: 8.
- Genome format: Genomic FASTA (`.fna`).
- Assembly level: Complete genome.
- Download date: 23 November 2026.
- Assembly metadata were recorded separately in `metadata/genome_metadata.xlsx`.

## 2. Genome assembly quality assessment

Genome assembly statistics were assessed using QUAST.

- Software: QUAST v5.3.0.
- Input: Eight genomic FASTA files.
- Recorded statistics:
  - Total assembly length
  - Number of contigs
  - N50
  - GC content
- Output: `results/assembly_quality.xlsx`

## 3. AMR-associated feature identification

Genome sequences were screened using CARD/RGI.

- Tool: Resistance Gene Identifier (RGI).
- RGI version: 6.0.5.
- CARD database version: 4.0.2.
- Input: Genomic nucleotide FASTA files.
- Detection categories retained: Perfect and Strict.
- Loose detections: Excluded.
- Gene completeness: Complete genes only.
- Original text and JSON outputs were retained for each genome assembly.

## 4. Data curation

The RGI outputs were reviewed and compiled into a curated dataset.

The curated results included feature annotations, drug classes, resistance mechanisms, detection categories, and sequence identity information where available.

Output:
- `results/AMR_master_curated.csv`

## 5. Comparative analysis

A gene-by-isolate presence/absence matrix was constructed to compare detected features across the eight genome assemblies.

- 1: Feature detected under the selected CARD/RGI criteria.
- 0: Feature not detected under the selected CARD/RGI criteria.

Repeated detections of the same feature within an isolate were represented once in the matrix.

Output:
- `results/gene_presence_absence_matrix.csv`

## 6. Data visualisation

Three figures were prepared to summarise the comparative results:

1. `figures/genes_per_isolate.png`
2. `figures/gene_presence_absence_heatmap.png`
3. `figures/amr_features_by_resistance_mechanism.png`

## 7. Software and database versions

| Tool | Version |
|---|---|
| QUAST | 5.3.0 |
| RGI | 6.0.5 |
| CARD | 4.0.2 |

## 8. Interpretation and limitations

The analysis describes the detection of known AMR-associated features in the selected genome assemblies. Detection does not establish gene expression or phenotypic antimicrobial resistance. Features not detected under the selected criteria should not automatically be interpreted as biologically absent.

The dataset consists of eight selected genome assemblies and should not be considered representative of all *E. coli* populations.
