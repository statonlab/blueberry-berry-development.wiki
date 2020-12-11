### read length distribution of raw data

```bash
zcat S_10.clean.fa.gz |awk '$0 ~ ">" {print c; c=0;printf substr($0,2,10) "\t"; } $0 !~ ">" {c+=length($0);} END { print c; }' | sed '/^$/d' | awk '{print $2}' | sort | uniq -c | awk '{print $1,$2}'
```
The most frequent small RNA are 24 bases. 

### Trim raw data
The adaptor is already removed in the clean fasta files. Still provide an adaptor library in case something can be clean out. Only keep the reads in the length between 18nt to 30 nt. 
```bash
# run cutadapt
for f in ../raw_reads/*fa.gz
do
    BASE=$( basename $f | sed 's/.fa.gz//g')
    echo "base $BASE"
    echo "sample $f"
    cutadapt \
        --trim-n \
	-x /staton/projects/peach/USDA_data/siRNA/sRNA_adaptor.fa \
        -m 18 \
        -M 30 \
        -o ./$BASE.trimmed.fasta \
        ./$f \
        >& ./$BASE.log &
done
```
Calculate the read length distribution again
```bash
cat S_10.clean.trimmed.fasta | awk '$0 ~ ">" {print c; c=0;printf substr($0,2,10) "\t"; } $0 !~ ">" {c+=length($0);} END { print c; }' | sed '/^$/d' | awk '{print $2}' | sort | uniq -c | awk '{print $1,$2}'
```
Rename the fasta headers, it kept the fastq headers containing '@' which makes errors during mapping.
```bash
# step one: count read number
grep -c '>' S_10.clean.trimmed.fasta
# get 10990669
# step two: rename headers by number
for i in {1..10990669}; do echo S10_$i; done | paste - <(sed '/^>/d' S_10.clean.trimmed.fasta) | sed -e 's/^/>/' -e 's/\t/\n/' > S_10.clean.trimmed.headerEdit.fasta
```
Do the same thing for all trimmed fasta files. 

### align to rRNA database and remove rRNA reads
```bash
mkdir 2_map_rRNA
cd 2_map_rRNA

spack load /bfqhzcf # load bowtie2

for f1 in ../1_trim/*clean.trimmed.headerEdit.fasta
do
    prefix=$( basename $f1 | sed 's/.clean.trimmed.headerEdit.fasta//g')
    echo "f1 $f1"
    echo "base $prefix"

    bowtie2 \
        -p 1 \
        -x /staton/projects/peach/rRNA/rDNA \
        -p 4 \
	-D 20 \
	-R 3 \
	-N 0 \
	-L 10 \
	-i S,1,0.50 \
	-U $f1 -f \
        -S ./$prefix-bowtie_out.sam \
	--un ./$prefix.not_aligned.fa \
        >& ./$prefix.bowtie2.output &
done
```
### small RNA identification by ShortStack
First, merge all reads for annotation. 
```bash
cat ../2_map_rRNA/*not_aligned.fa > all.fasta
```
Run ShortStack
```bash
mkdir 3_shortStack
cd 3_shortStack
# Load dependencies
spack load bowtie
spack load samtools
spack load /pngals6 # a lastest version perl 
/staton/software/OLD-Feb2020/ShortStack-3.8.5/ShortStack --readfile ../all.fasta --genomefile ../../Vdarrowii/Vdarrowii_genome.v1.2.fasta --outdir results1210 &
```