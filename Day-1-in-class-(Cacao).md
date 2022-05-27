### In class part (Theobroma cacao)
1. Create a new repo
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/
mkdir -p rmohame2/cacao && cd rmohame2/cacao
```

2. Create a soft link to my sample data 
```
mkdir 1_raw && cd 1_raw
ln -s ../../../../raw_data/Theobroma_cacao/SRR7774164_1_subset.fastq .
ln -s ../../../../raw_data/Theobroma_cacao/SRR7774164_2_subset.fastq .
cd ..
```

3. pull `fastqc` and `multiqc`
```
spack load fastqc
spack load py-multiqc
```

4. Raw data QC
```
mkdir 2_qc
fastqc -t 6 -o 2_qc 1_raw/SRR7774164_*_subset.fastq
## fastqc -t 6 -o ../../fastqc_reports 1_raw/SRR7774164_*_subset.fastq
```

5. Skewer for QC
```
mkdir 3_trimmed
/pickett_centaur/software/skewer/skewer -t 6 -l 50 -Q 20 1_raw/SRR7774164_1_subset.fastq 1_raw/SRR7774164_2_subset.fastq -o 3_trimmed/SRR7774164 >& 3_trimmed/SRR7774164.trim.output
```

6. Trimmed data QC
```
fastqc -t 6 -o 2_qc 3_trimmed/SRR7774164-trimmed-pair*.fastq
##fastqc -t 6 -o ../../fastqc_trimmed_data/ SRR7774164-trimmed-pair*.fastq
```

7. MultiQC (All samples from all participants)
```
multiqc -o 2_qc/ 2_qc/.
# multiqc ../../fastqc_reports/
# multiqc ../../fastqc_trimmed_data/
```