
This page outlines the steps taken to perform compression of the datasets.

### Other approaches

* Illumina 8-bin

Code for applying Illumina 8-bin is available in the github repository (il8b.cpp)

Compile using gcc with the following command:

`g++ il8b.cpp -o il8b`

Perform il8b quantisation using the following command:

`il8b convert in.fastq -o out.fastq`

* PBlock

Code for applying P-Block is available in the github repository (pblock.cpp)

Compile using gcc with the following command:

`g++ pblock.cpp -o pblock`

Perform P-Block (P=2) on a fastq file using the following command:

`pblock /path/to/in.fastq 4 > /path/to/out.fastq`

For P-Block P=4, use the following command:

`pblock /path/to/in.fastq 8 > /path/to/out.fastq`

* RBlock

Code for applying R-Block is available in the github repository (rblock.cpp)

Compile using gcc with the following command:

`g++ rblock.cpp -o rblock`

Perform R-Block (R=1.10) on a fastq file using the following command:

`rblock /path/to/in.fastq 1.10 > /path/to/out.fastq`

For R-Block (R=1.15), use the following command:

`rblock /path/to/in.fastq 1.15 > /path/to/out.fastq`

* Quartz

Quartz [binaries](http://yunwilliamyu.net/quartz/quartz-bin-0.1.1.tar.bz2) were downloaded from the Quartz [homepage](http://groups.csail.mit.edu/cb/quartz/). Follow instructions on the homepage to download the corpus dictionaries. Please note the memory system requirements!
Once the setup is ready, run command:

`quartz dec200.bin.sorted 'S' 8 0 in.fastq`

* Quartz, with a corpus derived from hs37d5

Download and unpack the corpus from the following [link](http://www.petagene.com/eval/genecodeq/hs37d5.bin.sorted.gz): 

Use the new corpus with quartz:

`quartz /path/to/dec200.bin.sorted 'Q' 16 0 in.fastq`

* Quartz, with pre-applied Illumina 8-bin 

1. Apply Illumina 8-bin:

`il8b convert in.fastq -o in.il8b.fastq`

1. Apply quartz:

`quartz /path/to/dec200.bin.sorted 'Q' 16 0 in.il8b.fastq`

* Leon

Download Leon 1.0.0 source code from the GATB [homepage](http://www.gatb.fr/sources-url/). Follow the package instructions to build the codebase. In order to assess the impact of lossy compression of quality scores in genotyping, compression is followed by decompression to extract the sequence information.

`leon -file /path/to/in.fastq -c -nb-cores 8`

`leon -file /path/to/in.fastq.leon -d`

*NB*: Make sure that your fastq file doesn't have multiple '.' characters in the filename. E.g. `SRR622461_1.filt.fastq` will *not* decompress correctly whereas a renamed version `SRR622461_1_filt.fastq` will do.

* QVZ

* Qualcomp

### GeneCodeq

You need to download and unpack the the GeneCodeq [corpus](http://www.petagene.com/eval/genecodeq/corpus.tar.gz). See [GeneCodeqGuide] for more details.
* GeneCodeq with set of variants from 1000 Genomes project

`> genecodeq -r /path/to/hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -i in.fastq -o out.fastq`

* GeneCodeq with no additional variants

`> genecodeq -r /path/to/hs37d5.seq -i in.fastq -o out.fastq`

* GeneCodeq, with pre-applied Illumina 8-bin quantisation (and variants from 1000 Genomes project)



* GeneCodeq, with pre-applied PB=2 pblock (and variants from 1000 Genomes project)

* GeneCodeq, with pre-applied PB=4 pblock (and variants from 1000 Genomes project)

## Reporting bits/QS (bits per quality score)

After applying compression approaches above, quality scores are extracted out of fastq files and then compressed using three different lossless compressors: bzip2, 7-zip and gzip. 
### Extracting quality scores

### Compression
* bzip2

* 7-zip (PPMd mode)

`7z a -m0=PPMd SRR622461.filt.leon.fastq.QS.ppmd SRR622461.filt.leon.fastq.QS`

* gzip

