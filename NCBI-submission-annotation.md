### Convert gff file to NCBI required file format
Get `table2asn` from the site: ftp://ftp.ncbi.nih.gov/toolbox/ncbi_tools/converters/by_program/table2asn_GFF/.
Pick the Linux version and download. There is no installation step, unzip the file and change it to executable mode.
```bash
chmod -x table2asn_GFF
```
And it is ready to use.

Go to https://submit.ncbi.nlm.nih.gov/genbank/template/submission/ and fill in the form to create a `template.sbt` file. This should include the information of the same biosample and bioproject created for the genome.

Run the table2asn program:
```bash
cd /staton/projects/blueberry_fruit_development/Vdarrowii/ncbi_sub
## convert primary genome annotation
mv template.sbt template.hap1.sbt
/staton/software/table2asn_GFF -M n -J -c w -euk -t template.hap1.sbt -gaps-min 10 -l proximity-ligation -gaps-unknown 100 -locus-tag-prefix Vadar -j "[organism=Vaccinium darrowii]" -i ../Vdarrowii_genome.v1.4.fasta -f ../Vdarrowii_genome.v1.4.gene_split_genes_acrossGap.gff3 -o 20210606/Vdarrowii_genome.v1.4.gene.sqn
```
NCBI only accepts the primary genome annotation, to reduce confusion. The secondary genome annotation was uploaded in this github repo. 

Output .sqn file will be used to submit to NCBI
