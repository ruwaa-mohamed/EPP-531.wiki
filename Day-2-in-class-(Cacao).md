1. Working Directory
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/cacao
```

2. Create a soft link to the genome and genome index files
```
mkdir genome && cd genome 
ln -s ../../../../reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna* .
cd ..
```

3. load BWA and Samtools
```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
```

4. Align processed sample reads to the genome (BWA)
```
mkdir 4_bwa
bwa mem -t 6 \
genome/Theobroma_cacao_criollo_chr.v2.0.fna \
3_trimmed/SRR7774164-trimmed-pair1.fastq \
3_trimmed/SRR7774164-trimmed-pair2.fastq \
| samtools view -bSh \
| samtools sort  \
-@ 6 \
-o 4_bwa/SRR7774164_sorted.bam
```

5. samtools flagstat
```
samtools flagstat 4_bwa/SRR7774164_sorted.bam > 4_bwa/SRR7774164_sorted.stats
```

6. Adding Read groups
```
spack load /3gzrtef
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
                AddOrReplaceReadGroups \
                I=4_bwa/SRR7774164_sorted.bam \
                O=4_bwa/SRR7774164_read_groups.bam \
                RGSM=SRR7774164 \
                RGLB=SRR7774164 \
                RGPL=illumina \
                RGPU=@SRR7774164.1
```