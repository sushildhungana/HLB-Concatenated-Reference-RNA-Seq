# Concatenated-Reference RNA-Seq Analysis of the Citrus Huanglongbing Pathosystem

Code, configuration and supplementary tables for the MSc Bioinformatics thesis
**"A Concatenated-Reference RNA-Seq Investigation of Gene Expression Dynamics in the Citrus Huanglongbing Pathosystem."**

The project reanalyses publicly available citrus RNA-seq data using a concatenated host plus pathogen reference, so that *'Candidatus* Liberibacter asiaticus' (CLas) expression can be recovered from libraries that were originally sequenced to study the host alone. Both organisms are then described from the same set of reads.

> **Status:** this repository accompanies a thesis submitted in 2026. Code, configuration files and supplementary tables are being uploaded progressively. The repository address is permanent; its contents will continue to be added to.

## Thesis

| | |
|---|---|
| Author | Sushil Dhungana |
| Degree | MSc in Bioinformatics |
| Institution | Pokhara University, Nepal |
| Supervisor | Assoc. Prof. Namraj Dhami, Ph.D. |
| Year | 2026 |

## What the analysis does

A CLas-only pipeline is first applied to psyllid, citrus midrib and seed coat samples. The citrus samples are then realigned to a combined citrus plus CLas reference to test whether the pathogen signal is retained. The validated framework is applied to leaf midrib libraries from infected and mock-grafted sweet orange at 4 and 8 weeks after pruning, and every significant enrichment term is traced back to the genes that produced it.

Main steps:

1. Read retrieval and quality control
2. Construction of the concatenated citrus plus CLas reference
3. Alignment, read partitioning by organism and gene-level counting
4. Differential expression for host and pathogen
5. Functional analysis (GO, KEGG) with gene-level verification of every enriched term
6. Promoter motif analysis of citrus infection-responsive gene sets
7. Transcription factor activity analysis

## Software

Analyses were run in versioned conda environments (`rnaseq_core`, `motif`, `motif_v2`, `tf_activity`) with R 4.5.2 for the Bioconductor steps. Exact versions are recorded in Appendix 5 of the thesis and in the environment files in this repository.

| Step | Tools |
|---|---|
| Download | aria2 |
| Quality control and trimming | fastp |
| Alignment | HISAT2, samtools |
| Counting | featureCounts (Subread) |
| Differential expression | DESeq2 |
| Annotation | eggNOG-mapper, DIAMOND, seqkit |
| Enrichment | clusterProfiler, KEGG |
| Motifs | MEME Suite, HOMER |
| Transcription factors | PlantTFDB, PlantRegMap, DAP-seq data |

## Data

All sequencing data reanalysed here are public. No new sequencing was generated.

| Accession | Role |
|---|---|
| PRJNA1127494 / GSE270557 | CLas-only investigation (psyllid, midrib, seed coat) |
| PRJNA1176309 | Host and pathogen investigation (infected and mock midribs, 4 and 8 WAP) |
| PRJNA748963 / GSE180624 | Additional comparison dataset |

Reference sequences:

| Accession | Genome |
|---|---|
| GCF_022201045.2 | *Citrus sinensis* |
| NC_012985.3 / GCF_000023765.2 | CLas strain psy62 |
| CP010804.2 | CLas strain A4 (ortholog crosswalk) |
| GCF_000006965.1 | Additional reference |

## Supplementary tables

Supplementary tables referenced in the thesis are provided here as CSV files under `supplementary/`, named to match their numbering in the text (for example `Table_S17_*.csv`). CSV is used rather than spreadsheet format so that the tables can be previewed directly in the browser.

## Repository layout

```
.
|-- envs/            conda environment files
|-- scripts/         pipeline and analysis scripts
|-- config/          configuration and sample metadata
|-- supplementary/   supplementary tables (CSV)
`-- README.md
```

## Citation

If you use this code, please cite the thesis:

> Dhungana, S. (2026). *A Concatenated-Reference RNA-Seq Investigation of Gene Expression Dynamics in the Citrus Huanglongbing Pathosystem.* MSc thesis, Pokhara University, Nepal.

## License

Code in this repository is released under the MIT License. Supplementary tables are released under CC BY 4.0.

## Contact

Questions and issues are welcome through the Issues tab of this repository.
