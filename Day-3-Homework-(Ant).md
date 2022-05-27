1. Working directory
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/rmohame2/ant
```

2. Load packages
```
```

3. Soft link to genome index files 
```
mkdir genome && cd genome 
## ln -s ../../../../reference_genome/Solenopsis_invicta/* .
ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome/* .
cd ..
```

4. Mapping to genome 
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

5. Bonus Challenge: Write a for loop that loops over the Solepnopsis read files and prints the name of the file, then the first line of each file. Put in your wiki.

Solenopsis read location: /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta Solenopsis genome loation: /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome