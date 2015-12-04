
This page outlines the steps taken to perform compression of the datasets.

## Approaches

* Illumina 8-bin

* GeneCodeq with set of variants from 1000 Genomes project

* GeneCodeq with no additional variants

* GeneCodeq, with pre-applied Illumina 8-bin quantisation (and variants from 1000 Genomes project)

* GeneCodeq, with pre-applied PB=2 pblock (and variants from 1000 Genomes project)

* GeneCodeq, with pre-applied PB=4 pblock (and variants from 1000 Genomes project)

* Quartz

* Quartz, with a corpus derived from hs37d5

* Quartz, with pre-applied Illumina 8-bin 

* Leon

* PBlock

* RBlock

* QVZ

* Qualcomp

## Reporting bits/QS (bits per quality score)

After applying compression approaches above, quality scores are extracted out of fastq files and then compressed using three different lossless compressors: bzip2, 7-zip and gzip. 
### Extracting quality scores

### Compression
* bzip2
* 7-zip (PPMd mode)
* gzip

