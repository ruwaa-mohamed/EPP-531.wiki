## Welcome to the EPP-531 Day 1 In-class Wiki!

### In class part (Theobroma_cacao)
1. Create a new repo
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/
mkdir rmohame2 && cd rmohame2
```

2. Create a soft link to my sample data 
```
ln -s ../../raw_data/Theobroma_cacao/
```

3. pull `fastqc` and `multiqc`
```
spack load fastqc
spack load py-multiqc
```

4. Raw data QC
```
fastqc -t 6 -o ../fastqc_reports SRR7774164_*_subset.fastq
```

5. Skewer for QC
```
/pickett_centaur/software/skewer/skewer -t 6 -l 50 -Q 20 SRR7774164_1_subset.fastq SRR7774164_2_subset.fastq -o SRR7774164 >& SRR7774164.trim.output
```

6. Trimmed data QC
```
fastqc -t 6 -o ../fastqc_trimmed_data/ SRR7774164-trimmed-pair*.fastq
```

7. MultiQC

### Homework Part (Solenopsis_invicta)
1. working directory
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2
```

2. Create a soft link to my sample data 
```
ln -s ../../raw_data/Solenopsis_invicta/SRR6922276*.fastq .
```

3. pull `fastqc`
```
spack load fastqc
```

4. Raw data QC
```
mkdir qc_reports
fastqc -t 6 -o qc_reports/ SRR6922276_1.fastq
```

5. Skewer for QC
```
/pickett_centaur/software/skewer/skewer -t 6 -l 50 -Q 20 SRR6922276_1.fastq -o SRR6922276 >& SRR6922276.trim.output
```

6. Trimmed data QC
```
fastqc -t 6 -o qc_reports/ SRR6922276-trimmed.fastq
```

7. MultiQC
```
cd qc_reports/
multiqc .
```