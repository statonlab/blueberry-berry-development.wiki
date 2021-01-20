Gene models and transcript sequences are in the correct length to calculate ka/ks. We use the protein sequences to reannotate the longest haplotype. 

```bash
conda activate braker
nohup /staton/software/ProtHint/bin/prothint.py /staton/projects/blueberry_fruit_development/Vcorymbosum/Vcorymbosum_chr1-12.fasta /staton/projects/blueberry_fruit_development/Vcorymbosum/Vcorymbosum_chr1-12.proteins.fasta --threads 20 &
```