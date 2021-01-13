### Align pacbio reads to genome assembly
```bash
# map to haplotigs assembly
/staton/software/minimap2-2.17_x64-linux/minimap2 -ax map-pb -o PacBio_alignment.v2.3.sam -t 3 /staton/projects/blueberry_fruit_development/Vdarrowii/Vdarrowii_genome.v2.3.fasta /staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData_PacBio/*subreads.fasta &
# map to primary assembly
/staton/software/minimap2-2.17_x64-linux/minimap2 -ax map-pb -o PacBio_alignment.v1.2.sam -t 3 /staton/projects/blueberry_fruit_development/Vdarrowii/Vdarrowii_genome.v1.2.fasta /staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData_PacBio/*subreads.fasta &
```

### calculate read depth
```bash
# sort sam
spack load samtools
samtools sort PacBio_alignment.v1.2.sam -o PacBio_alignment.v1.2.bam -O BAM &
samtools sort PacBio_alignment.v2.3.sam -o PacBio_alignment.v2.3.bam -O BAM &
rm *sam
# calculate read depth
samtools depth -a PacBio_alignment.v1.2.bam > readdepth.v1.2.txt
samtools depth -a PacBio_alignment.v2.3.bam > readdepth.v2.3.txt
# take a pair of chromosomes from the two assemblies (plot script too slow if using all chromosomes)
grep -w 'chr4' readdepth.v1.2.txt > readdepth_chr4.v1.2.txt
grep -w 'chr16' readdepth.v2.3.txt > readdepth_chr16.v2.3.txt
```
Plot line graph and histogram using python scripts in this repo. 

Getting really high read depth values one quite a few bases (6000 - 8000 read depth where PacBio sequencing depth is 60x). 

Then recalculate the read depth after removing duplicates and extracting uniquely mapped alignments.
```bash
# remove duplicates
java_home=~/jdk1.8.0_161/bin/java
$java_home -jar /staton/software/OLD-Feb2020/picard-tools-2.9.0/picard.jar MarkDuplicates I=PacBio_alignment.v1.2.bam O=PacBio_alignment.v.1.2.dedup.bam M=v1.2.metrics REMOVE_DUPLICATES=True ASSUME_SORTED=True VALIDATION_STRINGENCY=SILENT &
$java_home -jar /staton/software/OLD-Feb2020/picard-tools-2.9.0/picard.jar MarkDuplicates I=PacBio_alignment.v2.3.bam O=PacBio_alignment.v2.3.dedup.bam M=v2.3.metrics REMOVE_DUPLICATES=True ASSUME_SORTED=True VALIDATION_STRINGENCY=SILENT &
```
Extract uniquely mapped alignments from bam file.
```bash
samtools view -bq 1 PacBio_alignment.v.1.2.dedup.bam > unique.v1.2.bam &
samtools view -bq 1 PacBio_alignment.v2.3.dedup.bam > unique.v2.3.bam &
```
Calculate read depth again.
```bash
samtools depth -a unique.v1.2.bam > readdepth.uniq.v1.2.txt &
samtools depth -a unique.v2.3.bam > readdepth.uniq.v2.3.txt &
# extract one chromosome from each assembly
grep -w 'chr4' readdepth.uniq.v1.2.txt > readdepth_chr4.uniq.v1.2.txt &
grep -w 'chr16' readdepth.uniq.v2.3.txt > readdepth_chr16.uniq.v2.3.txt &
```
Use the same python scripts for plotting.
