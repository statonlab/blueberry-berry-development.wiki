### Diploid genome
`/staton/projects/blueberry_fruit_development/scaffold/contigs`     
`Blueberry_50X_longmem.contigs.arrow_rd2_pilon.fasta` - contig level diploid assembly     
`Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered.fasta` - diploid after filtering out mt/cpDNA       
`organelle_contigs.fasta` - contigs of cp/mtDNA

### Haploid genome
* Purged primary assembly          
`/staton/projects/blueberry_fruit_development/Vdarrowii`     
`Blueberry_50X_longmem.purged.fa` - contig level haploid primary assembly       
`Vdarrowii_genome.v1.1.fasta` - HiC_HiRise chromosome level haploid primary assembly       
`Vdarrowii_genome.v1.2.fasta` - chromosome level haploid primary assembly with scaffolds renamed and redirected to match Vcorymbosum chromosome order. (CoGe ID: id59918)       
`Vdarrowii_genome.v1.2.fasta.masked` - masked v1.2 genome. The file is move into `Lorean_Sep20` for running annotation pipeline.        
* Purged haplotigs assembly
`/staton/projects/blueberry_fruit_development/scaffold/analysis_Feb2020/5_purge_dup/Blueberry_50X_longmem.contigs.arrow_rd2_pilon_filtered/seqs/Blueberry_50X_longmem.hap.fa` - contig level haplotigs assembly          
`/staton/projects/blueberry_fruit_development/scaffold/HiRise_hap2_06192020/HiRise/final_assembly.fasta` - HiC_HiRise chromosome level haplotigs assembly, missing 100 Mb filtered by mistake. 
`/staton/projects/blueberry_fruit_development/scaffold/analysis_Jun2020/2_3dDNA/chicago_purged.FINAL.fasta` - HiC chromosome level haplotigs assembly, adding 100 Mb.        
`/staton/projects/blueberry_fruit_development/Vdarrowii/Vdarrowii_genome.v2.1.fasta` - HiC chromosome level haplotigs assembly, fixed scaffold13.          
`/staton/projects/blueberry_fruit_development/annotation_20July/`       
`rename/Vdarrowii_genome.v2.2.fasta` - chromosome level haplotigs assembly, follow primary synteny direction.         
`rename/Vdarrowii_genome.v2.3.fasta` - chromosome level haplotigs assembly, rename after primary order. (CoGe Id: id59919)         
`repeatMask/Vdarrowii_genome.v2.3.fasta.masked` - masked v2.3 genome.      
* Final genome assembly
`/staton/projects/blueberry_fruit_development/Vdarrowii` genome fasta files are stored.      
`Vdarrowii_genome.v1.3.fasta` - include mitochondria and chloroplast contigs, previous extracted from the draft contigs.  
`Vdarrowii_genome.v2.4.fasta` - chromosome header changed. Same sequences as v2.3.


