Files stored in `/staton/projects/blueberry_fruit_development/Vdarrowii/GDV_sub`.    

I would like to put fasta and gff files before removing terminal Ns, to be consistent with the masked genome and repeats.

### Get repeats fasta file
```bash
# primary genome
/staton/software/bedtools2/bin/bedtools getfasta -fi Vdarrowii_genome.v1.2.fasta -bed Vdarrowii_genome.v1.2.fasta.masked.gff3 -fo Vdarrowii_genome.v1.2.repeats.fasta -name -s
# secondary genome
/staton/software/bedtools2/bin/bedtools getfasta -fi Vdarrowii_genome.v2.4.fasta -bed Vdarrowii_genome.v2.4.fasta.masked.gff3 -fo Vdarrowii_genome.v2.4.repeats.fasta -name -s
```

### Files in the uploaded folder:
```shell
Vdarrowii_genome.v1.2.CDS.fasta # gene CDS fasta for primary haplotype
Vdarrowii_genome.v1.2.fasta # genome assembly fasta for primary haplotype
Vdarrowii_genome.v1.2.fasta.masked # repeat masked genome assembly for primary haplotype
Vdarrowii_genome.v1.2.fasta.masked.gff3 # repeats gff for primary haplotype
Vdarrowii_genome.v1.2.gene.gff3 # gene gff for primary haplotype
Vdarrowii_genome.v1.2.genes.fasta # gene sequence fasta for primary haplotype
Vdarrowii_genome.v1.2.protein.fasta # protein sequence fasta for primary haplotype
Vdarrowii_genome.v1.2.repeats.fasta # repeat sequence fasta for primary haplotype
Vdarrowii_genome.v2.4.CDS.fasta # gene CDS fasta for secondary haplotype
Vdarrowii_genome.v2.4.fasta # genome assembly fasta for secondary haplotype
Vdarrowii_genome.v2.4.fasta.masked # repeat masked genome assembly for secondary haplotype
Vdarrowii_genome.v2.4.fasta.masked.gff3 # repeat gff for secondary haplotype
Vdarrowii_genome.v2.4.gene.gff3 # gene gff for secondary haplotype
Vdarrowii_genome.v2.4.genes.fasta # gene sequence fasta for secondary haplotype
Vdarrowii_genome.v2.4.protein.fasta # protein sequence fasta for secondary haplotype
Vdarrowii_genome.v2.4.repeats.fasta # repeat sequence fasta for secondary haplotype
Vdarrowii_info.docx # Species information and methods for genome assembly and annotation
```