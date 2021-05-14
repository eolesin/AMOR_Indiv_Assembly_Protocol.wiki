PhyloFlash is a method to identify and assemble full-length SSU sequences from reads.
Please see the sub-coassemblies protocol for details on that

### 1. Kraken2 profiling of contigs 
```
kraken2 merged.contigs.fa --db standardKraken2 --threads 40 > merged.contigs.kraken2.output
```
### 2. Kraken2 profiling of reads