
### Run gFACs
```bash
spack load perl-bioperl
perl /staton/software/gFACs-master/gFACs.pl \
 -f braker_2.05_gff3 \
 --statistics \
 --min-CDS-size 100 \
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
### Run EnTAP
1. config databases
```bash
cd /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/enTAP
spack load diamond
which diamond # get the complete path to diamond execute and put it into entap_config.ini

ln -s /staton/projects/green_ash_genome/version_1/1.2/analysis/4_BRAKER_filter/2_enTAP/uniprot_sprot.fasta
ln -s /staton/projects/green_ash_genome/version_1/1.2/analysis/4_BRAKER_filter/2_enTAP/uniprot_trembl_plants.fasta
ln -s /staton/software/EnTAP-v0.9.1-beta/eggnog_proteins.fa
ln -s /staton/projects/green_ash_genome/version_1/1.2/analysis/4_BRAKER_filter/2_enTAP/refseq_plant.fasta

/staton/software/EnTAP-v0.10.5-beta/EnTAP --config \
-d ./eggnog_proteins.fa \
-d ./refseq_plant.fasta \
-d ./uniprot_sprot.fasta \
-d ./uniprot_trembl_plants.fasta \
--out-dir /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/enTAP
```
It will create a `bin/` and a `databases/` directories storing the database files.

2. Run EnTAP
First, edit the `entap_config.ini` file to correct complete path of entap_database.bin, eggnog.db, and eggnog_proteins.dmnd, generated during configuration step.
```bash
nohup /staton/software/EnTAP-v0.10.5-beta/EnTAP \
	--runN \
	-i /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/gFACs/orthDB_filtered_genes.fasta \
	-d /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/enTAP/bin/uniprot_sprot.dmnd \
	-d /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/enTAP/bin/uniprot_trembl_plants.dmnd \
	-d /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/enTAP/bin/refseq_plant.dmnd \
	-t 8 &
```
**Attention!!** The default ontology search will assign `L=1` GO terms. And it will generate final results as lvl1.tsv. To print all GO levels, need to set `level=0` in the config.int or adding flag `--level 0` in the command. 

### Rerun gFACs taking enTAP results
```bash
spack load perl-bioperl
nohup perl /staton/software/gFACs-master/gFACs.pl \
 -f gFACs_gene_table \
 --statistics \
 --fasta /staton/projects/blueberry_fruit_development/annotation_20May/1_repeatMask/Vdarrowii_genome.v1.2.fasta.masked \
 --entap-annotation /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/enTAP/entap_outfiles/final_results/final_annotations_no_contam_lvl1.tsv \
 --annotated-all-genes-only \
 --get-fasta-without-introns \
 --get-protein-fasta \
 --create-gff3 \
 -O /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/enTAP_gFACs \
 /staton/projects/blueberry_fruit_development/annotation_20May/4_braker_filter/gFACs/gFACs_filtered_gene_table.txt
```