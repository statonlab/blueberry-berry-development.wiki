Align the HiRise assembly with the latest V.corymbosum genome. 

### Repeat masking the HiRise assembly
* Run [repeatmodeler and repeatmasker](https://github.com/mestato/statonlabprivate/wiki/V.darrowii-genome-annotation/) 

Hard mask - turn the repeats into Ns.        
Soft mask - turn the repeats into lowercase.     
Hard mask genome for synteny analysis

### Extract V.croymbosum haploid genome
The tetraploid ['Drapper' genome](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6423372/) contains 48 chromosomes which were ordered by size, not by the haploid set. So the scaffold1-12 is not a haploid set. The correct haploid set was obtained from one of the authors as:
```text
lcl|VaccDscaff1
lcl|VaccDscaff2
lcl|VaccDscaff4
lcl|VaccDscaff6
lcl|VaccDscaff7
lcl|VaccDscaff11
lcl|VaccDscaff12
lcl|VaccDscaff13
lcl|VaccDscaff17
lcl|VaccDscaff20
lcl|VaccDscaff21
lcl|VaccDscaff22
```
Remove the `lcl|` in the fasta file because in the annotation gff file, chromosome name doesn't include it. 
The corresponding chromosomes were also extracted from the gff file.

### SynMap
Use the CoGe SynMap to compare the haploid Vcorymbosum and hard mask Vdarrowii. To use CoGe tools, I created a CyVerse account to upload my own genome files and gff. It requires at least one genome have CDS, provided by the annotation file. Here I used the V.corymbosum genome and gff as CDS and the hard masked V.darrowii. 

The results are shown in a scatter plot. I downloaded the `DAGChainer Output` to create a circos plot for better visualization. 

Use this python script to extract all the links
```python
"""
This program take the results from synmap to generate the correct format for circos
"""

import sys
file_in = sys.argv[1]
output = sys.argv[2]

with open(file_in) as f, open(output,"w") as out:
    for line in f:
        if line.startswith("#"):
            continue
        else:
            genome2 = line.strip("\n").split("\t")[1]
            genome1 = line.strip("\n").split("\t")[5]
            first_coor = genome1.split("||")
            second_coor = genome2.split("||")
            identity = float(first_coor[8])
            if identity > 0:
                color = first_coor[0].replace("VaccDscaff", "color=chr")
                out.write(first_coor[0] + "\t" + first_coor[1] + "\t" + first_coor[2] + "\t" +
                second_coor[0] + "\t" + second_coor[1]+ "\t" + second_coor[2] + "\t"+
                color + "\n")
```
It can also filter out links by alignment identity if needed. Circos allows 25,000 links as default. 

Two karyotype files with the chromosome information from the two species are created. 

### circos plot
Use the circos installed from spack. IMPORTANT: need to load the latest perl to successfully execute!       
Put all the files in `/staton/projects/blueberry_fruit_development/scaffold/analysis_Apr2020/circos`
```bash
spack load perl@5.30.0%gcc@9.2.0+cpanm+shared+threads arch=linux-rhel8-ivybridge
spack load circos
circos -conf circos_Vc_Vd.conf
```
Change the output file names
```bash
mv circos.svg circos.Vc_chr.Vd.svg
mv circos.png circos.Vc_chr.Vd.png
```
The default link numbers are 25,000. To increase the link limit, in the conf file, add a line
```txt
max_links* = 75000 # the number is the new max links number you want to give the program
```