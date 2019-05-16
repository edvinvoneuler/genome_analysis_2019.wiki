Abstract

##TODO

# Introduction

This study uses a metagenomic approach to map the activity of bacterias who inhabit so called "dead zones", aquatiq areas with low levels of disolved oxygen. Metagenomic de novo assembly makes it possible to detect novel uncultivateable species and mapping their transcriptome can help us understand their metabolic roles and activity in these areas.

# Results

## FastQC

We were supplied with trimmed DNA- and untrimmed RNA samples. They were all ran through FastQC to determine read quality.

![DNA_TRIMMED](https://i.imgur.com/vlIwsq0.jpg)
Figure 1. Read quality of a trimmed DNA sample SRR4342129, forward strand

The DNA-samples were already trimmed which was confirmed by FastQC by them having good quality of the remaining reads.

![RNA_UNTRIMMED](https://i.imgur.com/tPvgEO5.jpg)
Figure 2. Read quality of a untrimmed RNA sample SRR4342137, reverse strand.

The RNA samples had too low quality and therefore needed to be trimmed.

## Trimmomatic

![RNA_TRIMMED](https://i.imgur.com/7f48qVN.jpg)
Figure 3. FastQC output after Trimmomatic showing read quality of the trimmed RNA sample SRR4342137, reverse strand.