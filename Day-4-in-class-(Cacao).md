1. Working Directory 
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/cacao
```

2. Loading Packages
```
spack load samtools@1.9%gcc@8.4.1
spack load /3gzrtef
```

3. Extracting SNPs and Indels
```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -V 5_vc/SRR7774164_Variant_raw.vcf \
        -select-type SNP \
        -O 5_vc/SRR7774164_SNP_raw.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -V 5_vc/SRR7774164_Variant_raw.vcf \
        -select-type INDEL \
        -O 5_vc/SRR7774164_Indel_raw.vcf

grep -v "^#" 5_vc/SRR7774164_SNP_raw.vcf | wc -l 
grep -v "^#" 5_vc/SRR7774164_Indel_raw.vcf | wc -l 
```

4. Filtering Variants (SNPs and Indels)
```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -V 5_vc/SRR7774164_SNP_raw.vcf \
        -O 5_vc/SRR7774164_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -V 5_vc/SRR7774164_Indel_raw.vcf \
        -O 5_vc/SRR7774164_Indel_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

5. Removing filtered variants
```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V 5_vc/SRR7774164_SNP_filtered.vcf \
        -O 5_vc/SRR7774164_BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V 5_vc/SRR7774164_Indel_filtered.vcf \
        -O 5_vc/SRR7774164_BR_Indel_filtered.vcf

grep -v "^#" 5_vc/SRR7774164_BR_SNP_filtered.vcf | wc -l 
grep -v "^#" 5_vc/SRR7774164_BR_Indel_filtered.vcf | wc -l 
```

6. Base Recalibration
```
/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -I 4_bwa/SRR7774164_sorted_dup_reads.bam \
        --known-sites 5_vc/SRR7774164_BR_SNP_filtered.vcf \
        --known-sites 5_vc/SRR7774164_BR_Indel_filtered.vcf \
        -O 5_vc/SRR7774164_Recalibration_data.table
```

7. Apply Base Recalibration
```
/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -I 4_bwa/SRR7774164_sorted_dup_reads.bam \
        -bqsr 5_vc/SRR7774164_Recalibration_data.table \
        -O 5_vc/SRR7774164_BR_reads.bam 
```

8. Variant Calling after BR
```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -I 4_bwa/SRR7774164_sorted_dup_reads.bam \
        -O 5_vc/SRR7774164_BR_Variant_raw.g.vcf \
        -ERC GVCF
```