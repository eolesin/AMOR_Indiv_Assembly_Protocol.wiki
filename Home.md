Welcome to the AMOR_Indiv_Assembly_Protocol wiki! 

# **ISME18:** _Interpretation of microbial food webs from metagenomic data in deep-sea hydrothermal vents across the Arctic Mid-Ocean Ridge_
## [pdf of poster](https://github.com/eolesin/AMOR_Indiv_Assembly_Protocol/blob/f8c015fbef5bed0284c01cd139cbe9a3db6ddd75/Poster_EmilyDenny_ISME2022_vsFINAL.pdf) 

## **Methods**
![](https://github.com/eolesin/AMOR_Indiv_Assembly_Protocol/blob/fde58b8830b3f584f7b7c4b2774b165475138463/Methods_metagenome1.drawio.png)

1. **Sampling** was accomplished over the course of numerous research expeditions to the Arctic Mid-Ocean Ridge by members of the Centre for Deep Sea Research between 2007-2019.
2. **DNA extraction** was performed using the [DNEasy Powersoil DNA extraction and isolation kit](http://www.stresblackfungi.org/images/Protocols/qiagen_dneasypowersoil_pro.pdf). 
3. **Bioinformatic analysis** consisted of the following steps, details of which can be found to the right side bar of this wiki:
* QC analysis and filtration
* 16s rRNA read detection, extraction, taxonomic affiliation and counting (using PhyloFlash)
* Metagenome contiguous sequence assembly (Megahit)
* Read mapping to contigs (bowtie2)
* Gene detection/annotation within contigs and counting (Prodigal, anvio scripts)
* Metagenome-assembled genome binning, completeness/contamination checking (multiple algorithms + dasTool, checkM)
* Dereplication of genomes (dRep)
* Read mapping to non-redundant MAGs (bowtie2)



## **Supporting Figures**

![](https://github.com/eolesin/AMOR_Indiv_Assembly_Protocol/blob/ceb9798ca92b7eceff7574fe95de0a6ae6994e92/PCA_turned1.png)


Supp. Figure 1. **A)** PCA of 16s rRNA reads extracted from metagenomes of chimney and biosyringe samples. Data source is the same table used for sample percent composition figure on the poster. Components are counts from all individiual NTUs per sample in this plot. Data was additive logratio transformed before principle component analysis was performed.** B) **PCA of Metagenome assembled-genomes (MAGs). Data source is coverages of MAGs, additive logratio transformed.

![](https://github.com/eolesin/AMOR_Indiv_Assembly_Protocol/blob/3f84331bf6ea2fda44fe8c0da5c50bbd96bbf01f/FuncGrp16S_LogRatio.png)
Supp. Figure 2. Additive logratios of 16S rRNA reads collapsed by functional group of NTUs as predicted by taxonomic assignment. This visualization demonstrates beta diversity of functional groups between samples regardless of the presence of other taxa in the sample due to compositional nature of sequence data.


![](https://github.com/eolesin/AMOR_Indiv_Assembly_Protocol/blob/324bfb83bf1ba3ea1fa14be8a91ec9a08f295553/Venn1.png)
Supp. Figure 3. Venn diagram of the overlap of presence of metagenome assembled genomes (MAGs) between hydrothermal vents along the Arctic Mid-Ocean Ridge (AMOR). Presence of a MAG was determined using an arbitrary genome coverage cutoff value of 0.25 after testing of several more arbitrarily-chosen cutoffs (10,1,0.25,0.1,0.001).

![](https://github.com/eolesin/AMOR_Indiv_Assembly_Protocol/blob/56eb843634904334113c05d2301949dacdc9ce49/MethylococcalesRot.png)
Supp. Figure 4. Seven MAGs belonging to the aerobic methane oxidizer lineage _Methylococcales_ represent the lineage with the most genomes out of the 28 genomes deemed present among all 5 AMOR vent sites. Additive log ratios of these MAG coverages are visualized to demonstrate beta diversity of these 7 MAGs.