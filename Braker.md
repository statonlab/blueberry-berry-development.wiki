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
When providing close evolutionary distance protein fasta file, it did not execute gth program, but still finding `prothint.py`, which causes 'cannot find prothint.py' error. So we will run gth independently prior to braker.
```bash
nohup /staton/software/gth-1.7.3-Linux_x86_64-64bit/bin/gth \
	-genomic /staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
	-protein /staton/projects/blueberry_fruit_development/Vcorymbosum/V_corymbosum_Draper_v1.0-proteins.fasta \
	-gff3out \
	-skipalignmentout \
	-o Vc_gth.aln &
```
Then use the output gth alignment to run braker.
```bash
nohup perl /staton/software/BRAKER2_3/scripts/braker.pl \
--genome=/staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
--prot_aln=Vc_gth.aln \
--prg=gth \
--gth2traingenes \
--trainFromGth \
--bam=/staton/projects/blueberry_fruit_development/annotation_20May/2_RNAmapping/berry_RNAseq.bam \
--GENEMARK_PATH=/staton/software/GeneMark_012320/gm_et_linux_64/ \
--AUGUSTUS_CONFIG_PATH=/staton/software/Augustus_3.3.3/config/ \
--AUGUSTUS_BIN_PATH=/staton/software/Augustus_3.3.3/bin/ \
--AUGUSTUS_SCRIPTS_PATH=/staton/software/Augustus_3.3.3/scripts/ \
--CDBTOOLS_PATH=/staton/software/cdbfasta/ \
--PROTHINT_PATH=/staton/software/ProtHint/bin \
--cores=8 \
--gff3 \
--softmasking \
--species=Vdarrowii_v1.2_with_Protein &
```
Genomethreader cannot use multiple cores, and takes more than a week to run...so I changed to use prothint with GeneMark-ES. 

1. using plant proteins from orthoDB and V.corymbosum proteins. Prepare protein database follow the [prothint manual](https://github.com/gatech-genemark/ProtHint#protein-database-preparation)
```bash
# download the orthodb plant set, concatenate V.corymbosum proteins
cat plants/Rawdata/* ../Vcorymbosum/V_corymbosum_Draper_v1.0-proteins-nameTruncated.fasta > proteins.fasta
# run prothint. default is using all available threads, will take up all cores, so specify using 20 threads here.
conda activate braker # the program will use perl modules already installed in the braker environment. 
nohup python /staton/software/ProtHint/bin/prothint.py /staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked /staton/projects/blueberry_fruit_development/orthoDB/proteins.fasta --threads 20 &
```
2. run braker using RNAseq and protein evidence from ProtHints
```bash
conda activate braker
spack load samtools
spack load bamtools
spack load blast-plus@2.9.0
nohup perl /staton/software/BRAKER2_3/scripts/braker.pl \
--genome=/staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
--etpmode \
--bam=/staton/projects/blueberry_fruit_development/annotation_20May/2_RNAmapping/berry_RNAseq.bam \
--GENEMARK_PATH=/staton/software/GeneMark_012320/gm_et_linux_64/ \
--AUGUSTUS_CONFIG_PATH=/staton/software/Augustus_3.3.3/config/ \
--AUGUSTUS_BIN_PATH=/staton/software/Augustus_3.3.3/bin/ \
--AUGUSTUS_SCRIPTS_PATH=/staton/software/Augustus_3.3.3/scripts/ \
--CDBTOOLS_PATH=/staton/software/cdbfasta/ \
--gff3 \
--softmasking \
--evidence=/staton/projects/blueberry_fruit_development/annotation_20May/3_braker/braker_proteins_Vc/prothint/plants/evidence_augustus.gff \
--prothints=/staton/projects/blueberry_fruit_development/annotation_20May/3_braker/braker_proteins_Vc/prothint/plants/prothint_augustus.gff \
--species=Vdarrowii_v1.2_plant_Protein &
```
3. run braker with RNAseq and V.corymbosum proteins only
```bash
spack load samtools
spack load bamtools
spack load blast-plus@2.9.0
nohup perl /staton/software/BRAKER2_3/scripts/braker.pl \
--genome=/staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
--etpmode \
--bam=/staton/projects/blueberry_fruit_development/annotation_20May/2_RNAmapping/berry_RNAseq.bam \
--GENEMARK_PATH=/staton/software/GeneMark_012320/gm_et_linux_64/ \
--AUGUSTUS_CONFIG_PATH=/staton/software/Augustus_3.3.3/config/ \
--AUGUSTUS_BIN_PATH=/staton/software/Augustus_3.3.3/bin/ \
--AUGUSTUS_SCRIPTS_PATH=/staton/software/Augustus_3.3.3/scripts/ \
--CDBTOOLS_PATH=/staton/software/cdbfasta/ \
--gff3 \
--softmasking \
--evidence=/staton/projects/blueberry_fruit_development/annotation_20May/3_braker/braker_proteins_Vc/prothint/Vcory/evidence_augustus.gff \
--prothints=/staton/projects/blueberry_fruit_development/annotation_20May/3_braker/braker_proteins_Vc/prothint/Vcory/prothint_augustus.gff \
--species=Vdarrowii_v1.2_Vc_Protein &
```