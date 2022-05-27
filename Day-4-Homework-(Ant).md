1. Working Directory
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/ant/
```

2. Loading Packages
```
spack load samtools@1.9%gcc@8.4.1
spack load /3gzrtef
```

3. Indexing BAM files
```
cd 4_bwa/
samtools index SRR6922276_read_groups.bam
cd ..
```

4. Remove Duplicates and Sort
```
/pickett_centaur/software/gatk-4.2.6.1/gatk MarkDuplicatesSpark \
        -I 4_bwa/SRR6922276_read_groups.bam \
        -M 4_bwa/SRR6922276_metrics_dup.txt \
        -O 4_bwa/SRR6922276_sorted_dup_reads.bam
```

5. Alignment Metrices Using Picard
```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar CollectAlignmentSummaryMetrics \
        R=genome/UNIL_Sinv_3.0.fasta \
        INPUT=4_bwa/SRR6922276_sorted_dup_reads.bam \
        OUTPUT=4_bwa/SRR6922276_Alignment_metrics.txt
```

6. More Genome Indexing
```
/pickett_centaur/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R genome/UNIL_Sinv_3.0.fasta
samtools faidx genome/UNIL_Sinv_3.0.fasta
```

7. Variant Calling
```
mkdir 5_vc
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R genome/UNIL_Sinv_3.0.fasta \
        -I 4_bwa/SRR6922276_sorted_dup_reads.bam \
        -O 5_vc/SRR6922276_Variant_raw.vcf

grep -v "^##" 5_vc/SRR6922276_Variant_raw.vcf | wc -l 
# 120
```

8. Extracting SNPs and Indels
```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R genome/UNIL_Sinv_3.0.fasta \
        -V 5_vc/SRR6922276_Variant_raw.vcf \
        -select-type SNP \
        -O 5_vc/SRR6922276_SNP_raw.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R genome/UNIL_Sinv_3.0.fasta \
        -V 5_vc/SRR6922276_Variant_raw.vcf \
        -select-type INDEL \
        -O 5_vc/SRR6922276_Indel_raw.vcf

grep -v "^##" 5_vc/SRR6922276_SNP_raw.vcf | wc -l 
# 106

grep -v "^##" 5_vc/SRR6922276_Indel_raw.vcf | wc -l 
# 15
```

9. Filtering Variants (SNPs and Indels)
```
```