## Load all the dependents 
Use BUSCO v4, the latest one. 

Set working directory `/staton/projects/blueberry_fruit_development/scaffold/analysis_Jun2020/8_busco`

```bash
export PATH=$PATH:/staton/software/Augustus_3.3.3/bin/
export PATH=$PATH:/staton/software/Augustus_3.3.3/scripts/
export PATH=$PATH:/staton/software/ncbi-blast-2.10.0+/bin/
export PATH=$PATH:/staton/software/sepp/
export AUGUSTUS_CONFIG_PATH="/staton/software/Augustus_3.3.3/config"
spack load py-biopython
spack load prodigal
spack load hmmer
spack load kqulsun python@3.7.4%gcc@8.3.1+bz2+ctypes+dbm+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tix~tkinter~ucs4~uuid+zlib arch=linux-rhel8-ivybridge
spack load py-numpy
export BUSCO_CONFIG_FILE="/staton/software/busco/config/myconfig.ini"
```
## Run BUSCO
For genome assembly
```bash
nohup /staton/software/BUSCO_4.1.4/busco/bin/busco -m genome -i ../../../annotation_20July/repeatMask/Vdarrowii_genome.v2.3.fasta.masked -o hap2 -l embryophyta_odb10 -c 10 &
```
For annotated gene models/proteins
```bash
nohup /staton/software/BUSCO_4.1.4/busco/bin/busco -m proteins -i ../3_enTAP_gFACS/Vdarrowii_genome1.2.protein.fasta -o filter_protein -l embryophyta_odb10 -c 8
```