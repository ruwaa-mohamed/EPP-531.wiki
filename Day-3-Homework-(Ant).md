1. Working directory
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/ant
```

2. Load packages
```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
spack load /3gzrtef
```

3. Soft link to genome index files 
```
mkdir genome && cd genome 
## ln -s ../../../../reference_genome/Solenopsis_invicta/* .
ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome/* .
cd ..
```

### 4. Mapping to genome 
```
mkdir 4_bwa
bwa mem -t 6 \
genome/UNIL_Sinv_3.0.fasta \
3_trimmed/SRR6922276-trimmed.fastq \
| samtools view -bSh \
| samtools sort  \
-@ 6 \
-o 4_bwa/SRR6922276_sorted.bam
```

5. samtools flagstat
```
samtools flagstat 4_bwa/SRR6922276_sorted.bam > 4_bwa/SRR6922276_sorted.stats
```

6. Adding Read groups
```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
                AddOrReplaceReadGroups \
                I=4_bwa/SRR6922276_sorted.bam \
                O=4_bwa/SRR6922276_read_groups.bam \
                RGSM=SRR6922276 \
                RGLB=SRR6922276 \
                RGPL=illumina \
                RGPU=@SRR6922276.1
```

### 7. Bonus Challenge: Write a for loop that loops over the Solepnopsis read files and prints the name of the file, then the first line of each file. Put in your wiki.
```
## soft-linking all raw samples 
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/ant/1_raw
ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR*.fastq .
cd ..

for file in $(ls 1_raw/*.fastq)
do
    echo $(basename $file | sed 's/_1.fastq//')
    echo $(head -1 $file)
done 
```

To run the whole pipeline so far for all samples.
*(I didn't run this code but theoretically it should work :"D)*
```
## loop over the samples for trimming then mapping (could be separated :"D)
for file in $(ls 1_raw/*.fastq)
do
  ## get the SRRxxxxx code
  SRR=$(basename $file | sed 's/_1.fastq//')
  ## Trimming
  /pickett_centaur/software/skewer/skewer -t 6 -l 50 -Q 20 $file -o 3_trimmed/$SRR >& 3_trimmed/$SRR.trim.output
  ## Mapping 
  bwa mem -t 6 genome/UNIL_Sinv_3.0.fasta 3_trimmed/$SRR-trimmed.fastq | samtools view -bSh | samtools sort  -@ 6 -o 4_bwa/$SRR_sorted.bam
  ## flagstats
  samtools flagstat 4_bwa/$SRR_sorted.bam > 4_bwa/#SRR_sorted.stats
done 
```