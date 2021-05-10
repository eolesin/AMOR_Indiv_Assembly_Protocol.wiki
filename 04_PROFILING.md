### 1. Create nice deflines and build the contigs database for both the 2019 and 2020 samples:

```
for SET in `cat /export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/AMOR_2019`; \
    do anvi-script-reformat-fasta $SET/$SET.final.contigs.fa -l 2500 \
    --simplify-names -o $SET/$SET.fa; anvi-gen-contigs-database \
    --num-threads 40 -f $SET/$SET.fa -o $SET/$SET.contigs.db; \
done
```

### 2. Run HMMs and COG database on each
```
# HMMs
for SET in `cat AMOR_2020_Good`; \
    do anvi-run-hmms --num-threads 40 \
    -c 03_INDIV_ASSEMBLY/$SET/$SET.contigs.db; 
done

# COGs
# Run against NCBI COG database
for file in contigsdbs; \
    do anvi-run-ncbi-cogs --num-threads 16 -c $file ; 
done
```