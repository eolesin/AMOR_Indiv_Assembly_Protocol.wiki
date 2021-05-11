### 1. Create nice deflines and build the contigs databases for both the 2019 and 2020 samples.
I decided to go back and reformat the contigs so that each contig had a prefix indicating which
sample it belonged to. The reasoning for this is that we might be able to have a central Anvio profile
which includes contigs from all samples. 

One issue I saw was that using a cutoff threshold of 2500 was eliminating 70% of the contigs in the sample.
I made a concatenated contigs file that includes all of the samples we want to use in this study. 
```
for SET in `cat /export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/AMOR_2019`; \
    do anvi-script-reformat-fasta $SET/$SET.final.contigs.fa -l 2500 \
    --simplify-names -o $SET/$SET.fa; anvi-gen-contigs-database \
    --num-threads 40 -f $SET/$SET.fa -o $SET/$SET.contigs.db; \
done


# Concatenate the contig files using the prefixed contig files in each sample subdirectory.
find -type f -name '*prefixed.fa' -exec cat {} + > merged.contigs.fa

anvi-script-reformat-fasta -l 2500 merged.contigs.fa -o merged.contigs2500.fa



```