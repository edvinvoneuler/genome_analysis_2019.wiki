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

### 1.b Trimming: Trimmomatic Runtime estimation: Unknown. Only used on the RNA.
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

QUAST evaluates how good agenerated genome assembly is, both with and without a reference genome to compare with, and accepts multiple assemblies as in the case of metagenomic assemblies.

metaQUAST has a few features special for metagenomic assembly:
* Huge species diversity – the tool accepts multiple references and makes multi-genome tables and plots, including Krona charts.
* Commonly unknown species content – the tool automatically detects and downloads reference sequences from NCBI.
* Presence of highly relative genomes – the tool detects chimeric contigs and reports "interspecies misassemblies" in addition to the regular assembly errors types. 

CheckM provides a set of tools for assessing the quality of genomes when analysing metagenomic data. It evaluates the bins  and calculates an estimated completeness/contamination as well as outputs a estimated taxonomic ID using key genomic characteristics, e.g. GC content or coding density, or sets of genes that are common and single-copy.

_NOTES FROM LAB MANUAL:_ 
If running the “lineage_wf” analysis, use 4 cores and the flag “--reduced_tree”,
otherwise the analysis will crash from lack of memory. We recommend that
you use an batch script to run this analysis.

CheckM will complain if the input files have a dot “.” in their names (as
Metabat output files do!). So make sure to rename Metabat output bin names
before running checkM on them.

### 5. Gene annotation: Prokka. Runtime Estimation:  ~ 1h

Prokka is a software tool to annotate bacterial (or archaeal/viral) genomes. Prokka combines both structural and functional annotation.

### Checkpoint 3, 2/5: QC of Assembly/Bins and Annotation.

### 6. Expression level, RNA Mapping: BWA. Runtime Estimation: ~4-6h

TODO: Do we need to do RNA assembly or is it enough with a read mapping?

BWA is a package for mapping low-divergent sequences against a reference
genome, as long as they do not contain an exon-intron structure

This will be used to map the transcriptome (exones only) to the reference genome (metagenomic assemblies).

### Checkpoint 4, 7/5: RNA Mapping Deadline.

### 7. Phylogenic placement of Bins: Phylophlan. Rumtime Estimation: ~6h

Phylophlan is a computational pipeline specialized for metagenomic sequence data and used for reconstructing phylogenetic trees based on genome sequence information.

_NOTE FROM LAB MANUAL:_

You have to install Phylophlan in your home in UPPMAX. Use the following
commands to downloading and uncompressing it:

`$wget https://bitbucket.org/nsegata/phylophlan/get/default.tar.gz`

`$ tar -xzvf default.tar.gz`

Phylophlan has to be run from the installation folder. Create a project folder in
the "input" folder containing all protein sequences you want to analyze

Needs modules python, biopython, FastTree, muscle, usearch/5.2.32. You have to use this version of usearch!

### Checkpoint 5, 13/5: Phylogenetic Binning
