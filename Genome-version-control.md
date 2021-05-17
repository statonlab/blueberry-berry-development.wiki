### Diploid genome
`/staton/projects/blueberry_fruit_development/v0/scaffold/contigs`     
`Blueberry_50X_longmem.contigs.arrow_rd2_pilon.fasta` - contig level diploid assembly     
`Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered.fasta` - diploid after filtering out mt/cpDNA       
`organelle_contigs.fasta` - contigs of cp/mtDNA

### Haploid genome
* Purged primary assembly          
`/staton/projects/blueberry_fruit_development/Vdarrowii`     
`Blueberry_50X_longmem.purged.fa` - contig level haploid primary assembly       
`Vdarrowii_genome.v1.1.fasta` - HiC_HiRise chromosome level haploid primary assembly       
`Vdarrowii_genome.v1.2.fasta` - chromosome level haploid primary assembly with scaffolds renamed and redirected to match Vcorymbosum chromosome order. (CoGe ID: id59918)       
`/staton/projects/blueberry_fruit_development/v1/annotation_20May/1_repeatMask/v1.2_mask/Vdarrowii_genome.v1.2.fasta.masked` - masked v1.2 genome. The gff and stats files are also in the save directory.
        
* Purged haplotigs assembly
`/staton/projects/blueberry_fruit_development/v0/scaffold/analysis_Feb2020/5_purge_dup/Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered/seqs/Blueberry_50X_longmem.hap.fa` - contig level haplotigs assembly          
`/staton/projects/blueberry_fruit_development/v0/scaffold/HiRise_hap2_06192020/HiRise/final_assembly.fasta` - HiC_HiRise chromosome level haplotigs assembly, missing 100 Mb filtered by mistake. 
`/staton/projects/blueberry_fruit_development/v0/scaffold/analysis_Jun2020/2_3dDNA/chicago_purged.FINAL.fasta` - HiC chromosome level haplotigs assembly, adding 100 Mb.        
`/staton/projects/blueberry_fruit_development/Vdarrowii/Vdarrowii_genome.v2.1.fasta` - HiC chromosome level haplotigs assembly, fixed scaffold13.          
`/staton/projects/blueberry_fruit_development/v2/annotation_20July/` stores the annotation files.      
`rename/Vdarrowii_genome.v2.2.fasta` - chromosome level haplotigs assembly, follow primary synteny direction.         
`rename/Vdarrowii_genome.v2.3.fasta` - chromosome level haplotigs assembly, rename after primary order. (CoGe Id: id59919)         
`repeatMask/Vdarrowii_genome.v2.3.fasta.masked` - masked v2.3 genome.      
* Final genome assembly
`/staton/projects/blueberry_fruit_development/Vdarrowii` genome fasta files are stored.      
`Vdarrowii_genome.v1.3.fasta` - include mitochondria and chloroplast contigs, previous extracted from the draft contigs.  
`Vdarrowii_genome.v2.4.fasta` - chromosome header changed. Same sequences as v2.3.

### Genome assemblies submitted to NCBI
* Primary genome assembly v1.2 and secondary assembly v2.4 submitted in the same biosample ID with different bioprojects.     
* Only primary genome annotation `Vdarrowii_genome.v1.2.gene.sqn` file submitted through NCBI from directory `/staton/projects/blueberry_fruit_development/Vdarrowii/ncbi_sub`. GFF3 files of gene annotation and repeats were uploaded on this repo https://github.com/statonlab/blueberry-berry-development/tree/master/annotation.



