Started with Singularity on ACF first. The analysis is stored in `/lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/`

Get an interactive qsub node
```bash
qsub -I -A ACF-UTK0011 -q debug -l walltime=1:00:00,nodes=1:ppn=8
```
**Notice!!** Request for larger RAM by `ppn=8`. ACF provide default 2G, not enough to build the SIF image. You will an error:`while making image from oci registry: while building SIF from layers: while creating squashfs: create command failed: exit status 1: FATAL ERROR: Out of memory (create_dir_entry)` if with the default RAM. 

### Install LoReAn
Download the required files needed to run LoReAn
```bash
mkdir Libraries
cd Libraries

wget https://github.com/lfaino/LoReAn/raw/master/third_party/software/RepeatMasker.Libraries.tar.gz
wget https://github.com/lfaino/LoReAn/raw/master/third_party/software/config.augustus.tar.gz
tar -zxvf config.augustus.tar.gz
tar -zxvf RepeatMasker.Libraries.tar.gz
```
Get the lastest GeneMark license from http://exon.gatech.edu/GeneMark/license_download.cgi. It doesn't matter which software to pick, just need the LINUX 64. Then decompress it and move it to home directory. This is required to get GeneMark work.
```bash
gunzip gm_key_64.gz
mv gm_key_64 ~/.gm_key
rm gm_key_64.gz
```

Install LoReAn through singularity
```bash
singularity pull docker://lfaino/lorean:latest
```
This step takes a while to download and build the SIF image. 

Test the LoReAn can be executed:
```bash
singularity exec -B Libraries/config/ -B Libraries/Libraries/ lorean_latest.sif lorean -h
```
If you see the manual page, it means lorean is installed successfully and ready to run!

### Run Lorean on the primary assembly
The annotation takes three data
1. Evidence data: illumina RNASeq evidence (fastq or sorted bam), IsoSeq long read evidence (fasta or fastq), drapper protein evidence (fasta)
2. Repeat masking gff
3. Masked genome

Write a qsub job to run LoReAn.
```bash
#PBS -S /bin/bash
#PBS -A ACF-UTK0011
#PBS -N lorean
#PBS -j oe
#PBS -l nodes=1:ppn=16
#PBS -l walltime=24:00:00

cd $PBS_O_WORKDIR

singularity exec -B /lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/Libraries/config/:/opt/LoReAn/third_party/software/augustus/config/ -B /lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/Libraries/Libraries/:/usr/local/RepeatMasker/Libraries/ /lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/lorean_latest.sif lorean \
-rp /lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/genome/Vdarrowii_genome.v1.2.fasta.masked.out.gff \
-sr /lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/RNAseq/all_1.fq,/lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/RNAseq/all_2.fq \
-lr /lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/RNAseq/berry_Isoseq.fasta \
-pr /lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/genome/V_corymbosum_Draper_v1.0-proteins.fasta \
-sp darrowii \
/lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/genome/Vdarrowii_genome.v1.2.fasta.masked \
-d -t 16 --keep_tmp \
--prefix_gene VacDa
```
`-d`: stranded mode.   
`-t`: threads.    
`-sp`: species ID for augustus

It takes more than 24 hours, install singularity and run it on staton server. 
```bash
nohup /staton/software/singularity/bin/singularity exec -B /staton/projects/blueberry_fruit_development -B /staton/projects/blueberry_fruit_development/Libraries/config/:/opt/LoReAn/third_party/software/augustus/config/ /staton/software/LoReAn/lorean_latest.sif lorean \
-rp /staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/v1.2_mask/Vdarrowii_genome.v1.2.fasta.masked.out.gff \
-sr /staton/projects/blueberry_fruit_development/annotation_20May/2_RNAmapping/berry_RNAseq.bam \
-lr /staton/projects/blueberry_fruit_development/raw_data/IsoSeq/all_Isoseq.fasta \
-pr /staton/projects/blueberry_fruit_development/Vcorymbosum/V_corymbosum_Draper_v1.0-proteins.fasta \
-sp darrowii \
/staton/projects/blueberry_fruit_development/Lorean_Sep20/Vdarrowii_genome.v1.2.fasta \
-d \
-t 10 \
--keep_tmp \
--prefix_gene VacDa &
```
**Important Note!!** The container by default only interacts with $HOME directory so it doesn't read the file from the project directory or my working directory even I put the exact path of the file. `-B /path/of/project/directory` will mount the directory of you desire to the singularity container. Then it can use/read the files in the working directory. 

I kept getting this error when running with large datasets. This is probably due to the default memory setting...
```txt
at /opt/LoReAn/third_party/software/Trinity/util/support_scripts/../../Trinity line 3866.
warning, cmd: /opt/LoReAn/third_party/software/Trinity/util/support_scripts/../../Trinity --single "Dir_STAR_shortreadsAligned.out.bam.sorted.bam.minC1.gff/seq10/2/1807347_1808210.trinity.reads" --output "Dir_STAR_shortreadsAligned.out.bam.sorted.bam.minC1.gff/seq10/2/1807347_1808210.trinity.reads.out" --CPU 1 --max_memory 3G --seqType fa --trinity_complete --full_cleanup --no_path_merging --max_reads_per_graph 100000   failed with ret: 32512, going to retry.
Error, cannot determine salmon version installed from (salmon: error while loading shared libraries: liblzma.so.0: cannot open shared object file: No such file or directory
succeeded(0), failed(78853)   100% completed.

We are sorry, commands in file: [FailedCommands] failed.  :-(

Error, cmd: /opt/LoReAn/third_party/software/Trinity/trinity-plugins/BIN/ParaFly -c trinity_GG.cmds -CPU 8 -v -shuffle  died with ret 256 at /opt/LoReAn/third_party/software/Trinity/Trinity line 2745.
	main::process_cmd("/opt/LoReAn/third_party/software/Trinity/trinity-plugins/BIN/"...) called at /opt/LoReAn/third_party/software/Trinity/Trinity line 3414
	main::run_partitioned_cmds("trinity_GG.cmds") called at /opt/LoReAn/third_party/software/Trinity/Trinity line 3372
```
I then try to run ParaFly by itself. It can be finished without error! 
```bash
# This is running in a screen
singularity shell -B /staton/projects/blueberry_fruit_development /staton/software/LoReAn/lorean_latest.sif
cd /staton/projects/blueberry_fruit_development/Lorean_Sep20/LoReAn_annotation/run/Trinity/trinity_out_dir
/opt/LoReAn/third_party/software/Trinity/trinity-plugins/BIN/ParaFly -c trinity_GG.cmds -CPU 8 -v -shuffle
# It finished in 12 hours!
```
Then restart the LoReAn pipeline, it is going to find the output file for each step, it the file existed, it will skip the step and continue from the next step.

Getting the memory error at the gmap aligning long read step! 
```txt
Traceback (most recent call last):
  File "/opt/LoReAn/code/mapping.py", line 110, in gmap_map
    gmapmap = subprocess.Popen(cmd, stdout=out_f, stderr=log, shell=True)
  File "/usr/lib/python3.6/subprocess.py", line 729, in __init__
    restore_signals, start_new_session)
  File "/usr/lib/python3.6/subprocess.py", line 1295, in _execute_child
    restore_signals, start_new_session, preexec_fn)
OSError: [Errno 12] Cannot allocate memory
```
Preprocess Isoseq to get isoform clusters. Install pacbio softwares through conda in the `pbconda` environment. 
```bash
#PBS -S /bin/bash
#PBS -A ACF-UTK0011
#PBS -N pbccs
#PBS -j oe
#PBS -l nodes=1:ppn=16
#PBS -l walltime=24:00:00

cd $PBS_O_WORKDIR

module load anaconda2
source $ANACONDA2_SH
conda activate pbconda
ccs ./demultiplexed/1-Resub.C0xf11.subreads.bam 1-ccs.bam --min-rq 0.9 --num-threads 16
```
Create an file list, `ls *ccs.bam > flnc.fofn`. Then run isoseq cluster in ACF batch. 
```bash
#PBS -S /bin/bash
#PBS -A ACF-UTK0011
#PBS -N isoseq3
#PBS -j oe
#PBS -l nodes=1:ppn=16
#PBS -l walltime=24:00:00

cd $PBS_O_WORKDIR

module load anaconda2
source $ANACONDA2_SH
conda activate pbconda
isoseq3 cluster flnc.fofn clustered.bam --num-threads 16
```