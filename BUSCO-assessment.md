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
```bash
nohup /staton/software/busco/bin/busco -m genome -i /staton/projects/blueberry_fruit_development/Vdarrowii/fixed_hap2_assembly.fasta -o fixed_hap2 -l embryophyta_odb10 &
```