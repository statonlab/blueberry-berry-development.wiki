Taking the raw subread.bam Isoseq reads, filtering transcripts. Results are stored in `/staton/projects/blueberry_fruit_development/analysis/6_Isoseq_filter`

### consensus subreads
```bash
nohup ccs ../../raw_data/IsoSeq/demultiplexed/1-Resub.C0xf11.subreads.bam 1-ccs.bam --min-rq 0.9 &
```
### lima remove adapters
```bash
lima 1-ccs.bam ../../raw_data/adapters/primer.fasta 1.fl.bam --isoseq --peek-guess
```
### refine
```bash
isoseq3 refine 1.fl.P5--P3.bam ../../raw_data/adapters/primer.fasta 1.flnc.bam
```
### cluster consensus
```bash
isoseq3 cluster 1.flnc.bam 1.cluster.unpolished.bam --verbose
```
### map cluster reads to reference genome
```bash
pbmm2 align 1.cluster.unpolished.bam reference.fasta 1.aligned.sorted.bam --preset ISOSEQ --sort
```