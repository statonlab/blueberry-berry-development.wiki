### 1. Align RNAseq separately to each hic scaffold assembly
Using bowtie2, with default settings. 

### 2. Align RNAseq to diploid assembly
Combine the two hic haploid assembly
```bash
cd /staton/projects/blueberry_fruit_development/Vdarrowii
cat ../scaffold/HiRise_04232020/Vdarrowii_genome.v1.1.fasta ../scaffold/HiRise_hap2_06192020/HiRise/final_assembly.fasta > both_haps_assembly.fasta
```
Use GSNAP, a more allele aware aligner, to find the best location and output one path. 

First, build genome database
```bash
/staton/software/gmap-2020-06-04/bin/gmap_build -D /staton/projects/blueberry_fruit_development/Vdarrowii/ -d Vd_diploid -s none both_haps_assembly.fasta
```
Run GSNAP
```bash
cd ..
/staton/software/gmap-2020-06-04/bin/gsnap \
	--nthreads=10 \
	--dir=/staton/projects/blueberry_fruit_development/Vdarrowii \
	--db=Vd_diploid \
	--novelsplicing=1 \
	--npaths=1 \
	--output-file=2_RNAseq/gsnap.mapped.sam \
	-A sam \
	--gunzip \
	../raw_data/mRNA/S_12_1.fq.gz \
	../raw_data/mRNA/S_12_2.fq.gz \
	>& 2_RNAseq/gsnap.log
```

### 3. Alignment metrics
Using picard tools to assess the mapping rate
```bash
# first sort sam into bam and create index
spack load samtools
cd 2_RNAseq
samtools sort -o $sample.sorted.bam $sample.sam
samtools index $sample.sorted.bam

# Next run picard to generate mapping metrics
java -Xmx2g -jar /staton/software/OLD-Feb2020/picard-tools-2.9.0/picard.jar \
CollectAlignmentSummaryMetrics \
VALIDATION_STRINGENCY=LENIENT \
R=/path/genome/fasta.fa \
I=$SAMPLE.sort.bam \
O=$SAMPLE.metrics
```
