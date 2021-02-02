Working directory `/staton/projects/blueberry_fruit_development/analysis_orthogroup_Jan2021`

Use all proteins (128k) from V.corymbosum and all proteins (60k) from V.darrowii.

```bash
mkdir Vacc_proteins
cd Vacc_proteins
ln -s /staton/projects/blueberry_fruit_development/Vcorymbosum/V_corymbosum_Draper_v1.0-proteins-nameTruncated.fasta
ln -s /staton/projects/blueberry_fruit_development/Vdarrowii/Vdarrowii_all_proteins.fasta
```

Run orthofinder
```bash
/staton/software/OrthoFinder/orthofinder -f Vacc_proteins/ -t 30 &
```
Results are saved in the default output folder `/staton/projects/blueberry_fruit_development/analysis_orthogroup_Jan2021/Vacc_proteins/OrthoFinder`. 