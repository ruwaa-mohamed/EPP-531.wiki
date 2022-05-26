### In class part (Theobroma cacao)
1. Create a new repo
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/
mkdir rmohame2 && cd rmohame2
mkdir cacao && cd cacao
```

2. Create a soft link to my sample data 
```
# ln -s ../../../raw_data/Theobroma_cacao/SRR7774164*
ln -s ../../../raw_data/Theobroma_cacao/SRR7774164_1_subset.fastq
ln -s ../../../raw_data/Theobroma_cacao/SRR7774164_2_subset.fastq

```

3. pull `fastqc`
```
spack load fastqc
```

4. Raw data QC
```
fastqc -t 6 -o ../../fastqc_reports SRR7774164_*_subset.fastq
```

5. Skewer for QC
```
/pickett_centaur/software/skewer/skewer -t 6 -l 50 -Q 20 SRR7774164_1_subset.fastq SRR7774164_2_subset.fastq -o SRR7774164 >& SRR7774164.trim.output
```

6. Trimmed data QC
```
fastqc -t 6 -o ../../fastqc_trimmed_data/ SRR7774164-trimmed-pair*.fastq
```

7. MultiQC (All samples from all participants)
```
# spack load py-multiqc
# multiqc ../../fastqc_reports/
# multiqc ../../fastqc_trimmed_data/
```