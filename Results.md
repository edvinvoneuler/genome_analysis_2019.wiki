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

The N50 is value is alright at 1441bp, it's not the only relevant statistic of an assembly but it is more reliable compared to using avg. contig length or number of contigs as it takes the larger contigs into larger consideration as the assembly is very likely to have a high number of very small contigs that would scew those values.

Thrash _et al._ got approximately 28.000 contigs with a size larger than 3kbp, compared to my assembly with 8697 contigs > 5000kbp. I think considering that my assembly is based on a small subset of the data available to _Trash et al_ it is to be expected that mine is slightly more fragmented as less data would mean a higher chance of non-overlapping k-mers.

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



## Binning and binning evaluation.

For binning the assembly MetaBat was used, it produced 55 bins and was bin evaluation was performed with CheckM using the _qa_ option.

Table 3.

|Bin Id|Marker lineage|# genomes|# markers|# marker sets|0|1|2|3|4|5+|Completeness|Contamination|Strain heterogeneity|
|-----|-----------|----|--|--|-|-|-|-|-|--|------|-------|----|
|bin40|root (UID1)|5656|56|24|0|0|0|0|0|56|100.00|1362.91|1.51|
|bin17|k__Bacteria (UID203)|5449|104|58|1|11|20|36|27|9|98.28|156.30|31.32|
|bin49|k__Bacteria (UID203)|5449|104|58|2|81|21|0|0|0|96.55|11.36|14.29|
|bin16|k__Bacteria (UID203)|5449|104|58|2|28|69|4|1|0|96.55|86.05|20.69|
|bin29|k__Bacteria (UID2565)|2921|143|87|4|128|11|0|0|0|96.48|5.33|0.00|
|bin45|c__Gammaproteobacteria (UID4274)|112|577|287|76|494|7|0|0|0|94.94|1.50|0.00|
|bin9|k__Bacteria (UID203)|5449|104|58|3|28|36|25|12|0|94.83|128.76|31.15|
|bin11|k__Bacteria (UID2565)|2921|142|87|8|133|1|0|0|0|94.47|1.15|100.00|
|bin23|k__Archaea (UID2)|207|149|107|7|15|22|47|38|20|93.46|215.66|14.45|
|bin54|k__Bacteria (UID203)|5449|102|56|5|15|68|14|0|0|92.86|82.95|5.45|
|bin26|k__Bacteria (UID2495)|2993|147|91|24|123|0|0|0|0|91.21|0.00|0.00|
|bin15|k__Archaea (UID2)|207|145|103|15|52|44|26|5|3|89.89|98.54|17.03|
|bin33|k__Bacteria (UID203)|5449|104|58|8|21|63|12|0|0|87.93|62.81|11.11|
|bin18|k__Bacteria (UID203)|5449|104|58|36|58|10|0|0|0|87.54|12.93|10.00|
|bin53|k__Bacteria (UID2565)|2921|146|90|18|127|1|0|0|0|86.33|1.11|0.00|
|bin41|c__Gammaproteobacteria (UID4267)|119|544|284|65|467|12|0|0|0|85.79|3.08|25.00|
|bin8|k__Archaea (UID2)|207|149|107|21|68|60|0|0|0|84.51|43.61|51.67|
|bin6|k__Bacteria (UID203)|5449|104|58|47|57|0|0|0|0|84.48|0.00|0.00|
|bin5|k__Bacteria (UID203)|5449|104|58|10|62|31|1|0|0|84.48|21.29|64.71|
|bin48|k__Bacteria (UID2565)|2921|142|87|29|102|10|1|0|0|81.57|7.38|15.38|
|bin4|p__Cyanobacteria (UID2143)|129|472|368|80|379|13|0|0|0|81.34|2.99|38.46|
|bin50|k__Bacteria (UID203)|5449|104|58|21|49|33|1|0|0|80.02|12.15|2.78|
|bin37|p__Euryarchaeota (UID3)|148|188|125|46|141|1|0|0|0|78.35|0.80|0.00|
|bin39|k__Bacteria (UID203)|5449|104|58|18|55|25|4|2|0|77.76|30.56|2.04|
|bin36|p__Bacteroidetes (UID2605)|350|316|210|73|233|9|1|0|0|77.29|3.62|8.33|
|bin30|f__Rhodobacteraceae (UID3360)|56|582|313|143|266|161|12|0|0|74.91|33.44|27.92|
|bin1|p__Euryarchaeota (UID3)|148|188|125|40|146|2|0|0|0|73.20|1.60|50.00|
|bin32|o__Actinomycetales (UID1663)|488|310|185|73|228|7|2|0|0|72.99|2.43|53.85|
|bin22|k__Bacteria (UID2565)|2921|140|85|36|96|3|5|0|0|69.55|0.94|0.00|
|bin42|p__Actinobacteria (UID1454)|732|199|116|68|125|6|0|0|0|64.15|4.53|83.33|
|bin7|k__Bacteria (UID203)|5449|103|57|40|43|15|5|0|0|59.49|18.59|70.00|
|bin25|k__Bacteria (UID2982)|88|230|148|98|129|3|0|0|0|58.46|1.69|0.00|
|bin10|k__Bacteria (UID1452)|924|151|101|64|86|1|0|0|0|57.44|0.99|0.00|
|bin51|p__Euryarchaeota (UID3)|148|188|125|91|92|5|0|0|0|49.95|3.47|0.00|
|bin19|k__Bacteria (UID203)|5449|104|58|71|24|9|0|0|0|46.72|13.28|44.44|
|bin46|k__Bacteria (UID2495)|2993|147|91|86|50|6|3|2|0|43.94|16.48|25.93|
|bin38|k__Bacteria (UID3187)|2258|190|119|98|91|1|0|0|0|42.06|0.05|0.00|
|bin35|k__Bacteria (UID203)|5449|104|58|75|18|10|1|0|0|40.00|15.52|7.69|
|bin14|k__Bacteria (UID203)|5449|104|58|77|26|1|0|0|0|39.66|1.72|0.00|
|bin2|k__Bacteria (UID203)|5449|104|58|74|30|0|0|0|0|36.21|0.00|0.00|
|bin24|k__Bacteria (UID203)|5449|104|58|84|20|0|0|0|0|33.62|0.00|0.00|
|bin44|k__Bacteria (UID203)|5449|103|57|83|20|0|0|0|0|32.46|0.00|0.00|
|bin47|k__Bacteria (UID203)|5449|104|58|83|21|0|0|0|0|28.10|0.00|0.00|
|bin13|k__Bacteria (UID203)|5449|104|58|84|20|0|0|0|0|23.79|0.00|0.00|
|bin12|k__Bacteria (UID2982)|88|230|148|162|67|1|0|0|0|19.35|0.04|0.00|
|bin34|k__Bacteria (UID203)|5449|103|58|93|10|0|0|0|0|15.52|0.00|0.00|
|bin3|k__Bacteria (UID203)|5449|104|58|96|8|0|0|0|0|12.93|0.00|0.00|
|bin31|k__Bacteria (UID203)|5449|104|58|89|15|0|0|0|0|12.72|0.00|0.00|
|bin27|k__Bacteria (UID2565)|2921|142|87|115|26|1|0|0|0|10.64|0.07|0.00|
|bin20|k__Archaea (UID2)|207|149|107|141|8|0|0|0|0|7.48|0.00|0.00|
|bin21|k__Bacteria (UID203)|5449|104|58|100|4|0|0|0|0|6.90|0.00|0.00|
|bin52|root (UID1)|5656|56|24|55|1|0|0|0|0|4.17|0.00|0.00|
|bin55|k__Bacteria (UID203)|5449|103|57|100|3|0|0|0|0|0.48|0.00|0.00|
|bin43|root (UID1)|5656|56|24|56|0|0|0|0|0|0.00|0.00|0.00|
|bin28|root (UID1)|5656|56|24|56|0|0|0|0|0|0.00|0.00|0.00|

The results from checkM was filtered to only keep bins with <100 Contamination and >80 Completeness in order to not minimize the bins with contigs from multiple species.

## Annotation

Prokka stats for a selection of bins:

|        |Bin5    |Bin15  |Bin49|
|--------|--------|-------|-----|
|contigs:| 659    |892    |241  |
|bases:  | 2999899|3997410|3076118|
|tmRNA:  | 1      |       |     |
|tRNA:   | 18     |59     |41   |
|repeat region|   |       |1    |
|rRNA    |        |3      |     |
|CDS:    |2846    |4706   |2826 |

## RNA Mapping:

Each RNA samples was mapped to each bin using BWA.

Samtools flagstat for bin 5 - RNA sample SRR4342139 (Hypoxic)
![bin5flagstat](https://i.imgur.com/WrYzcS2.png)

Samtools flagstat for bin 5 - RNA sample SRR4342137(Oxic)
![bin5flagstat37](https://i.imgur.com/WclUWR1.png)

We can already see that the Hypoxic sample has a larger amount of RNA mapping to it, indicating higher activity in hypoxic environments.

## Bin Expression Level and Phyologenetic Placement:

### Bin 5:

Bin 5 was found in a clade of exclusively bins from the samples as seen in Figure 4.

![bin5tree](https://i.imgur.com/sfQMbJ4.png)

Figure 4. Phyolgenetic placement of Bin 5. 

The neighbouring clades were of varying genuses but all of the family _Rhodobacteraceae_. MetaQuast yielded two genomes from that family that were aligned to the assembly so it is likely that one or more bacteria from that family is present in the samles.

Table 4. Gene expression levels in Bin 5.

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

The examined proteins from Bin 5 does not reveal any distinct hypoxic or oxic features

### Bin 15:

Table. 5. Bin 15 Expression levels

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

Many highly expressed proteins in bin 15 are so far uncategorized. This is not surprising as the study is focused at revealing previously uncultivated organisms. It is likely that some of them are involved in the survival in hypoxic environments.



![bin15_phylo](https://i.imgur.com/2kTWv1V.png)

The nearest neighbor of bin 15 is _Nitrosopumilus maritimus_, a archaea capable of surviving in harsh, oligotrophic environments low on DO. CheckM also predicted bin 15 to be an Archaea.

### Bin 49

Table 6. Top 10 expressed proteins in bin 49.

|     | bin49_gene                            | Oxic    | Hypoxic |
|-----|---------------------------------------|---------|---------|
| 121 | hypothetical protein                  | 200     | 0       |
| 175 | hypothetical protein                  | 6       | 104     |
| 73  | hypothetical protein                  | 14      | 90      |
| 35  | hypothetical protein                  | 9       | 89      |
| 194 | Fimbrial protein                      | 5       | 83      |
| 115 | hypothetical protein                  | 7       | 75      |
| 4   | hypothetical protein                  | 73      | 41      |
| 70  | hypothetical protein                  | 1       | 72      |
| 6   | Isocitrate dehydrogenase [NADP]       | 3       | 69      |
| 39  | NADH-quinone oxidoreductase subunit L | 5       | 68      |

There are no proteins that would indicate a adaptation to hypoxic life except that it has highly expressed dehydrogenases so at least it's metabolically active.

![bin49](https://i.imgur.com/B4Ni7He.png)

Figure 5. Phylogenetic placement of Bin 49.

Its closest neighbor is _Thermodesulfovibrio yellowstonii_, which is a sulfur reducing theromophilic bacteria. This is well in line with the article as they found many sulfur reducing bacteria.

### Bin 16

Table 7. Bin 16 top 10 expressed proteins.

|     | bin16_gene                                       | Oxic    | Hypoxic |
|-----|--------------------------------------------------|---------|---------|
| 224 | putative transport protein MmpL9                 | 128     | 831     |
| 161 | hypothetical protein                             | 34      | 62      |
| 7   | Ribosomal protein S12 methylthiotransferase RimO | 5       | 57      |
| 204 | Ubiquinone biosynthesis O-methyltransferase      | 6       | 48      |
| 87  | hypothetical protein                             | 17      | 46      |
| 57  | Chaperone protein DnaK                           | 11      | 45      |
| 108 | hypothetical protein                             | 10      | 42      |
| 153 | hypothetical protein                             | 10      | 40      |
| 23  | hypothetical protein                             | 4       | 39      |
| 207 | Poly-beta-1,2C6-N-acetyl-D-glucosamine synthase  | 5       | 36      |

It seems to be more active in the hypoxic environment, especially considering the high expression of Ubiquinone.

![bin16](https://i.imgur.com/B4Ni7He.png)

Bin 16 belongs to the same clade as bin 49, so they share their closest neighbour.

### Bin 29

|    | bin29_gene                                                   | Oxic    | Hypoxic |
|----|--------------------------------------------------------------|---------|---------|
| 26 | hypothetical protein                                         | 59      | 32      |
| 46 | hypothetical protein                                         | 40      | 14      |
| 0  | hypothetical protein                                         | 33      | 8       |
| 45 | Serine/threonine-protein kinase PknB                         | 26      | 1       |
| 25 | hypothetical protein                                         | 3       | 26      |
| 30 | RNA polymerase principal sigma factor HrdA                   | 26      | 13      |
| 48 | hypothetical protein                                         | 22      | 10      |
| 23 | Glutamate-1-semialdehyde 2,2C1-aminomutase 1                 | 2       | 22      |
| 22 | Putative S-adenosyl-L-methionine-dependent methyltransferase | 21      | 8       |
| 11 | Outer membrane protein assembly factor BamD                  | 6       | 14      |

![bin29](https://i.imgur.com/bdZLvs8.png)

Closest neighbor: _Blastopirellula marina_

### Bin 45:

|    | bin45_gene                                       | Oxic    | Hypoxic |
|----|--------------------------------------------------|---------|---------|
| 9  | Alpha-keto acid-binding periplasmic protein TakP | 0       | 59      |
| 2  | A-type flagellin                                 | 0       | 48      |
| 53 | 60 kDa chaperonin                                | 44      | 40      |
| 47 | hypothetical protein                             | 0       | 37      |
| 43 | 3-hydroxylaminophenol mutase                     | 1       | 34      |
| 38 | hypothetical protein                             | 7       | 24      |
| 31 | hypothetical protein                             | 0       | 21      |
| 27 | Methylmalonyl-CoA carboxyltransferase 5S subunit | 2       | 20      |
| 32 | Poly(3-hydroxyalkanoate) polymerase subunit PhaE | 0       | 20      |
| 30 | Ammonia channel                                  | 0       | 18      |

Highly expressed in Hypoxic area, Thrash _et al._ had many overexpressed pumping proteins and bin 45 has a high expression of the Ammonia channel.

![bin45](https://i.imgur.com/zgjnCj8.png)

It's closes neighbours are two gammaproteobacteria, as predicted by CheckM and also present in metaQuast references.

One is of unclassified family; _Endoriftia persephone_ and the other _Allochromatium vinosum_. Their features sulfur oxidizing capabilites as well as hypoxic fitness.

### Bin 11:

|    | bin11_gene                               | Oxic    | Hypoxic |
|----|------------------------------------------|---------|---------|
| 7  | 60 kDa chaperonin 1                      | 10      | 14      |
| 2  | hypothetical protein                     | 3       | 12      |
| 3  | Creatinine amidohydrolase                | 10      | 10      |
| 6  | NADH-quinone oxidoreductase subunit N    | 0       | 10      |
| 0  | hypothetical protein                     | 0       | 9       |
| 5  | Elongation factor Tu                     | 8       | 7       |
| 1  | 60 kDa chaperonin 1                      | 0       | 7       |
| 4  | DNA-directed RNA polymerase subunit beta | 6       | 3       |
| 8  | hypothetical protein                     | 0       | 6       |

Bin 11 weren't very active in either of the samples.'

![bin11](https://i.imgur.com/ADfHPY5.png)

Once again a whole clade of bins. Closest phylogenetic ID belongs to _Blastopirellula marina_ , same as bin 11.

### Bin 54

|    | bin54_gene                                           | Oxic    | Hypoxic |
|----|------------------------------------------------------|---------|---------|
| 16 | F420H(2)-dependent quinone reductase                 | 50      | 224     |
| 3  | Phenylalanine--tRNA ligase beta subunit              | 13      | 101     |
| 15 | Chaperone protein DnaK                               | 43      | 8       |
| 46 | Elongation factor Tu                                 | 23      | 8       |
| 32 | DNA-directed RNA polymerase subunit beta'            | 14      | 23      |
| 48 | ATP-dependent Clp protease ATP-binding subunit ClpC1 | 21      | 4       |
| 30 | Elongation factor Tu                                 | 19      | 8       |
| 51 | 2-hydroxy-3-oxopropionate reductase                  | 2       | 19      |
| 33 | DNA-directed RNA polymerase subunit beta             | 17      | 0       |
| 35 | hypothetical protein                                 | 15      | 2       |

![bin 54](https://i.imgur.com/O9XDClV.png)
Taxonomic placement: _Acidimicrobium ferrooxidans_


### Bin 26

|    | bin26_gene                          | Oxic    | Hypoxic |
|----|-------------------------------------|---------|---------|
| 12 | 30S ribosomal protein S1            | 25      | 120     |
| 27 | putative L-asparaginase periplasmic | 97      | 83      |
| 30 | Fimbrial protein                    | 0       | 61      |
| 9  | 18 kDa heat shock protein           | 0       | 35      |
| 26 | Multidrug resistance protein MdtA   | 1       | 34      |
| 15 | hypothetical protein                | 0       | 32      |
| 1  | Alanine--tRNA ligase                | 0       | 29      |
| 33 | hypothetical protein                | 0       | 21      |
| 25 | hypothetical protein                | 0       | 19      |
| 21 | hypothetical protein                | 0       | 17      |

![bin26](https://i.imgur.com/CaAYhck.png)

The closest taxonomic ID belongs to _Rhodothermus marinus_ , a obligate aerobic bacteria. This is a bit strange, as it would not make sense for this bacteria to be less abundant in the Hypoxic environment. What I guess is possible is that the bins are split up so that the genes for oxic environments could be erroneously assigned to a separate bin. 

## Conclusion

There are clear differences between the oxic and hypoxic zone, and certain pathways such as sulfur oxidizing/reducing seems more common. I think that I was too strict in separating bins, as many bins are in clades of exclusively other bins they should probably be merged to allow for more comprehensive analysis of the expression levels, instead of being very fragmented like now.

In comparison with the article organism using sulfur and a high expression of ion pumps were found in my bins as well as theirs.

If I were to look where to improve I think I would look into some of the options in CheckM to merge or modify bins as well as map the bins to the DNA samples to see where which organism are more abundant, this would be an easy way to gain a lot of biological information.