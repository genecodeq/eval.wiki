To apply GeneCodeq to the sample datasets, follow this guide.

### Download GeneCodeq
Binaries:
* Ubuntu 14.04 distribution
* CentOS 6
* other linux distributions...
* MacOS
* Windows 64

Corpus database [corpus.tar.gz](http://www.petagene.com/eval/genecodeq/corpus.tar.gz) for the human genome, available from this [link](http://www.petagene.com/eval/genecodeq/corpus.tar.gz). Please note that this is a 21 GiB file.

Unpacking corpus.tar.gz will result in the following files:

| file name     | description   |
| ------------- |-------------|
| hs37d5.seq      | placeholder file |
| hs37d5.seq.2bit | 2-bit encoded version of hs37d5.fa, but only including human chromosomes (excludes non-human regions) |
| hs37d5.seq.Nidx | marks regions of Ns as start position and length (as 2-bit encoding discards Ns) |
| hs37d5.seqidx	| start position of each chromosome |
| hs37d5.seq.idx.32 | an index for hs37d5.seq.2bit |
| 1kGenomeProjectT16.vcf | set of variants derived from 1000 Genomes Project with minimum frequency (h) of 16 |

These files are required in order to run GeneCodeq.

### System requirements
A system with at least 32GB of RAM is required for running the GeneCodeq binary.

### Quick guide

Download the binary and the human genome corpus database. 

To apply GeneCodeq on fastq files using the list of know variants provided with the corpus (1kGenomeProjectT16.vcf) use the following command:

` > genecodeq -r /path/to/hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -i in.fastq.gz -o out.fastq.gz`

To apply GeneCodeq on fastq files using no additional variants, use the following command:

` > genecodeq -r /path/to/hs37d5.seq -i in.fastq -o out.fastq`

To operate on sam/bam files, you can use commands given below:

` > genecodeq -r /path/to/hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -i in.sam -o out.sam`

` > genecodeq -r /path/to/hs37d5.seq -i in.sam.gz -o out.sam.gz`

` > samtools view -h in.bam | genecodeq -r hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -t SAM | samtools view -b - -o out.bam`
