
This page outlines the steps taken to perform compression of the datasets.

### Applying lossy compression using existing techniques

#### Illumina 8-bin

Code for applying Illumina 8-bin is available in the file [il8b.cpp](../blob/master/src/il8b.cpp)

Compile using gcc with the following command:

`> g++ il8b.cpp -o il8b`

Perform il8b quantisation using the following command:

`> il8b convert in.fastq -o out.fastq`

#### PBlock

Code for applying P-Block is available in the file [pblock.cpp](../blob/master/src/pblock.cpp)

Compile using gcc with the following command:

`> g++ pblock.cpp -o pblock`

Perform P-Block (P=2) on a fastq file using the following command:

`> pblock /path/to/in.fastq 4 > /path/to/out.fastq`

For P-Block P=4, use the following command:

`> pblock /path/to/in.fastq 8 > /path/to/out.fastq`

#### RBlock

Code for applying R-Block is available in file [rblock.cpp](../blob/master/src/rblock.cpp)

Compile using gcc with the following command:

`> g++ rblock.cpp -o rblock`

Perform R-Block (R=1.10) on a fastq file using the following command:

`> rblock /path/to/in.fastq 1.10 > /path/to/out.fastq`

For R-Block (R=1.15), use the following command:

`> rblock /path/to/in.fastq 1.15 > /path/to/out.fastq`

#### Quartz

Quartz [binaries](http://yunwilliamyu.net/quartz/quartz-bin-0.1.1.tar.bz2) were downloaded from the Quartz [homepage](http://groups.csail.mit.edu/cb/quartz/). Follow instructions on the homepage to download the corpus dictionaries. Please note the memory system requirements!

##### Regular quartz

Once the setup is ready, run command:

`> quartz dec200.bin.sorted 'S' 8 0 in.fastq`

##### Quartz, with a corpus derived from hs37d5

Download and unpack the corpus from the following [link](http://www.petagene.com/eval/genecodeq/hs37d5.bin.sorted.gz): 

Using the new corpus with quartz:

`> quartz /path/to/dec200.bin.sorted 'Q' 16 0 in.fastq`

##### Quartz, with pre-applied Illumina 8-bin 

1. Apply Illumina 8-bin: `> il8b convert in.fastq -o in.il8b.fastq`

1. Apply quartz: `> quartz /path/to/dec200.bin.sorted 'Q' 16 0 in.il8b.fastq`

#### Leon

Download Leon 1.0.0 source code from the GATB [homepage](http://www.gatb.fr/sources-url/). Follow the package instructions to build the codebase. In order to assess the impact of lossy compression of quality scores in genotyping, compression is followed by decompression to extract the sequence information.

`> leon -file /path/to/in.fastq -c`

`> leon -file /path/to/in.fastq.leon -d`

**NB**: Make sure that your fastq file doesn't have multiple '.' characters in the filename. E.g. `SRR622461_1.filt.fastq` will **not** decompress correctly whereas a renamed version `SRR622461_1_filt.fastq` will do.

#### QVZ

Download qvz from its [github repository](https://github.com/mikelhernaez/qvz). Unpack and build.

Since qvz will compress quality scores only (and not entire FASTQ files), one needs to extract quality scores from FASTQ files of the dataset. This can be achieved using the following command in Linux systems:

`> awk '!(NR%4)' in.fastq > in.fastq.Q`

The 'QVZ 0.6' results were obtained by using the following qvz compression options:

`> bin/qvz -c 3 -r 0.6 -u in.fastq.qvz.Q in.fastq.Q out.qvz`

Similarly, 'QVZ 0.8' results were obtained using the following:

`> bin/qvz -c 3 -r 0.8 -u in.fastq.qvz.Q in.fastq out.qvz`

Please note that for small files (e.g. files with unpaired reads such as SRR622461.filt.fastq), the qvz tool will fail (segfault) with three clusters (i.e. -c 3). In this case, for these particular files, one cluster is used (i.e. -c 1).

The commands above will output the compressed qvz quality scores to out.qvz and uncompressed quality scores to in.fastq.qvz.Q. For genotyping analysis, the uncompressed file can be used to produce the corresponding qvz fastq files. In order to do this, we need to replace the quality scores in the original fastq file with ones derived by qvz. The tool with source code in [mergeq.cpp](../blob/master/src/mergeq.cpp) can be used for this. Download and compile in gcc using:

`> g++ mergeq.cpp -o mergeq`

Use the `merge` tool in the following way:

`> cat in.fastq.qvz.Q | mergeq in.fastq > out.qvz.fastq`

The output of merge can then be used for mapping and variant calling.

#### Qualcomp

Download the QualComp [package](http://web.stanford.edu/~iochoa/QualComp.tar.gz) from its [homepage](http://web.stanford.edu/~iochoa/QualComp.html). 

To compress fastq files, using r=50 use the following command:

`> runCompress.sh -i in.fastq -r 50`

To compress fastq files, using r=150 use the following command:

`> runCompress.sh -i in.fastq -r 150`

To decompress QualComp files, use the following corresponding commands:

`> runDecompress.sh -p in -r 50`

`> runDecompress.sh -p in -r 150`

### GeneCodeq

You need to download and unpack the the GeneCodeq [corpus](http://www.petagene.com/eval/genecodeq/corpus.tar.gz). See the [GeneCodeq Guide](./GeneCodeqGuide) for more details.
#### GeneCodeq with set of variants from 1000 Genomes project

`> genecodeq -r /path/to/hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -i in.fastq -o out.fastq`

#### GeneCodeq with no additional variants

`> genecodeq -r /path/to/hs37d5.seq -i in.fastq -o out.fastq`

#### GeneCodeq, with pre-applied Illumina 8-bin quantisation (and variants from 1000 Genomes project)

1. Apply Illumina 8-bin: `> il8b convert in.fastq -o in.il8b.fastq`

1. Apply GeneCodeq: `> genecodeq -r /path/to/hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -i in.il8b.fastq -o out.fastq`

#### GeneCodeq, with pre-applied PB=2 pblock (and variants from 1000 Genomes project)

1. Apply P-Block: `> pblock in.fastq 4 > in.pb2.fastq`

1. Apply GeneCodeq: `> genecodeq -r /path/to/hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -i in.pb2.fastq -o out.fastq`

#### GeneCodeq, with pre-applied PB=4 pblock (and variants from 1000 Genomes project)

1. Apply P-Block: `> pblock in.fastq 8 > in.pb4.fastq`

1. Apply GeneCodeq: `> genecodeq -r /path/to/hs37d5.seq -v /path/to/1kGenomeProjectT16.vcf -i in.pb4.fastq -o out.fastq`

## Reporting bits/QS (bits per quality score)

After lossy compression approaches above are applied to fastq files, quality scores for each fastq file are extracted out and stored separately. Quality scores are then compressed using three different lossless compressors: bzip2, 7-zip and gzip. This does 

### Extracting quality scores

The source code for the tool that extracts quality scores from fastq/sam files can be found in file [qsxtract.cpp] (../blob/master/src/qsxtract.cpp). Compile it using gcc with the following command:

`> g++ qsxtract.cpp`

Extraction of quality scores is done using the following command:

`> qsxtract /path/to/in.fastq -o /path/to/in.fastq.QS`

The resulting QS file is then compressed using standard compression tools: bzip2, 7-zip and gzip. The bits/QS ratio is then calculated using the following formula:

### Compression

#### bzip2

* bzip2, a block-sorting file compressor.  (Version 1.0.6, 6-Sept-2010.)

Command line:

`> bzip2 in.fastq.QS`

The command above will create a file named `in.fastq.QS.bz2`, which can be used to measure bits/QS `(sizeof(in.fastq.QS.bz2) * 8 / sizeof(in.fastq.QS))`.

#### 7-zip PPMd

* **7-zip**, p7zip Version 9.20, 2010-11-18

Command line:

`> 7z a -m0=PPMd in.fastq.QS.ppmd in.fastq.QS`

The command above will compress `in.fastq.QS` into `in.fastq.QS.ppmd`. The bits/QS rate can be measured using a similar formula to the one reported in bzip2.

#### GZIP

* **gzip**, version 1.6

Command line:

`> gzip in.fastq.QS`

This command produces in.fastq.QS.gz, which can be used to measure file's bits/QS.