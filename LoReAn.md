Started with Singularity on ACF first. The analysis is stored in `/lustre/haven/proj/UTK0032/projects/LoReAn_blueberry/`

Get an interactive qsub node
```bash
qsub -I -A ACF-UTK0011 -q debug -l walltime=1:00:00,nodes=1:ppn=1,naccesspolicy=singleaccount
```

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
Install LoReAn through singularity
```bash
singularity pull docker://lfaino/lorean:latest
```
This step takes a while to download and build the SIF image. 
Get an error:`while making image from oci registry: while building SIF from layers: while creating squashfs: create command failed: exit status 1: FATAL ERROR: Out of memory (create_dir_entry)`