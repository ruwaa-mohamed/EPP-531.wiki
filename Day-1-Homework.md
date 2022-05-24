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
fastqc -t 4 -o ../fastqc_reports *.fastq
```