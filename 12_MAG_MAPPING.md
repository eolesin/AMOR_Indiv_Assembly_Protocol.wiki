Mapping MAGS back to the read data

1. Import to anvio 
```
# concatenate all the contigs from all the "winning" MAGS from dRep:
cat dereplicated_genomes/*fa > NON-REDUNDANT-MAGS.fa

# Runar did not have good deflines tisk tisk, which Anvio complains about. Argh!
sed -i 's/-/_/g' NON-REDUNDANT-MAGS.fa
sed -i 's/(/_/g' NON-REDUNDANT-MAGS.fa
sed -i 's/)/_/g' NON-REDUNDANT-MAGS.fa


# Then we import the file to anvio to make it a contig.db
anvi-gen-contigs-database -f NON-REDUNDANT-MAGS.fa -o NON-REDUNDANT-MAGs-CONTIGS.db
```