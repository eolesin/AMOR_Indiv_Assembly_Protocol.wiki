Switched back over to kjempefuru for this purpose. Creating a table of gene coverages from each sample assembly to itself. 
The idea here is to get the coverages from each sample for genes and later match up these gene calls based on the KO number annotated for each. This will require pandas dataframe joining.


# 1. Create a collection that encompasses all of your contigs to add to your profile
This will make one synthetic "bin".
```
for i in `cat AMOR_2020_Good`; do anvi-script-add-default-collection \
-c 03_INDIV_ASSEMBLY/${i}/${i}.prefixed.contigs.db \
-p 04_INDIV_PROFILES/06_PROFILES/${i}/${i}_to_${i}/PROFILE.db \
 -C ALL_CONTIGS -b ALL_CONTIGS; done
```

# 2. Export gene coverage values from each of the 47 assemblies.
```
for i in `cat AMOR_2020_Good`; do anvi-summarize \
-c 03_INDIV_ASSEMBLY/${i}/${i}.prefixed.contigs.db \
-p 04_INDIV_PROFILES/06_PROFILES/${i}/${i}_to_${i}/PROFILE.db \
-C ALL_CONTIGS -o 10_GENE_TABLES/${i} --init-gene-coverages \
--report-aa-seqs-for-gene-calls; done

```
# 3. Collect relevant output tables. 
```
# Gene coverages w. unique gene call number:
/export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/10_GENE_TABLES/${sample}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_coverages.txt

# Gene calls w. unique gene call number found at:
/export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/10_GENE_TABLES/${sample}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_calls.txt

# header like so:
gene_callers_id	contig	start	stop	direction	KEGG_Class	KEGG_Class (ACCESSION)	KOfam	KOfam (ACCESSION)	KEGG_ModuleKEGG_Module (ACCESSION)	Pfam	Pfam (ACCESSION)	dna_sequence	aa_sequence


```
# 4. Edit and combine the tables to only consist of columns you want to process.
```

# COVERAGE TABLE
# Remove the header from all coverage files.
for i in `cat AMOR_2020_Good`; do tail -n +2 ${i}_gene_coverages.txt > ${i}_gene_coveragenew.txt; done

# add sample names as a column
for i in `cat AMOR_2020_Good`; do  words=$(wc -l < ${i}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_calls.txt); 
yes ${i} | head -n ${words} > ${i}_out.txt; 
paste ${i}_out.txt ${i}_gene_coveragenew.txt > ${i}_gene_covint.txt ; 
done

######################
# GENE CALLS TABLE
# fill in blanks with "NaN". This will hopefully prevent sliding around of columns later.
for i in `cat AMOR_2020_Good`;
awk 'BEGIN { FS = OFS = "\t" } { for(i=1; i<=NF; i++) if($i ~ /^ *$/) $i = "NaN" }1' ${i}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_calls.txt > ${i}_full.txt;
done

# Make a separate file that includes just the header as header.txt

# Remove the header from all gene_calls.txt files.
for i in `cat AMOR_2020_Good`; do tail -n +2 ${i}_gene_calls.txt > ${i}_gene_int.txt; done

# Combine coverage and gene tables for each sample
# include only columns we care about.
for i in `cat AMOR_2020_Good`; 
do 
awk 'BEGIN { FS = OFS = "\t" } {print $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13}' \
 ${i}_gene_int.txt > ${i}_gene_int_squash.txt;  
paste ${i}_gene_covint.txt ${i}_gene_int_squash.txt > ${i}_everything.txt; 
done

# Concat all the gene tables
cat *_everything.txt > everything_nohead.txt

# Handle the header
awk 'BEGIN { FS = OFS = "\t" } {print $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13}' header.txt > squash_header.txt
paste cov_header.txt squash_header.txt > final_header.txt

# Add the final header back on.
cat final_header.txt everything_nohead.txt > all_final.txt

# Add unique identifier at the front of each line.
awk 'BEGIN { FS = OFS = "\t" } {
if(NR==1)
{
print "UNIQID", $s;
}
else
{
print "UNIQ"NR, $s;
}}' all_final.txt > all_final_w_ID.txt

# Print the totals of coverages from each sample
tail all_final.txt -n+2 | awk -F '\t' '{a[$1]+= $3} END{for (i in a) print i, a[i]}' > coverage_totals.txt


# Make a table that just represents knowns

awk -v OFS="\t" '$1=$1' coverage_totals_justknown.txt > coverage_totals_justknown2.txt # replace annoying space separators with tabs.
sort coverage_totals_justknown.txt | join  - coverage_totals.txt | uniq > cov_all_test # sort and join with totals table.


# Make a file that will become a new column containing the total coverage per sample in each line of the 
# main gene info file. Håkon helped figure this out.
cut -f2 all_final_w_ID.txt > outtest.txt
while read a b; do sed "s/$a/$b/" outtest.txt > outnew.tmp; echo $a; mv outnew.tmp outtest.txt; done < coverage_totals.txt
sed 's/SampleName/coverage_total/g' outtest.txt > outtest2.txt


# from there we can paste this into the main file.

paste all_final_w_ID.txt outtest2.txt > final_w_totals.txt
cut -f1,2, 
awk -F '\t' '(NR>1) {$10 = ($3/$9); print}' final_for_R.txt > final_for_R2.txt





```
Edit the table to exclude unknowns and evaluate a decent cutoff for % abundance to include 
```
awk '{if ($5 !="NaN" || $6 !="NaN" || $7 !="NaN" || $8 !="NaN") print $0}' \
 final_for_R2_sorted.txt > for_R_justknown.txt
```
### Trash bin
I tried many different things to get this table into a format that didn't 
mess around with the column structure. I learned a lot about formatting...
```
#####################################################################################################################
TRASH CODE!!!!!!!!!

# Keep just the columns that are useful to us right now. Doesn't include AA or NA seqs.
# Remove the header from all gene_calls.txt files.
for i in `cat AMOR_2020_Good`; do tail -n +2 /export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/10_GENE_TABLES/${i}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_coverages.txt > ${i}_gene_coveragenew.txt; 



awk 'BEGIN { FS = OFS = "\t" } {print $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13}' all_gene_int.txt > all_gene_int_squash.txt; 

# Remove the header from coverage files.
for i in `cat AMOR_w_IronMats_Good`; do tail -n +2 /export/dahlefs/work/Metagenomes_chimneys_2020_workfolder/10_GENE_TABLES/${i}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_coverages.txt > ${i}_gene_coveragenew.txt; done


# Combine gene_int.txt, and coverage files.
paste all_genes_coverages.nohead.txt all_gene_int_squash.txt > all_all.txt


# add sample names as a column
for i in `cat AMOR_2020_Good`; do  words=$(wc -l < ${i}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_calls.txt); 
yes ${i} | head -n ${words} > ${i}_out.txt; 
paste ${i}_out.txt ${i}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_calls.txt > ${i}_gene_calls.txt ; 
done

# Make a separate file that includes just the header as header.txt
# Remove the header from all gene_calls.txt files.
for i in `cat AMOR_2020_Good`; do tail -n +2 ${i}_gene_calls.txt > ${i}_gene_int.txt; done

# Combine the gene tables vertically.
cat *int.txt > all_genes.txt

# Fill in blank entries with "NaN"
awk 'BEGIN { FS = OFS = "\t" } { for(i=1; i<=NF; i++) if($i ~ /^ *$/) $i = "NaN" } \
1' all_genes.txt > all_full.txt

# Combine coverage table with gene table.

# short version of header
awk '{print $1, $2, $3, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16 }' header.txt > squash_header.txt



# Add on the header at top of concatenated file.
cat header.txt all_genes.txt > all_geneshead.txt

# Fill blank fields with "NaN"
for j in `cat AMOR_2020_Good`; 
do awk 'BEGIN { FS = OFS = "\t" } { for(i=1; i<=NF; i++) if($i ~ /^ *$/) $i = "NaN" }; \
1' ${j}_short.txt > ${j}_full.txt; 
done

# take headers off the tables.
for i in `cat AMOR_2020_Good`; do tail -n +2 ${i}_full.txt > ${i}_forcat_full.txt; done

# vertically combine the tables
cat *_forcat_full.txt > all_full.txt

# Integrate coverage info
paste all_full.txt all_gene_coverages.txt > all_all.txt

# Collect total of coverages (column 12) for each sample (column 1)
awk -F '\t' '{a[$1]+= $12} END{for (i in a) print i, a[i]}' squash_full.txt | sort -k 1,1 > coverage_totals.txt


# More trash
# replace the header with SampleName instead of the name of the individual sample
for i in `cat AMOR_2020_Good`; 
do sed '/'"${i}"'/{s//SampleName/;:p;n;bp}' ${i}_gene_calls.txt >> ${i}_short.txt; 
done

# Join all the tables into one large table
awk '
    FNR==1 && NR!=1 { while (/^<header>/) getline; }
    1 {print}
' *full.txt >all_genes.txt
#####################################################################
# 5. Similar process for coverage files

# put samplename as first column
for i in `cat AMOR_2020_Good`; do awk '{print FILENAME (NF?" ":"") $0}' \
${i}/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_coverages.txt > ${i}_gene_coveragenew.txt ; done

# get rid of filepath
for i in `cat AMOR_2020_Good`;  do sed -i 's#/bin_by_bin/ALL_CONTIGS/ALL_CONTIGS-gene_coverages.txt##g' \
${i}_gene_coveragenew.txt ;  done

# replace the header with column names
for i in `cat AMOR_2020_Good`; do sed -i '1s/.*/SampleName gene_callers_id coverage/'\
 ${i}_coverage_short.txt; done

# 6. Merge the gene annotation and coverage info
paste all_gene.txt all_gene_coverages.txt > all_all.txt
```