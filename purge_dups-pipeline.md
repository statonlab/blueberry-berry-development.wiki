### Installation
Install the program followed the [instructions](https://github.com/dfguan/purge_dups#installation)
```bash
cd /staton/software/
git clone https://github.com/dfguan/purge_dups.git
cd purge_dups/src && make
# install the runner to run the wrapped script
git clone https://github.com/dfguan/runner.git
cd runner && python3 setup.py install --user
```
### Run purge_dups
#### Generate configuration file for purge_dups
```bash
cd /staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020
mkdir 5_purge_dup
cd 5_purge_dup
```
1. make a text file with the paths of pacbio reads as `pbfofn`. One file per line (remember to put complete path!). 
```txt
/staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData_PacBio/m54239_181130_212053.subreads.fasta.gz
/staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData_PacBio/m54334_181114_221114.subreads.fasta.gz
/staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData_PacBio/m54334_181115_132603.subreads.fasta.gz
/staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData_PacBio/m54334_181116_140126.subreads.fasta.gz
/staton/projects/blueberry_fruit_development/raw_data/V_darowii_RawData_PacBio/m54334_181117_051603.subreads.fasta.gz
```
2. generate config file
```bash
/staton/software/purge_dups/scripts/pd_config.py -n config.vdarrowwii.json ../../contigs/Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered.fasta pbfofn
```
#### Run purge_dups pipepline
```bash
# add runner path to the system
export PATH="${PATH}:/staton/software/purge_dups/runner/runner/"
# add minimap2 path in the system
export PATH="${PATH}:/staton/software/minimap2-2.17_x64-linux/"
nohup /staton/software/purge_dups/scripts/run_purge_dups.py -p bash config.vdarrowwii.json /staton/software/purge_dups/bin Vdarrowii &
```
The run successfully to the get_seqs step. The run_busco2 step failed and returned error message:
```txt
command run_busco2 Blueberry_50X_longmem.purged.fa 12 Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered_purged  busco_tmp f
ailed, return code: 127 
```
So run BUSCO myself. 
```bash
spack load augustus
spack load busco
export AUGUSTUS_CONFIG_PATH="/staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020/4_BUSCO/config"
run_BUSCO.py -i Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered/seqs/Blueberry_50X_longmem.purged.fa -o purged_busco -l ../4_BUSCO/embryophyta_odb10/ -m geno
```
[The purged assembly and BUSCO stats are here](https://docs.google.com/spreadsheets/d/1g8CEgukUqNqBaDnr1SqNJRGGkhPUgzDRTNoRftFjUUI/edit?usp=sharing)