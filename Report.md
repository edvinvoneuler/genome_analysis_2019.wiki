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

Post trimming the RNA samples were of high enough quality to be used.

## Assembly

The two samples were assembled using MegaHit with default settings and was evaluated using metaQUAST with the resulting statistics seen in Table 1.

Table 1. MetaQUAST stats for the assembly. Unless otherwise specified a contig is >= 500bp.

| Assembly                   | final.contigs |
|----------------------------|---------------|
| # contigs (>= 0 bp)        | 776424        |
| # contigs (>= 1000 bp)     | 120277        |
| # contigs (>= 5000 bp)     | 8697          |
| # contigs (>= 10000 bp)    | 2698          |
| # contigs (>= 25000 bp)    | 504           |
| # contigs (>= 50000 bp)    | 120           |
| Total length (>= 0 bp)     | 615242626     |
| Total length (>= 1000 bp)  | 293430465     |
| Total length (>= 5000 bp)  | 94824927      |
| Total length (>= 10000 bp) | 54277869      |
| Total length (>= 25000 bp) | 22446752      |
| Total length (>= 50000 bp) | 9772708       |
| # contigs                  | 364960        |
| Largest contig             | 343433        |
| Total length               | 459284351     |
| GC (%)                     | 48.47         |
| N50                        | 1441          |
| N75                        | 784           |
| L50                        | 66465         |
| L75                        | 178252        |
| # N's per 100 kbp          | 0.00          |

## Binning

For binning the assembly MetaBat was used, it produced 55 bins.



## Examination of bins

### Bin 5:

Bin 5 was found in a clade of exclusively bins from the samples as seen in fig x.

Figure X. Phyolgenetic placement of Bin 5. 
![bin5tree](https://i.imgur.com/sfQMbJ4.png)

The neighbouring clades were of varying genuses but all of the family _Rhodobacteraceae_.
MetaQuast yielded two genomes from that family that were aligned to the assembly so it is likely that one or more bacteria from that family is present in the samples.

Table 2. Gene expression levels in Bin 5.

| Gene | Sample X | Sample Y |
|------------------------------------|----|-----|
| Outer membrane efflux protein BepC |  12|    2|
|Quercetin 2,3-dioxygenase|15|4|
|Small heat shock protein IbpA|175|66|
|Ferredoxin-2|1|10|
|Zinc-type alcohol dehydrogenase-like protein|34|20|
|Nucleid-associated protein YbaB|311|32|
|K(+)-stimulated pyrophosphate-energized sodium pump|1|8|
|Cytosol aminopeptidase|207|26|
|Acetate kinase|5|0|
|Green-light absorbing proteorhodopsin|1|7|

Ferredoxin and Quercetin 2,3-dioxygenase are both aerobic processes, 





