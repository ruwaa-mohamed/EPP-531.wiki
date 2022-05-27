1. Working Directory 
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/cacao
```

2. Loading Packages
```
spack load samtools@1.9%gcc@8.4.1
```

3. Indexing BAM files
```
cd 4_bwa/
samtools index SRR7774164_read_groups.bam
cd ..
```

4. Remove Duplicates and Sort
```
/pickett_centaur/software/gatk-4.2.6.1/gatk MarkDuplicatesSpark \
        -I 4_bwa/SRR7774164_read_groups.bam \
        -M 4_bwa/SRR7774164_metrics_dup.txt \
        -O 4_bwa/SRR7774164_sorted_dup_reads.bam
```

5. Alignment Metrices Using Picard
```
```