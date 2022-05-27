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

### 7. Variant Calling
```
mkdir 5_vc
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R genome/UNIL_Sinv_3.0.fasta \
        -I 4_bwa/SRR6922276_read_groups.bam \
        -O 5_vc/SRR6922276_Variant_raw.vcf

grep -v "^#" 5_vc/SRR6922276_Variant_raw.vcf | wc -l 
# 22686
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

grep -v "^#" 5_vc/SRR6922276_SNP_raw.vcf | wc -l 
# 19584

grep -v "^#" 5_vc/SRR6922276_Indel_raw.vcf | wc -l 
# 3074
```

9. Filtering Variants (SNPs and Indels)
```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R genome/UNIL_Sinv_3.0.fasta \
        -V 5_vc/SRR6922276_SNP_raw.vcf \
        -O 5_vc/SRR6922276_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R genome/UNIL_Sinv_3.0.fasta \
        -V 5_vc/SRR6922276_Indel_raw.vcf \
        -O 5_vc/SRR6922276_Indel_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

10. Removing filtered variants 
```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V 5_vc/SRR6922276_SNP_filtered.vcf \
        -O 5_vc/SRR6922276_BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V 5_vc/SRR6922276_Indel_filtered.vcf \
        -O 5_vc/SRR6922276_BR_Indel_filtered.vcf

grep -v "^#" 5_vc/SRR6922276_BR_SNP_filtered.vcf | wc -l 
grep -v "^#" 5_vc/SRR6922276_BR_Indel_filtered.vcf | wc -l 
```

### 11. Base Recalibration
```
/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \
        -R genome/UNIL_Sinv_3.0.fasta \
        -I 4_bwa/SRR6922276_read_groups.bam \
        --known-sites 5_vc/SRR6922276_BR_SNP_filtered.vcf \
        --known-sites 5_vc/SRR6922276_BR_Indel_filtered.vcf \
        -O 5_vc/SRR6922276_Recalibration_data.table
```

12. Apply Base Recalibration
```
/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \
        -R genome/UNIL_Sinv_3.0.fasta \
        -I 4_bwa/SRR6922276_read_groups.bam \
        -bqsr 5_vc/SRR6922276_Recalibration_data.table \
        -O 5_vc/SRR6922276_BR_reads.bam 
```

13. Seconds VC
```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R genome/UNIL_Sinv_3.0.fasta \
        -I 5_vc/SRR6922276_BR_reads.bam \
        -O 5_vc/SRR6922276_BR_Variant_raw.g.vcf \
        -ERC GVCF
```