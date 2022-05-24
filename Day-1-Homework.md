Welcome to the EPP-531 Day 1 Homework Wiki!

1. Create a new repo
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/
mkdir rmohame2-hw && cd rmohame2-hw
```

2. Create a soft link to my data 
```
ln -s ../../raw_data/Solenopsis_invicta/SRR6922276*.fastq .
```

3. pull `fastqc`
```
spack load fastqc
```

4. perform QC
```
fastqc -t 6 -o ../fastqc_reports SRR7774164_*_subset.fastq
```

5. Skewer
```
/pickett_centaur/software/skewer/skewer -t 6 -l 50 -Q 20 SRR7774164_1_subset.fastq SRR7774164_2_subset.fastq -o SRR7774164 >& SRR7774164.trim.output
```

6. QC2
```
fastqc -t 6 -o ../fastqc_trimmed_data/ SRR7774164-trimmed-pair*.fastq
```