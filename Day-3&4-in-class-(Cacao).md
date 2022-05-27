1. Working Directory 
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/cacao
```

2. Loading Packages
```
spack load samtools@1.9%gcc@8.4.1
spack load /3gzrtef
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
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar CollectAlignmentSummaryMetrics \
        R=genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        INPUT=4_bwa/SRR7774164_sorted_dup_reads.bam \
        OUTPUT=4_bwa/SRR7774164_Alignment_metrics.txt
```

6. More Genome Indexing :"D
```
/pickett_centaur/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R genome/Theobroma_cacao_criollo_chr.v2.0.fna

samtools faidx genome/Theobroma_cacao_criollo_chr.v2.0.fna ## [E::fai_build3_core] Failed to open FASTA index genome/Theobroma_cacao_criollo_chr.v2.0.fna.fai : Permission denied
```

7. Variant Calling
```
mkdir 5_vc
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R genome/Theobroma_cacao_criollo_chr.v2.0.fna \
        -I 4_bwa/SRR7774164_sorted_dup_reads.bam \
        -O 5_vc/SRR7774164_Variant_raw.vcf
```

8. Extracting SNPs and Indels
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
```