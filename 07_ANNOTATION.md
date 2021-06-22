### Run HMMs on for single-copy core genes for each sample contig set.
```
for i in `cat AMOR_2020_Good`; do anvi-run-hmms -c 03_INDIV_ASSEMBLY/${i}/${i}.prefixed.contigs.db -T 50; done
```

### Run CAT on contig sets to get taxonomic assignments of contigs
```
CAT contigs -c 12ROV10-HD34A/12ROV10-HD34A.prefixed.fa -d /export/dahlefs/work/Databases/CAT_prepare_20210107/2021-01-07_CAT_database/ -t /export/dahlefs/work/Databases/CAT_prepare_20210107/2021-01-07_taxonomy/ -n 16 -o 12ROV10-HD34A_CATout
```
### Gene annotation (on kjempefuru)

```
cd 03_INDIV_ASSEMBLY/
for SET in `cat /export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/AMOR_2020_Good`; \
    do anvi-get-sequences-for-gene-calls -c $SET/$SET.prefixed.contigs.db \
    --get-aa-sequences \ 
    -o $SET/$SET.prefixed.aminoacidseqs.fa; \
done

# using Pfams
cd ..
for i in `cat AMOR_2020_Good`; 
do anvi-run-pfams -c 03_INDIV_ASSEMBLY/${i}/${i}.prefixed.contigs.db \
--pfam-data-dir /export/dahlefs/work/Databases/2021-06-15_Pfams-DB/ -T 60; 
done

# run kegg - kofams using the dev version of Anvi'o from Achim's anvio-dev conda env.

for SET in `cat /export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/AMOR_2020_Good`; 
    do anvi-run-kegg-kofams -c 03_INDIV_ASSEMBLY/$SET/$SET.prefixed.contigs.db \
    --kegg-data-dir /export/dahlefs/work/Databases/2021-04-22_KOFAM-DB -T 40 \
    >> /export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/06_ANNOTATION/2021-05-26_anvi-run-kegg-kofams.log;
done

# Estimate metabolism 

```