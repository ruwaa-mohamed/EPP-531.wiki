1. working directory
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2
mkdir ant && cd ant
```

2. Create a soft link to my sample data 
```
mkdir 1_raw && cd 1_raw
ln -s ../../../../raw_data/Solenopsis_invicta/SRR6922276*.fastq .
cd ..
```

3. pull `fastqc` and `multiqc`
```
spack load fastqc
spack load py-multiqc
```

### 4. Raw data QC
```
mkdir 2_qc
fastqc -t 6 -o 2_qc/ 1_raw/SRR6922276_1.fastq
```

### 5. Filtering by Skewer 
```
mkdir 3_trimmed
/pickett_centaur/software/skewer/skewer -t 6 -l 50 -Q 20 1_raw/SRR6922276_1.fastq -o 3_trimmed/SRR6922276 >& 3_trimmed/SRR6922276.trim.output
```

### 6. Trimmed data QC
```
fastqc -t 6 -o 2_qc/ 3_trimmed/SRR6922276-trimmed.fastq
```

7. Copy to shared 
```
cp 2_qc/*fastqc* /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc/
```

8. MultiQC
```
cd 2_qc/
multiqc .
cd ..
```

9. Copy to local 
```
scp -r rmohame2@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/ant/2_qc/multiqc* .
```