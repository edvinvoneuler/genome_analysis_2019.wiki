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

| Assembly                    | final.contigs     |
|-----------------------------|-------------------|
| # contigs (>= 0 bp)         | 776424            |
| # contigs (>= 1000 bp)      | 120277            |
| # contigs (>= 5000 bp)      | 8697              |
| # contigs (>= 10000 bp)     | 2698              |
| # contigs (>= 25000 bp)     | 504               |
| # contigs (>= 50000 bp)     | 120               |
| Total length (>= 0 bp)      | 615242626         |
| Total length (>= 1000 bp)   | 293430465         |
| Total length (>= 5000 bp)   | 94824927          |
| Total length (>= 10000 bp)  | 54277869          |
| Total length (>= 25000 bp)  | 22446752          |
| Total length (>= 50000 bp)  | 9772708           |
| # contigs                   | 364960            |
| Largest contig              | 343433            |
| Total length                | 459284351         |
| Reference length            | 177983132         |
| N50                         | 1441              |
| N75                         | 784               |
| L50                         | 66465             |
| L75                         | 178252            |
| # misassemblies             | 20                |
| # misassembled contigs      | 15                |
| Misassembled contigs length | 19017             |
| # local misassemblies       | 10                |
| # scaffold gap ext. mis.    | 0                 |
| # scaffold gap loc. mis.    | 0                 |
| # unaligned mis. contigs    | 76                |
| # unaligned contigs         | 363754 + 669 part |
| Unaligned length            | 458827327         |
| Genome fraction (%)         | 0.220             |
| Duplication ratio           | 1.484             |
| # N's per 100 kbp           | 0.00              |
| # mismatches per 100 kbp    | 4114.18           |
| # indels per 100 kbp        | 69.42             |
| Largest alignment           | 3512              |
| Total aligned length        | 341413            |

From metaQuast we aquire putative taxa derived from comparing 16S sequences. However, as seen in Table 1. only 22% of the genomes of the taxa were aligned and only approximately 1500 out of the 364960 actually aligned to the references, so there's a lot of unaligned contigs still in the sample.

Table 2. References from the 16S database from metaQuast blast search.

|Genome	|# fragments|Length, bp|# assemblies|Mean genome fraction, %|# misassembled blocks|
|-------|-----------|----------|------------|-----------------------|---------------------|
|Candidatus Nitrosoarchaeum limnia SFB1|1|1 772 718|1|0.349|7|
|Crocinitomix catalasitica|71|4.622.888|1|0.025|7|
|Endozoicomonas numazuensis|31|6.342.227|1|0.077|3|
|Flavobacterium sp. SCGC AAA160 P02|80|2.544.614|1|0.120|8|
|Nocardia puris|60|7.694.151|1|	0.010|	2|
|Oceanicola granulosus HTCC2516|9|4.053.139|1|0.334|6|
|Olavius algarvensis Delta 4 endosymbiont|172|6.996.717|1|0.025|8|
|Planctomyces maris DSM 8797|125|7.777.997|1|0.024|3|
|Planctomycetaceae bacterium FC18|57|6.529.821|1|0.009|3|
|Planctomycetes bacterium SCGC AAA282 C19|71|873.207|1|0.047|0|
|Polaribacter sp. Hel I 88|1|3.996.527|1|0.122|5|
|Polyangium fumosum|201|12.981.589|1|0.005|4|
|Prosthecobacter debontii|56|6.292.356|1|0.011|2|
|Pseudoalteromonas sp. OCN003|2|4.815.987|1|0.139|8|
|Pseudomonas aestusnigri|27|3.836.967|1|0.048|7|
|Rhodobacteraceae bacterium HIMB11|34|3.098.747|1|6.961|25|
|Rhodococcus koreensis|9|10.311.574|1|0.017|4|
|Roseobacter sp. SK209 2 6|29|4.555.826|1|0.295|5|
|Scytonema millei VB511283|17|5.969.679|1|0.001|0|
|Serratia symbiotica|1|650.317|1|0.131|2|
|Shewanella sp. ANA 3|2|5.251.146|1|0.131|5|
|Shewanella woodyi ATCC 51908|1|5.935.403|1|0.133|4|
|Streptomyces cyaneogriseus subsp. noncyanogenus|1|7.762.396|1|0.083|9|
|Synechococcus sp. CC9311|1|2.606.748|1|0.401|12|
|Syntrophus aciditrophicus|1|3.179.300|1|0.028|12|
|Tenacibaculum sp. SG 28|17|2.801.347|1|0.091|6|
|Thalassospira xiamenensis M 5 DSM 17429|2|4.768.950|1|0.080|7|
|Thiohalobacter thiocyanaticus|2|3.299.615|1|0.085|7|
|Thiorhodospira sibirica ATCC 700588|186|3.188.869|1|0.064|6|
|Umezawaea tangerina|34|10.685.010|1|0.014|4|
|Ureibacillus thermosphaericus|1|3.488.104|1|0.156|3|
|Vibrio sinaloensis|50|4.537.917|1|0.037|0|
|Vibrio tubiashii ATCC 19109|6|5.540.337|1|0.230|4|
|alpha proteobacterium SCGC AAA015 O19|157|1.742.668|1|1.009|16|
|gamma proteobacterium SCGC AB 629 P17|70|1.424.092|1|0.693|11|
|marine gamma proteobacterium HTCC2080|25|3.576.081|1|0.231|14|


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

| Gene | Oxic Sample | Hypoxic Sample |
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

### Bin 15:
| Gene | Oxic Sample | Hypoxic Sample |
|------------------------------------|----|-----| 
|Hypothetical Protein|212	|63|
|Hypothetical Protein	|114	|33|
|L-rhamnose 1-dehydrogenase (NADP(+))	|3	|120|
|Hypothetical Protein	|5	|32|
|Hypothetical Protein	|396	|114|
|Hypothetical Protein	|392	|374|
|Plastocyanin|363	|812|
|Metallothiol transferase FosB	|31	|121|
|Hypothetical Protein	|57	|495|
|Hypothetical Protein	|133	|1423|
|Hypothetical Protein	|1	|419|
|Hypothetical Protein|	0|97|
|Hypothetical Protein|	5|1674|
|Hypothetical Protein|	6|731|
|Hypothetical Protein|	0|102|
|Hypothetical Protein| 3|82|
|Hypothetical Protein|3|237|
|Hypothetical Protein	|2|	167|

















