## braker prerequisite
Create a conda environment and get all the dependencies installed in the environment following the [instruction](https://github.com/Gaius-Augustus/BRAKER#perl-pipeline-dependencies)
```bash
conda create -n braker
conda activate braker
# install all the perl modules
# I kept failing to get this one
cpanm Logger::Simple # The log says permission deny to create /localhome/path/to/perl5/Logger
# install via conda
conda install -c bioconda perl-logger-simple
```
## run braker
Add the dependency softwares into the environment
```bash
conda activate braker # perl packages
spack load bamtools
spack load samtools
spack load blast-plus@2.9.0
# GeneMark is installed in the software directory
```
* Run braker with RNAseq data only
```bash
nohup perl /staton/software/BRAKER2_3/scripts/braker.pl \
--genome=/staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
--bam=/staton/projects/blueberry_fruit_development/annotation_20May/2_RNAmapping/berry_RNAseq.bam \
--GENEMARK_PATH=/staton/software/GeneMark_012320/gm_et_linux_64/ \
--AUGUSTUS_CONFIG_PATH=/staton/software/Augustus_3.3.3/config/ \
--AUGUSTUS_BIN_PATH=/staton/software/Augustus_3.3.3/bin/ \
--AUGUSTUS_SCRIPTS_PATH=/staton/software/Augustus_3.3.3/scripts/ \
--CDBTOOLS_PATH=/staton/software/cdbfasta/ \
--softmasking on \
--species=Vdarrowii_v1.2_RNASeqOnly &
```
Get error `License key ".gm_key" not found`. Found this https://github.com/ablab/quast/issues/97. So copy the gm_key_64 from quast and put it in the home directory.
```bash
cp /staton/software/quast-5.0.2/quast_libs/genemark/gm_keys/gm_key_64 ~/.gm_key
```
Run braker again. 