The analysis is stored in `/staton/projects/blueberry_fruit_development/analysis`

Raw reads and FastQC was done previously, in `1_skewer_0819`. 

### STAR mapping
1. Generate genome index
```bash
mkdir Vd_idx # make sure the genome index directly is created

/staton/software/STAR-2.7.3a/STAR \
--runMode genomeGenerate \
--genomeDir ./Vd_idx \
--genomeFastaFiles ../annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
--runThreadN 20 \
--sjdbGTFfile ../annotation_20May/7_braker_isoseq_filter/3_enTAP_gFACS/Vdarrowii_genome1.2.mRNA_exons.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 149 \
--genomeSAindexNbases 13
```
Get a warning 
```txt
WARNING: --genomeSAindexNbases 14 is too large for the genome size=599785472, which may cause seg-fault at the mapping step. Re-run genome generation with recommended --genomeSAindexNbases 13
```

2. Run STAR mapping
```bash
mkdir 6_star_Vdarrowii

for R1 in ./1_skewer_0819/*pair1.fastq.gz
do
    R2=$(echo $R1 | sed 's/pair1/pair2/g')
    BASE=$(basename $R1 | sed 's/-trimmed-pair1.fastq.gz//g')
    echo "R1 $R1"
    echo "R2 $R2"
    echo "base $BASE"
    /staton/software/STAR-2.7.3a/STAR \
	--genomeDir ./Vd_idx \
        --readFilesCommand zcat \
	--readFilesIn $R1 $R2 \
	--runThreadN 15 \
	--outFileNamePrefix 6_star_Vdarrowii/$BASE.
done
```

### HTSeq count
Use the htseq-count from spack
```bash
BAS_DIR='/staton/projects/blueberry_fruit_development/analysis'
spack load py-htseq
spack load py-numpy

for sample in $BAS_DIR/6_star_Vdarrowii/*sam
do
base=$( basename $sample | sed 's/.Aligned.out.sam//g')
echo "base $base"
echo "sample $sample"

htseq-count \
--format=sam \
--order=name \
--stranded=no \
--type=mRNA \
--idattr=ID \
$sample \
/staton/projects/blueberry_fruit_development/annotation_20May/7_braker_isoseq_filter/3_enTAP_gFACS/Vdarrowii_genome1.2.mRNA_exons.gff3 \
>& $BAS_DIR/7_HTSeq_Vd/$base.counts.txt \
2> $BAS_DIR/7_HTSeq_Vd/$base.log &
done
```