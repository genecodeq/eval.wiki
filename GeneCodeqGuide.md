To run GeneCodeq, you need to download the binary below and the corpus database.

### Downloads
Binaries:
* Ubuntu 14.04 distribution
* CentOS 6
* other linux distributions...
* MacOS
* Windows 64

Corpus database for the human genome can be downloaded from [here](http://www.petagene.com/eval/genecodeq/corpus.tar.gz). Please note that this is a 21 GiB file.

### System requirements
A system with at least 32GB of RAM is required for running the GeneCodeq binary.

### Quick guide

Download the binary and the human genome corpus database. 

To apply GeneCodeq on fastq files using the list of know variants provided with the corpus (1kGenomeProjectT16.vcf) use the following command:

` > genecodeq -r /path/to/hs37d5.seq -v 1kGenomeProjectT16.vcf -i in.fastq.gz -o out.fastq.gz`

To apply GeneCodeq on fastq files using no additional variants, use the following command:

` > genecodeq -r /path/to/hs37d5.seq -i in.fastq -o out.fastq`

To operate on sam/bam files, you can use commands given below:

` > genecodeq -r /path/to/hs37d5.seq -v 1kGenomeProjectT16.vcf -i in.sam -o out.sam`

` > genecodeq -r /path/to/hs37d5.seq -i in.sam.gz -o out.sam.gz`

` > samtools view -h in.bam | genecodeq -r hs37d5.seq -v 1kGenomeProjectT16.vcf -t SAM | samtools view -b - -o out.bam`
