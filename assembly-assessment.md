Two assemblies:     
* HiRise from dovetail 
```txt
The number of contigs is 107
The total length of the contigs is 582,669,857
The number of Ns is 90150
N50: 47,393,601
L50: 6
N90: 41,317,020
L50: 11
12 main chromosomes: 565,652,737 (97.07%)
```
* New assembly with HiC scaffolding rerun
```txt
The number of contigs is 228
The total length of the contigs is 582,769,908
The number of Ns is 190201
N50: 48,596,418
L50: 6
N90: 41,545,628
L50: 11
12 main chromosomes: 579,161,539 (99.38%)
```

#### Check the quality of main chromosomes from two assemblies
1. mapping pacbio reads
```txt
HiRise version:
#13550055 + 0 in total (QC-passed reads + QC-failed reads)
#2982681 + 0 secondary
#6825468 + 0 supplementary
#0 + 0 duplicates
#13213567 + 0 mapped (97.52% : N/A)

New version:
13161136 + 0 in total (QC-passed reads + QC-failed reads)
2888003 + 0 secondary
6531227 + 0 supplementary
0 + 0 duplicates
12824982 + 0 mapped (97.45% : N/A)
```
2. mapping berry mRNA RNAseq reads
```txt
HiRise version:
  18854662 (100.00%) were paired; of these:
    7905648 (41.93%) aligned concordantly exactly 1 time
    1938832 (10.28%) aligned concordantly >1 times
    ----
    9010182 pairs aligned concordantly 0 times; of these:
      664068 (7.37%) aligned discordantly 1 time
    ----
    8346114 pairs aligned 0 times concordantly or discordantly; of these:
        3890995 (23.31%) aligned exactly 1 time
        1325910 (7.94%) aligned >1 times
69.57% overall alignment rate

New version:
18854662 reads; of these:
  18854662 (100.00%) were paired; of these:
    7809784 (41.42%) aligned concordantly exactly 1 time
    2056272 (10.91%) aligned concordantly >1 times
    ----
    8988606 pairs aligned concordantly 0 times; of these:
      656468 (7.30%) aligned discordantly 1 time
    ----
    8332138 pairs aligned 0 times concordantly or discordantly; of these:
      16664276 mates make up the pairs; of these:
        3857513 (23.15%) aligned exactly 1 time
        1391802 (8.35%) aligned >1 times
69.73% overall alignment rate
```
3. HiC reads
```txt
HiRise version:
CATEGORY	PCT_PF_READS_ALIGNED
FIRST_OF_PAIR	0.979634
SECOND_OF_PAIR	0.97727
PAIR	0.978452

New version:	
FIRST_OF_PAIR	0.979258
SECOND_OF_PAIR	0.976907
PAIR	0.978082
```