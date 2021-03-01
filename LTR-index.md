analysis was done in `/staton/projects/blueberry_fruit_development/analysis_LTRidx/`

Follow the instruction of LTR retriever https://github.com/oushujun/LTR_retriever/

LTR_retriever installed through conda
```bash
conda create -n LTR_retriever
conda activate LTR_retriever
conda install -c bioconda ltr_retriever  
```
Successfully install should print a help page when putting `LTR_retriever -h`. 

Input files are genome sequence file in fasta format, and LTR candidates from LTR_finder and LTRharvest, followed the manual. 

### Generate LTR candidates
* LTR finder 
Download and run [LTR_FINDER_parallel](https://github.com/oushujun/LTR_FINDER_parallel) follow the manual. 
```bash
/staton/software/LTR_FINDER_parallel/LTR_FINDER_parallel -seq ../Vdarrowii/Vdarrowii_genome.v1.2.fasta -w 2 -C -D 15000 -d 1000 -L 7000 -l 100 -p 20 -M 0.85 -threads 30 -harvest_out
```
With multiple threads, it finished in 10 mins. The output files include a gff3 file, a scn file and a list file.

* LTR harvest
Download the latest version of [gt](http://genometools.org/pub/binary_distributions/) and decompressed it. It is ready to use.

Follow the LTR_retriever manual (https://github.com/oushujun/LTR_retriever/blob/master/Manual.pdf).
```bash
# create genome index
/staton/software/gt-1.6.1-Linux_x86_64_x86_64-64bit/bin/gt suffixerator \
-db ../Vdarrowii/Vdarrowii_genome.v1.2.fasta \
-indexname Vdarrowii.v1.2.fa \
-tis -suf -lcp -des -ssp -sds -dna

# run LTRharvest
/staton/software/gt-1.6.1-Linux_x86_64_x86_64-64bit/bin/gt ltrharvest \
-index Vdarrowii.v1.2.fa -similar 90 -vic 10 -seed 20 -seqids yes \
-minlenltr 100 -maxlenltr 7000 -mintsd 4 -maxtsd 6 -motif TGCA -motifmis 1 > Vdarrowii.harvest.scn
```
This also finished pretty quick.

Combine the LTR results from both programs.
```bash
cat Vdarrowii_genome.v1.2.fasta.finder.combine.scn Vdarrowii.harvest.scn > Vdarrowii.fa.rawLTR.scn
```
### run LTR_retriever
```bash
conda activate LTR_retriever
LTR_retriever -genome Vdarrowii_genome.v1.2.fasta -inharvest Vdarrowii.fa.rawLTR.scn -threads 20
```
### run LAI
Using genome fasta file, and two files generated from LTR_retriever (a pass.list file and a fasta.out file)
```bash
LAI -genome Vdarrowii_genome.v1.2.fasta -intact Vdarrowii_genome.v1.2.fasta.pass.list -all Vdarrowii_genome.v1.2.fasta.out
```
Result output in `Vdarrowii_genome.v1.2.fasta.out.LAI`.      
blueberry whole genome LAI is 18.18.