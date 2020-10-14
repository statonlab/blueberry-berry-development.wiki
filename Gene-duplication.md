### all to all BLAST

### Nnucifera control BLAST

### Compute duplication genes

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