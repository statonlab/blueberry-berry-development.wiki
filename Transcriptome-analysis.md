The analysis is stored in ``

Raw reads and FastQC was done previously, in ``. 

### STAR mapping
1. Generate genome index
```bash
/staton/software/STAR-2.7.3a/STAR \
--runMode genomeGenerate \
--genomeDir ./Vd_idx \
--genomeFastaFiles ../annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
--runThreadN 20 \
--sjdbGTFfile ../annotation_20May/7_braker_isoseq_filter/3_enTAP_gFACS/Vdarrowii_genome1.2.mRNA_exons.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 149
```
2. Run STAR mapping
```bash
mkdir 6_star_Vdarrowii

for R1 in ./1_skewer_0819/*pair1.fastq
do
    R2=$(echo $R1 | sed 's/pair1/pair2/g')
    BASE=$(basename $R1 | sed 's/-trimmed-pair1.fastq//g')
    echo "R1 $R1"
    echo "R2 $R2"
    echo "base $BASE"
    /staton/software/STAR-2.7.3a/STAR \
	--genomeDir ./Vd_idx \
	--readFilesIn $R1 $R2 \
	--runThreadN 15 \
	--outFileNamePrefix 6_star_Vdarrowii/$BASE.
```