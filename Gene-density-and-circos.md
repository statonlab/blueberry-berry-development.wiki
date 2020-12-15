Compute and plot the gene density map using the same approach for [repeat density](https://github.com/statonlab/blueberry-berry-development/wiki/repeats-masking-and-density-ideogram#repeat-density).

Working directory `/staton/projects/blueberry_fruit_development/annotation_20May/7_braker_isoseq_filter/3_enTAP_gFACS/filter_v1`
```bash
# extract the genes on the main chromosomes
grep 'chr1\|chr2\|chr3\|chr4\|chr5\|chr6\|chr7\|chr8\|chr9' Vdarrowii_genome1.2.mRNA_exons.gff3 > Vdarrowii_genome1.2.chro.mRNA_exons.gff3
# run densityMap
perl /staton/software/DensityMap/DensityMap.pl -i Vdarrowii_genome1.2.chro.mRNA_exons.gff -ty 'mRNA=both' -o genes_hap1.svg -ba white -sc 20000 -sh 100
```
Get error
```txt
Use of uninitialized value $chr_size in numeric le (<=) at
	/staton/software/DensityMap/DensityMap.pl line 779 (#1)
```
It worked for the repeat gff3 files then went back to see what information that file have. I found it has a line of chromosome size for every chromosome.
```bash
grep 'sequence-region' ../../../1_repeatMask/Vdarrowii_chr.repeats.gff3

##sequence-region chr1 1 52018833
##sequence-region chr10 1 44567922
##sequence-region chr11 1 47974121
##sequence-region chr12 1 41317020
##sequence-region chr2 1 57595714
##sequence-region chr3 1 47855754
##sequence-region chr4 1 47393601
##sequence-region chr5 1 51067600
##sequence-region chr6 1 45500110
##sequence-region chr7 1 40412137
##sequence-region chr8 1 45083874
##sequence-region chr9 1 44866051
```
So sorted the gene gff3 and add above lines of chromosome sizes in. 
```bash
sort -k1,1V -k4,4n -k5,5rn -k3,3r Vdarrowii_genome1.2.chro.mRNA_exons.gff3 > Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff
# add sequence-region lines by vi
```
Run DensityMap.pl again and this time it worked!
```bash
perl /staton/software/DensityMap/DensityMap.pl -i Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff -ty 'mRNA=both' -o genes_hap1.svg -ba white -sc 20000 -sh 100
```
Output an svg file and density values in a csv file can be used later. It still doesn't generate the density correctly. The chromosome size has to be in the beginning of every chromosome starts.
```bash
grep -w 'chr1' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff > Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr2' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr3' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr4' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr5' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr6' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr7' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr8' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr9' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr10' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr11' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
grep -w 'chr12' Vdarrowii_genome1.2.chro.mRNA_exons.sorted.gff >> Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff
```
Run DensityMap again
```bash
perl /staton/software/DensityMap/DensityMap.pl -i Vdarrowii_genome1.2.chro.fixed.mRNA.sorted.gff -ty 'mRNA=fused' -o genes_hap1.svg -ba white -sc 20000 -sh 100
```
Success! 

Do the same steps for haplotigs assembly. The chromosome size are
```txt
##sequence-region chr13 1 40685161
##sequence-region chr14 1 49086601
##sequence-region chr15 1 37566127
##sequence-region chr16 1 41859363
##sequence-region chr17 1 40323479
##sequence-region chr18 1 39321753
##sequence-region chr19 1 34687227
##sequence-region chr20 1 39882069
##sequence-region chr21 1 35630704
##sequence-region chr22 1 35066529
##sequence-region chr23 1 39885218
##sequence-region chr24 1 37555193
```

### Circos for density map
The circos density map includes multiple layers of information:
 - repeats density (obtained from repeatmasker and DensityMap)
 - gene density (from above steps)
 - small RNA density (from small RNA annotation and DensityMap)
 - GC content (calculate by the python script [GC_window.py](https://github.com/statonlab/blueberry-berry-development/blob/master/scripts/GC_window.py))
 - synteny links (from SynMap DAGChainter output)

Analysis are stored in `/staton/projects/blueberry_fruit_development/analysis_density/`.      
Convert the DensityMap output to a bedgraph format for circos plot using the python script [edit_density.py](https://github.com/statonlab/blueberry-berry-development/blob/master/scripts/edit_density.py).
```bash
mkdir circos
python edit_density.py densityMap/repeats_hap1.csv circos/repeats_hap1.bg
python edit_density.py densityMap/repeats_hap2.csv circos/repeats_hap2.bg
# merge the two haplotigs assembles together
cat circos/repeats_hap* > circos/repeats_all.bg
```
Do the same to genes and small RNAs. Plot circos with all data files. 