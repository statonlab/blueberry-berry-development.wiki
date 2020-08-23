```bash
spack load perl-bioperl
perl /staton/software/gFACs-master/gFACs.pl \
 -f braker_2.05_gff3 \
 --statistics \
 --min-CDS-size 300 \
 --min-exon-size 9 \
 --min-intron-size 9 \
 --fasta /staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
 --allowed-inframe-stop-codons 0 \
 --unique-genes-only \
 --rem-genes-without-start-and-stop-codon \
 --rem-all-incompletes \
 --get-fasta-without-introns \
 --get-protein-fasta \
 --create-gff3 \
 -p orthDB_filtered \
 -O /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/gFACs/ \
 /staton/projects/blueberry_fruit_development/annotation_20May/3_braker/braker_plant_proteins/braker/augustus.hints.gff3
```