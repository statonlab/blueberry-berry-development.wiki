Obtain HiC libraries raw reads from Dovetail and stored in `/staton/projects/blueberry_fruit_development/raw_data/HiC`. Using the purge_dups primary contigs as our haploid genome. 

Working directory `/staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020/6_juicer/`

### Install juicer
Follow the instructions from [Juicer](https://github.com/aidenlab/juicer/wiki/Installation#quick-start)
```bash
cd /staton/software
git clone https://github.com/theaidenlab/juicer.git
cd juicer
ln -s CPU scripts
cd scripts/common
wget https://hicfiles.tc4ga.com/public/juicer/juicer_tools.1.9.9_jcuda.0.8.jar
ln -s juicer_tools.1.9.9_jcuda.0.8.jar  juicer_tools.jar
```

### Genome index
```bash
mkdir references
cp ../5_purge_dup/Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered/seqs/Blueberry_50X_longmem.purged.fa references/
cd references
spack load bwa@0.7.17%gcc@9.2.0
bwa index Blueberry_50X_longmem.purged.fa
```
### Create restriction sites
Run the python script in the `misc/` to generate restriction site files
`python generate_site_positions.py <enzyme> <genome ID> <fasta>`
```bash
mkdir restriction_sites
cd restriction_sites
python /staton/software/juicer/misc/generate_site_positions.py DpnII Blueberry_50X_longmem.purged ../references/Blueberry_50X_longmem.purged.fa
```
Output a text file with restriction enzyme sites for each contig.

Run script to compute a chromosome size file. 
```bash
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Blueberry_50X_longmem.purged_DpnII.txt > Blueberry_50X_longmem.purged.chrom.sizes
```
### Juicer run on HiC data
```bash
# Create symbolic link to the fastq folder containing raw reads
cd /staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020/6_juicer
ln -s n -s /staton/projects/blueberry_fruit_development/raw_data/HiC/ ./fastq

# load the dependency BWA
spack load bwa@0.7.17%gcc@9.2.0
# Run juicer.sh from CPU version
nohup bash /staton/software/juicer/scripts/juicer.sh \
-g Blueberry_purge_dup \
-D /staton/software/juicer \
-t 30 \
-d /staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020/6_juicer \
-z ./references/Blueberry_50X_longmem.purged.fa \
-p ./restriction_sites/Blueberry_50X_longmem.purged.chrom.sizes \
-y ./restriction_sites/Blueberry_50X_longmem.purged_DpnII.txt &
```
It took ~ 10 hours to finish. 

### Scaffold assembly with 3D-DNA pipeline
Download the 3d-dna package and no installation needed. 
```bash
cd /staton/software/
git clone https://github.com/theaidenlab/3d-dna.git
cd 3d-dna
chmod +x run-asm-pipeline*
```
The program is ready to use! Follow the [instruction](http://aidenlab.org/assembly/manual_180322.pdf) with default settings.

Using the `aligned/merge_nodups.txt` generated from juicer and the draft genome to run the 3d-dna pipeline. 
```bash
mkdir 7_3ddna
cd 7_3ddna
nohup bash /staton/software/3d-dna/run-asm-pipeline.sh ../6_juicer/references/Blueberry_50X_longmem.purged.fa ../6_juicer/aligned/merged_nodups.txt &
```
Generated output chromosome-length fasta files and hic files for visualization in Juicerbox, can be [download here](https://github.com/aidenlab/Juicebox/wiki/Download). 