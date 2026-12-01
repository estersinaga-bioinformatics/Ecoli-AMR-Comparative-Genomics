# Comparative analysis of antimicrobial resistance-associated features in *Escherichia coli* genome assemblies

## Abstract

Antimicrobial resistance (AMR) is a major public health concern, and genomic screening provides an approach to identify genes and genetic features associated with resistance. This project aimed to identify and compare AMR-associated features in eight publicly available *Escherichia coli* genome assemblies. Genome assemblies were retrieved from NCBI, assessed using QUAST, and screened using the Comprehensive Antibiotic Resistance Database (CARD) and Resistance Gene Identifier (RGI). A total of 452 detection records were curated, representing 78 unique AMR-associated features across the eight isolates. EC02 had the highest number of unique detected features (65), while EC03 and EC04 had the lowest (50 each). Forty-seven features were detected in all eight isolates, whereas 17 were detected in only one isolate. Efflux was the most frequently represented resistance mechanism in the curated feature set. Comparison with published literature revealed substantial overlap with a previous CARD/RGI analysis of an environmental *E. coli* genome. These findings demonstrate shared and isolate-specific genomic detection patterns within the selected dataset. However, the results represent database-based predictions and do not confirm phenotypic antimicrobial resistance.

## 1. Introduction

Antimicrobial resistance (AMR) occurs when microorganisms develop or acquire mechanisms that enable them to survive exposure to antimicrobial agents. Bacteria may carry genes or genetic variations associated with resistance through mechanisms such as antibiotic inactivation, target alteration, target protection, and reduced intracellular antibiotic concentration.

*Escherichia coli* is a bacterial species commonly found in the intestinal tract of humans and animals. Although many strains are harmless, some can cause infections. Different *E. coli* isolates may possess different genetic backgrounds and accessory genes, including features associated with antimicrobial resistance.

Whole-genome sequencing provides an opportunity to screen bacterial genomes for known AMR-associated features. Bioinformatics tools compare genome sequences against curated databases to identify known resistance-associated genes and mutations. However, database matches represent genomic predictions and do not independently demonstrate gene expression or phenotypic resistance.

In this project, eight publicly available *E. coli* genome assemblies were selected from NCBI for comparative analysis. Genome assembly statistics were assessed using QUAST, and AMR-associated features were identified using CARD/RGI. The detected features were curated into a presence/absence matrix to compare their distribution across isolates.

**Research question:** Which known AMR-associated genes and features are detected in the selected *E. coli* genome assemblies, and how do their detection profiles differ between isolates?

The objectives were to:
1. Retrieve and document publicly available *E. coli* genome assemblies and associated metadata.
2. Assess genome assembly statistics using QUAST.
3. Identify AMR-associated features using CARD/RGI.
4. Construct a gene-by-isolate presence/absence matrix.
5. Visualise and compare detected features across isolates.
6. Interpret the findings using published scientific literature.

## 2. Materials and methods

### 2.1 Genome dataset and metadata collection

Eight publicly available *E. coli* genome assemblies were retrieved from NCBI. The genomic FASTA files and associated metadata were collected on 23 November 2026. All selected assemblies were recorded as complete genomes in the NCBI assembly records.

The selected assemblies were assigned sample identifiers EC01–EC08. Their assembly accessions, strain or isolate information, BioSample accessions, collection sources, and available collection information were recorded.

| Sample | Assembly accession | Strain/isolate | Collection source |
|---|---|---|---|
| EC01 | GCF_003697165.2 | ATCC 11775 | Digestive tract |
| EC02 | GCF_002853715.1 | 14EC020 | Clinical patient |
| EC03 | GCF_000210475.1 | ETEC H10407 | Not reported |
| EC04 | GCF_053078305.1 | 48 | Environmental |
| EC05 | GCF_048568945.1 | 97_3250 | Clinical patient |
| EC06 | GCF_024300685.1 | 2003-3014 | Clinical patient |
| EC07 | GCF_040571355.1 | 12089 | Clinical patient |
| EC08 | GCF_044324875.1 | GF60 | Chicken meat |

The dataset included four clinical isolates and four isolates from other or unreported sources. Collection dates and locations were not consistently available.

### 2.2 Genome assembly quality assessment

Genome assembly quality was assessed using QUAST version 5.3.0. The evaluated statistics included total assembly length, number of contigs, N50, and GC content.

| Sample | Total length (bp) | Contigs | N50 (bp) | GC (%) |
|---|---:|---:|---:|---:|
| EC01 | 5,034,834 | 2 | 4,903,501 | 50.64 |
| EC02 | 5,145,882 | 3 | 4,914,884 | 50.70 |
| EC03 | 5,325,888 | 5 | 5,153,435 | 50.69 |
| EC04 | 6,250,413 | 5 | 5,941,328 | 50.49 |
| EC05 | 6,125,207 | 4 | 5,905,316 | 50.59 |
| EC06 | 5,955,072 | 6 | 5,840,137 | 50.66 |
| EC07 | 5,893,015 | 2 | 5,804,173 | 50.63 |
| EC08 | 6,140,271 | 9 | 5,752,694 | 50.67 |

### 2.3 AMR-associated feature detection

AMR-associated features were identified using the Comprehensive Antibiotic Resistance Database (CARD) and Resistance Gene Identifier (RGI). The analyses were performed using RGI version 6.0.5 and CARD version 4.0.2.

Genome nucleotide FASTA files were analysed individually using consistent settings across all eight assemblies. Perfect and Strict detection categories were included, while Loose hits were excluded. The analysis was restricted to complete genes.

The original RGI output files were retained separately. Detected features, drug class annotations, resistance mechanisms, detection categories, and sequence-related information were curated into a master table.

### 2.4 Data curation and comparative analysis

The curated results were combined into a master table containing 452 detection records. The `Best_Hit_ARO` annotation was used as the feature identifier to construct a presence/absence matrix.

Each unique feature was represented by one row, with the eight isolates represented by separate columns. A value of 1 indicated detection under the selected CARD/RGI settings, while 0 indicated no detection under those settings.

This resulted in a matrix containing 78 unique features across eight isolates. Duplicate records for the same feature within an isolate were represented once in the binary matrix.

### 2.5 Data visualisation

### Figure 1. Number of detected AMR-associated features per isolate

![Figure 1](../figures/genes_per_isolate.png)

### Figure 2A. Presence/absence heatmap of all 78 features

![Figure 2A](../figures/gene_presence_absence_heatmap.png)

### Figure 2B. Features detected in at least two isolates

![Figure 2B](../figures/gene_presence_absence_heatmap_filtered.png)

### Figure 3. Distribution of features by resistance mechanism

![Figure 3](../figures/amr_features_by_resistance_mechanism.png)

![AMR-associated features per isolate](figures/genes_per_isolate.png)

- Figure 1: Number of unique detected AMR-associated features per isolate.

![Gene presence/absence heatmap](figures/gene_presence_absence_heatmap.png)

- Figure 2: Presence/absence heatmap of detected features across the eight isolates.


![AMR features by resistance mechanism](figures/amr_features_by_resistance_mechanism.png)

- Figure 3: Distribution of unique features according to their annotated resistance mechanisms.

The figures were generated using the curated results and presence/absence matrix.

## 3. Results

### 3.1 Genome assembly quality

The eight genome assemblies had total lengths ranging from 5.03 to 6.25 Mb. The number of contigs ranged from 2 to 9, while N50 values ranged from approximately 4.90 to 5.94 Mb. GC content was relatively consistent, ranging from 50.49% to 50.70%.

EC01 and EC07 had the lowest contig counts (two each), whereas EC08 had the highest (nine). EC04 had the highest N50 value (5,941,328 bp), while EC01 had the lowest (4,903,501 bp).

Overall, the QUAST results showed differences in assembly contiguity, although the assemblies had relatively high N50 values compared with their total assembly lengths.

### 3.2 AMR-associated features detected by CARD/RGI

CARD/RGI analysis produced 452 detection records across the eight genome assemblies. After curation and removal of repeated sample-feature combinations for the presence/absence analysis, 78 unique AMR-associated features were identified.

The number of unique detected features varied between isolates:

| Sample | Unique detected features |
|---|---:|
| EC01 | 54 |
| EC02 | 65 |
| EC03 | 50 |
| EC04 | 50 |
| EC05 | 57 |
| EC06 | 54 |
| EC07 | 56 |
| EC08 | 58 |

EC02 had the highest number of detected features (65), followed by EC08 (58) and EC05 (57). EC03 and EC04 had the lowest counts, with 50 features each.

**Figure 1.** Number of unique AMR-associated features detected by CARD/RGI across eight *E. coli* genome assemblies. Each feature was counted once per isolate based on its `Best_Hit_ARO` annotation, considering Perfect and Strict detection categories.

### 3.3 Distribution of features across isolates

The presence/absence matrix showed both shared and isolate-specific detection patterns. Forty-seven of the 78 unique features (60.3%) were detected in all eight isolates. In contrast, 17 features (21.8%) were detected in only one isolate.

EC08 had the highest number of isolate-specific features (six), followed by EC02 (five). EC01 and EC07 each had two isolate-specific features, while EC03 and EC04 each had one. EC05 and EC06 had no features detected exclusively in those isolates.

Examples of isolate-specific annotations included `CTX-M-1`, `sul1`, `aadA`, and `dfrA1` in EC08, and `MCR-1.1` and `sul3` in EC02.

**Figure 2.** Presence/absence heatmap showing the distribution of 78 unique CARD-associated features across the eight *E. coli* genome assemblies. Blue indicates detection (1), while white indicates no detection under the selected CARD/RGI settings (0).

### 3.4 Distribution by resistance mechanism

The optional mechanism analysis showed that antibiotic efflux was the most frequently represented mechanism, with 49 unique feature-mechanism associations. Other categories included antibiotic target alteration (17), antibiotic inactivation (12), antibiotic target replacement (5), and reduced permeability to antibiotics (2).

**Figure 3.** Distribution of unique CARD-associated features according to their annotated resistance mechanisms. Features associated with multiple mechanisms were counted in each applicable category; therefore, the mechanism counts are not mutually exclusive.

## 4. Discussion

### 4.1 Shared and isolate-specific detection profiles

The analysis identified substantial overlap in the detected feature profiles, with 47 of the 78 unique features occurring in all eight isolates. Several commonly detected annotations were associated with efflux systems, including AcrE, AcrF, AcrS, and multiple Mdt-related features.

Efflux systems contribute to bacterial defence by reducing intracellular concentrations of antimicrobial compounds. Their frequent representation in the curated results highlights the importance of efflux-associated annotations in the CARD/RGI profiles of the selected genomes.

At the same time, 17 features were detected in only one isolate. EC08 and EC02 showed the largest numbers of isolate-specific features. These differences demonstrate variation in the distribution of database-associated features across the selected genomes. However, isolate-specific detection in this dataset does not mean that a feature is unique to that isolate in the wider *E. coli* population.

### 4.2 Relationship between feature counts and assembly quality

EC02 had the highest number of detected features despite having an N50 of approximately 4.91 Mb. EC03 and EC04 had the lowest feature counts, although their N50 values differed. These observations do not show an obvious relationship between the number of detected features and assembly contiguity.

Assembly fragmentation may affect detection if a gene is incomplete or split across contigs. In addition, the use of Perfect and Strict categories and complete genes only may have excluded partial or lower-confidence matches. Consequently, a feature recorded as not detected should not be interpreted as definitive biological absence.

### 4.3 Collection sources and metadata

Four isolates originated from clinical patients, while the remaining isolates were recorded as originating from the digestive tract, an environmental source, chicken meat, or an unreported source.

EC02, a clinical isolate, had the highest number of detected features. EC08, obtained from chicken meat, also had a relatively high count. These observations may be useful for further investigation of AMR-associated features across different sources.

However, the small sample size and uneven representation of collection sources prevent reliable conclusions about associations between source and AMR-associated feature profiles. The observed patterns should therefore be considered descriptive and preliminary.

### 4.4 Potential role of plasmids and mobile genetic elements

Plasmids and other mobile genetic elements may contribute to the acquisition and dissemination of AMR-associated genes. Several features identified in this project, including `MCR-1.1`, `sul1`, `sul3`, and `CTX-M-1`, make their genomic context relevant for further investigation.

Nevertheless, the CARD/RGI analysis did not determine whether these features were located on plasmids or chromosomes. Additional analyses, such as plasmid identification and mobile genetic element characterisation, would be needed to investigate their genomic context and potential involvement in horizontal gene transfer.

### 4.5 Comparison with published studies

Olanrewaju et al. (2024) analysed an environmental *E. coli* WG5D genome from a drinking-water source using CARD/RGI. Their analysis identified 49 AMR-associated features, including 21 Perfect and 28 Strict hits. Comparison with the present dataset identified 48 matching features across the eight selected genomes.

The shared annotations included several efflux-associated features, such as AcrE, AcrF, AcrS, and multiple Mdt- and Emr-related features. This overlap suggests that many CARD-associated features identified in the present dataset have also been reported in an independently analysed *E. coli* genome. However, differences in dataset size and potentially in database versions and analysis settings should be considered when interpreting the comparison.

Kaspersen et al. (2024) investigated 3,745 *E. coli* isolates from humans, food-producing animals, and retail meat across six European countries. Their study used ResFinder and examined both vertical and horizontal transmission, including the distribution of IncI1 plasmids carrying resistance determinants. The authors reported differences in AMR profiles between One Health compartments and identified conserved plasmids across isolates from different sources and countries.

This study provides broader biological context for the collection sources represented in the present dataset and highlights the potential contribution of plasmids to AMR dissemination. However, because Kaspersen et al. used ResFinder rather than CARD/RGI, their detection counts are not directly comparable with those obtained in this project.

### 4.6 Study limitations

Several limitations should be considered when interpreting the results:

1. The dataset consisted of only eight selected genome assemblies and cannot represent the broader diversity of *E. coli* populations.
2. Collection-source metadata were unevenly distributed, and some collection information was unavailable.
3. Assembly fragmentation may influence the detection of complete genes.
4. CARD/RGI results depend on database coverage, reference models, software versions, and detection criteria.
5. Only Perfect and Strict hits and complete genes were included in the curated comparison.
6. The analysis did not determine whether detected features were located on plasmids or chromosomes.
7. No matched phenotypic antimicrobial susceptibility testing data were analysed. Therefore, genomic detection cannot confirm whether an isolate is clinically resistant or susceptible to a particular antibiotic.

## 5. Conclusion

This project identified and compared AMR-associated features in eight publicly available *E. coli* genome assemblies using CARD/RGI. A total of 78 unique features were detected across the dataset, with 47 shared by all eight isolates and 17 detected in only one isolate. EC02 had the highest number of unique detected features, while EC03 and EC04 had the lowest.

Efflux was the most frequently represented resistance mechanism in the curated feature set. Comparison with published literature demonstrated substantial overlap with a previous CARD/RGI analysis and provided broader context for the distribution of AMR-associated features across different sources and the potential role of plasmids.

Overall, the analysis demonstrates variation and overlap in CARD-associated genomic detection profiles among the selected *E. coli* assemblies. Further investigation involving plasmid characterisation and matched phenotypic susceptibility data would be needed to better understand the genomic context and clinical significance of the detected features.

## 6. References

1. Olanrewaju, O. S., Molale-Tom, L. G., Kritzinger, R. K., & Bezuidenhout, C. C. (2024). Genome mining of *Escherichia coli* WG5D from drinking water source: unraveling antibiotic resistance genes, virulence factors, and pathogenicity. *BMC Genomics, 25*, 263. https://doi.org/10.1186/s12864-024-10110-x

2. Kaspersen, H. P., Brouwer, M. S. M., Nunez-Garcia, J., et al. (2024). *Escherichia coli* from six European countries reveals differences in profile and distribution of critical antimicrobial resistance determinants within One Health compartments, 2013 to 2020. *Eurosurveillance, 29*(47), 2400295. https://doi.org/10.2807/1560-7917.ES.2024.29.47.2400295

3. Comprehensive Antibiotic Resistance Database (CARD). https://card.mcmaster.ca/

4. Resistance Gene Identifier (RGI). https://github.com/arpcard/rgi

5. QUAST: Quality Assessment Tool for Genome Assemblies. https://quast.sourceforge.net/

6. NCBI Datasets. https://www.ncbi.nlm.nih.gov/datasets/

---

