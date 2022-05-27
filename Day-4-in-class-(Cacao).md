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
```

4. Filtering Variants (SNPs and Indels)
```
```

5. Removing filtered variants
```
```

6. Base Recalibration
```
```

7. Apply Base Recalibration
```
```

8. Variant Calling
```
```