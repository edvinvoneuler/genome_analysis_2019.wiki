# Project Plan for Project in Genome Analysis: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”

This study uses a metagenomic approach to map the activity of bacterias who inhabit so called "dead zones", aquatiq areas with low levels of disolved oxygen. Metagenomic _de novo_ assembly makes it possible to detect novel uncultivateable species and mapping their transcriptome can help us understand their metabolic roles and activity in these areas.

## Main Analysis:

* Reads Quality Control (+ Trimming of test set)
* Metagenomic Assembly
* Binning Assembly
* Quality check of assembly and bins
* Functional annotation
* Phylogenetic placement of bins
* Analyses of activity of different bins

## Extra Analyses:

* Abundance of different organisms/ bins
* Refine taxonomic ID of assembled genomes
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chose gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc)
* Comparisons across bins (pathways, expression certain genes groups, etc)
* Comparative genomics of bins
* Ortholog gene clustering of bins

## Timeplan, Runtime Estimation with 2 cores.
### 1. Quality Control of reads: FastQC. Runtime estimation:~ 15 minutes 
Fast and easy method of evaluating the quality of the reads to raise flags about problems in our raw data before we
initialize our heavier pipelines.

### 1.b Trimming: Trimmomatic Runtime estimation: Unknown. Only used on a test subset
Trimmomatic trims bad quality reads as well as removes the Illumina adapters from the library prep.

_NOTE FROM LAB MANUAL:_ Trimmomatic will perform the different filtering steps in the same order
as specified on the command line. In this case the order of the settings
is important!

### 2. Metagenome Assembly: Megahit. Runtime Estimation: ~6h

MEGAHIT is am NGS assembler optimized for metagenomes.

_NOTE FROM LAB MANUAL_: Use “--kmin-1pass” to reduce memory usage or it will crash in
UPPMAX

### Checkpoint 1, 12/4: Assembly Deadline

### 3. Binning: Metabat. Runtime Estimation: <30 minutes

Metabat is a software that splits our assembled DNA into separate bins, representing different species.

### Checkpoint 2, 24/4: Binning Deadline

### 4. Quality Control of Assembly and Bins: Quast; Runtime Estimation: ~45 mins. CheckM; Runtime Estimation: ~2h.

### 5. Gene annotation: Prokka. Runtime Estimation:  ~ 1h

### Checkpoint 3, 2/5: QC of Assembly/Bins and Annotation.

### 6. Expression level, RNA Mapping: BWA. Runtime Estimation: ~4-6h

### Checkpoint 4, 7/5: RNA Mapping Deadline.

### 7. Phylogenic placement of Bins: Phylophlan. Rumtime Estimation: ~6h

### Checkpoint 5, 13/5: Phylogenetic Binnin
