Files stored in `/staton/projects/blueberry_fruit_development/Vdarrowii/GDV_sub`.    

I would like to put fasta and gff files before removing terminal Ns, to be consistent with the masked genome and repeats.

### Get repeats fasta file
```bash
# primary genome
/staton/software/bedtools2/bin/bedtools getfasta -fi Vdarrowii_genome.v1.2.fasta -bed Vdarrowii_genome.v1.2.fasta.masked.gff3 -fo Vdarrowii_genome.v1.2.repeats.fasta -name -s
# secondary genome
/staton/software/bedtools2/bin/bedtools getfasta -fi Vdarrowii_genome.v2.4.fasta -bed Vdarrowii_genome.v2.4.fasta.masked.gff3 -fo Vdarrowii_genome.v2.4.repeats.fasta -name -s
```

