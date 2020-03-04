Draft genome diploid assembly from Amanda Hulse-Kemp is stored in `/staton/projects/blueberry_fruit_development/scaffold/contigs`. 

Genome stats: 
```bash
/staton/unpublished_lab_code/perl/fasta_scripts/avg_n50.pl Blueberry_50X_longmem.contigs.arrow_rd2_pilon.fasta
# The number of contigs is 2284
# The total length of the contigs is 1063398426
# The average length of the contigs is 465586.000875657
# The largest contig is 35835401
# The smallest contig is 13948
# The number of Ns is 0
# N50: 1994849
# L50: 70
# N90: 158322
# L50: 1186
```
### Check chloroplast and mitochondria contigs
Get organelle genome sequences from Arabidopsis and closely species:
```text
NC_042713.1 Vaccinium oldhamii plastid
NC_019616.1 Vaccinium macrocarpon plastid
NC_000932.1 Arabidopsis thaliana chloroplast
NC_029704.1 Monotropa hypopitys isolate 1VOLR chloroplast
NC_023338.1 Vaccinium macrocarpon mitochondrion
NC_037304.1 Arabidopsis thaliana ecotype Col-0 mitochondrion
```
BLAST against the above plastids and mitochondrial genomes. Scripts and results are in `/staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020`.           
* Five contigs have >10,000 bases match to mitochondrial or plastids
```text
tig00018773|arrow|arrow|pilon   NC_023338.1     99.104  13286   32      46      1       13259   46359   33134   0.0     23795
tig00018852|arrow|arrow|pilon   NC_042713.1     98.656  21955   181     39      67800   89716   26888   5010    0.0     38804
tig00018861|arrow|arrow|pilon   NC_023338.1     99.641  15048   36      8       191031  206070  81013   96050   0.0     27473
tig00018862|arrow|arrow|pilon   NC_023338.1     99.460  16100   30      12      176137  192225  49187   33134   0.0     29196
tig00018866|arrow|arrow|pilon   NC_042713.1     99.031  30642   209     28      68756   99338   84991   54379   0.0     54859
```
Split the above contigs into a separated fasta file using python scripts in `split_organelle_contigs.py`

### Aligned pacbio reads to assembly with minimap2
Install minimap2 from [installation](https://github.com/lh3/minimap2#install) and run it follow the [manual](https://lh3.github.io/minimap2/minimap2.html).    
PacBio data from Amanda are stored in `/staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData/`

* map reads to assembly using the Pacbio presets
```bash
nohup /staton/software/minimap2-2.17_x64-linux/minimap2 \
-ax map-pb /staton/projects/blueberry_fruit_development/scaffold/contigs/Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered.fasta /staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData/*fasta.gz \
-o PacBio_alignment.sam \
-t 3 \
>& log.out &
```
* Check mapping rate
```bash
samtools flagstat PacBio_alignment.sam
# 10233616 + 0 in total (QC-passed reads + QC-failed reads)
# 2293868 + 0 secondary
# 4197842 + 0 supplementary
# 0 + 0 duplicates
# 9912578 + 0 mapped (96.86% : N/A)
```
* convert sam to bam, and remove sam. 
```bash
spack load samtools
nohup samtools sort PacBio_alignment.sam -m 1G -o aligned.bam -T tmp.ali &
remove PacBio_alignment.sam
```
### Purge haplotigs
Installation and run followed with the [instruction](https://bitbucket.org/mroachawri/purge_haplotigs/src/master/#markdown-header-installation).
```bash
mkdir 3_purge_hap
cd 3_purge_hap
conda actiave purge_hap # load the environment
# generate coverage histogram
nohup purge_haplotigs hist -b ../2_minimap/aligned.bam -g ../../contigs/Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered.fasta -t 8
```
Output [a read histogram](https://raw.githubusercontent.com/statonlab/blueberry-berry-development/master/img/aligned.bam.histogram.png). According to [author example](https://bitbucket-assetroot.s3.amazonaws.com/repository/Ej8Mz7/84978409-phased_coverage_histogram.png?AWSAccessKeyId=AKIAIQWXW6WLXMB5QZAQ&Expires=1583259605&Signature=rEDyA9ZKQ5%2FB7vrRSx3SUwA17wc%3D) eyeball the parameters for the next step.
```bash
# analyze coverage on a contig by contig basis
# Based on the aligned.bam.histogram.png histogram, eyeball the l, m, h parameters according to example given in the manual. 
purge_haplotigs cov -i aligned.bam.genecov -l 20 -m 80 -h 135 \
            -o coverage_stats.csv
```
Use the output `coverage_stats.csv` and the diploid assembly to run the purge haplotigs pipeline.
```bash
# Run purging pipeline
nohup purge_haplotigs purge -g ../../contigs/Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered.fasta -c coverage_stats.csv &
```
Get results files:
`curated.fasta` - primary contigs .       
`curated.haplotigs,fasta` - all haplotigs .        
`curated.artefacts.fasta`- very low/high coverage contigs .      

Check the stats of the primary contigs:
```bash
/staton/unpublished_lab_code/perl/fasta_scripts/avg_n50.pl curated.fasta
# The number of contigs is 130
# The total length of the contigs is 561150737
# The average length of the contigs is 4316544.13076923
# The largest contig is 35835401
# The smallest contig is 55885
# The number of Ns is 0
# N50: 9093640
# L50: 15
# N90: 2668790
# L50: 58
```
### Purge_dups pipeline
Try [[purge_dups pipeline ]] on the draft contigs to compare with purge haplotigs pipeline.     
The primary contigs stats:
```bash
/staton/unpublished_lab_code/perl/fasta_scripts/avg_n50.pl Blueberry_50X_longmem.purged.fa
# The number of contigs is 319
# The total length of the contigs is 582592357
# The average length of the contigs is 1826308.32915361
# The largest contig is 35835401
# The smallest contig is 5147
# The number of Ns is 12650
# N50: 8387628
# L50: 16
# N90: 1431305
# L50: 72
```

### BUSCO genome completeness
Reinstall busco on spack and updated in the [documentation](https://github.com/mestato/statonlabprivate/wiki/BUSCO-assessments).           
* Run BUSCO on diploid and primary haplotype genome
```bash
spack load busco
spack load augustus # important! must load augustus before starting the run.
mkdir 4_BUSCO
cd 4_BUSCO
wget https://busco-archive.ezlab.org/v3/datasets/prerelease/embryophyta_odb10.tar.gz
tar -xvf embryophyta_odb10.tar.gz
# copy and redirect augustus config directory
cp -r /staton/spack/opt/spack/linux-rhel8-ivybridge/gcc-9.2.0/augustus-3.3.2-ioda5j2kzjuzlpbcj6ovsvka35hpwmvc/config/ ./
export AUGUSTUS_CONFIG_PATH="/staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020/4_BUSCO/config"
# run BUSCO
run_BUSCO.py -i <genome assembly> \
-m geno \
-o diplo \
-l embryophyta_odb10
```
[BUSCO results](https://docs.google.com/spreadsheets/d/1g8CEgukUqNqBaDnr1SqNJRGGkhPUgzDRTNoRftFjUUI/edit?usp=sharing)
