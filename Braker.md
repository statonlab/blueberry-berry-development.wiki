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
Get error `License key ".gm_key" not found`. Found this https://github.com/ablab/quast/issues/97. Download a new license from http://exon.gatech.edu/GeneMark/license_download.cgi to the home directory.

Run braker again. 
* Run braker with Draper proteins
```bash
nohup perl /staton/software/BRAKER2_3/scripts/braker.pl \
--genome=/staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
--prot_seq=/staton/projects/blueberry_fruit_development/Vcorymbosum/V_corymbosum_Draper_v1.0-proteins-nameTruncated.fasta \
--prg=gth \
--gth2traingenes \
--bam=/staton/projects/blueberry_fruit_development/annotation_20May/2_RNAmapping/berry_RNAseq.bam \
--GENEMARK_PATH=/staton/software/GeneMark_012320/gm_et_linux_64/ \
--AUGUSTUS_CONFIG_PATH=/staton/software/Augustus_3.3.3/config/ \
--AUGUSTUS_BIN_PATH=/staton/software/Augustus_3.3.3/bin/ \
--AUGUSTUS_SCRIPTS_PATH=/staton/software/Augustus_3.3.3/scripts/ \
--CDBTOOLS_PATH=/staton/software/cdbfasta/ \
--ALIGNMENT_TOOL_PATH=/staton/software/gth-1.7.3-Linux_x86_64-64bit/bin \
--PROTHINT_PATH=/staton/software/ProtHint/bin \
--gth2traingenes \
--geneMarkGtf=/staton/projects/blueberry_fruit_development/annotation_20May/3_braker/braker/GeneMark-ET/genemark.gtf \
--cores=8 \
--gff3 \
--etpmode --softmasking \
--species=Vdarrowii_v1.2_with_Protein &
```