The genome duplication analysis is stored in `/staton/projects/blueberry_fruit_development/WGD_Oct20/`.       

### all to all BLAST
Run BLASTP using the primary protein sequences from the selected species. 
```bash
mkdir 1_massBlast
cd 1_massBlast

nohup /staton/software/ncbi-blast-2.10.0+/bin/blastp -query ../species/Vdarrowii_genome1.2.protein.fasta -db ../species/Vdarrowii_db -out ./Vdarrowii.blast -evalue 1e-10 -outfmt 6 -max_target_seqs 5 &
# sugar beet
nohup /staton/software/ncbi-blast-2.10.0+/bin/blastp -query ../species/Bvulgaris_548_EL10_1.0.protein.fasta -db ../species/Bvulgaris_db -out ./Bvulgaris.blast -evalue 1e-10 -outfmt 6 -max_target_seqs 5 &
# carrot
nohup /staton/software/ncbi-blast-2.10.0+/bin/blastp -query ../species/Dcarota_388_v2.0.protein.fasta -db ../species/Dcarota_db -out ./Dcarota.blast -evalue 1e-10 -outfmt 6 -max_target_seqs 5 &
# sunflower
nohup /staton/software/ncbi-blast-2.10.0+/bin/blastp -query ../species/Hannuus_494_r1.2.protein.fasta -db ../species/Hannuus_db -out ./Hannuus.blast -evalue 1e-10 -outfmt 6 -max_target_seqs 5 &
# lettuce 
nohup /staton/software/ncbi-blast-2.10.0+/bin/blastp -query ../species/Lsativa_467_v5.protein.fasta -db ../species/Lsativa_db -out ./Lsativa.blast -evalue 1e-10 -outfmt 6 -max_target_seqs 5 &
```
### Nnucifera control BLAST
Lotus genome N.nucifera is used as an outgroup species for all eudicots. 
```bash
for d in /staton/projects/blueberry_fruit_development/WGD_Oct20/species/*protein.fasta
do
	base=$(basename $d | sed 's/.protein.fasta//g')
	out_tsv=${base}_Nnu.tsv

	echo "db $db"

	/staton/software/ncbi-blast-2.10.0+/bin/blastp -query $d -db ../species/Nnucifera_db -out ./$out_tsv -evalue 1e-10 -outfmt 6 -max_target_seqs 5 &
done
```
### Compute duplication genes
Using the DupGene_finder pipeline: https://github.com/qiao-xin/DupGen_finder

1. identify duplicated gene pairs
```bash
cd /staton/projects/blueberry_fruit_development/WGD_Oct20/2_GeneDup
/staton/software/DupGen_finder/DupGen_finder-unique.pl -i data -t Vcorymbosum -c Nnu -o results
# -i data directory should contain all blast results
# -t query species -c control species
```

### calculate Ka Ks
Need to load dependencies
```bash
conda activate feelnc # include perl and bioperl
spack load mafft
export PATH=$PATH:/staton/software/KaKs_Calculator2.0/bin/Linux
export PATH=$PATH:/staton/software/pal2nal.v14
```
Compute Ka Ks 
```bash
cd /staton/projects/blueberry_fruit_development/WGD_Oct20/Scripts_for_GB/calculate_Ka_Ks_pipeline
# The job has to run in the directory containing all perl scripts, otherwise it will report error no such file...adding the PATH into environment doesn't help. 

nohup perl calculate_Ka_Ks_pipe.pl -d ../../species/Vdarrowii_genome1.2.transcript.fasta -g ../../2_GeneDup/results/Vdarrowii.wgd.pairs-unique -o ../../3_KaKs/Vdarrowii.wgd.kaks &
```
### fit the Ks into Gaussian mixture model
The first two steps are using perl scripts, and the third step is using python script
```bash
cd /staton/projects/blueberry_fruit_development/WGD_Oct20/3_KaKs
mv ../2_GeneDup/results/Vdarrowii.collinearity .
perl ../Scripts_for_GB/identify_Ks_peaks_by_fitting_GMM/add_ka_ks_to_collinearity_file.pl Vdarrowii

perl ../Scripts_for_GB/identify_Ks_peaks_by_fitting_GMM/compute_ks_for_synteny_blocks.pl Vdarrowii.collinearity.kaks

conda activate pbconda # this environment has pandas, scipy, matplotlib and sklearn
# from the histogram, it looks like three peaks for Vdarrowii so set the mixture number as 3 
python ../Scripts_for_GB/identify_Ks_peaks_by_fitting_GMM/plot_syntenic_blocks_ks_distri.py Vda.synteny.blocks.ks.info 3 Vda
```