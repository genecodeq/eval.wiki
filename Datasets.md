The datasets that have been used for evaluation of GeneCodeq are described below. More details can be found in the supplementary material of the paper.

### SRR622461
This is a NA12878 dataset from 1000 Genomes Project and consists of the following files:
* [SRR622461_1.filt.fastq.gz](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase3/data/NA12878/sequence_read/SRR622461_1.filt.fastq.gz)
* [SRR622461_2.filt.fastq.gz](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase3/data/NA12878/sequence_read/SRR622461_2.filt.fastq.gz)
* [SRR622461.filt.fastq.gz](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase3/data/NA12878/sequence_read/SRR622461.filt.fastq.gz)

### NA12878J
The original dataset from the [Garvan Institute of Medical Research](http://www.garvan.org.au/) consists of the following files:
* [NA12878J_HiSeqX_R1.fastq.gz](https://dnanexus-rnd.s3.amazonaws.com/NA12878-xten/reads/NA12878J_HiSeqX_R1.fastq.gz)
* [NA12878J_HiSeqX_R2.fastq.gz](https://dnanexus-rnd.s3.amazonaws.com/NA12878-xten/reads/NA12878J_HiSeqX_R2.fastq.gz)

However, only chromosome 1 has been used for this study. To extract this chromosome, download the [mapped bam file](https://dnanexus-rnd.s3.amazonaws.com/NA12878-xten/mappings/NA12878J_HiSeqX_R1.bam) and the associated [index file](https://dnanexus-rnd.s3.amazonaws.com/NA12878-xten/mappings/NA12878J_HiSeqX_R1.bam.bai)
and then use the following command to extract chromosome 1: 

`samtools view NA12878J_HiSeqX_R1.bam 1 -b -o NA12878J_HiSeqX_R1.chr1.bam`

To extract fastq files from chromosome 1 of this dataset, the following Picard command was used:

`java -jar -Xmx2048 /path/to/tools/SamToFastq.jar INPUT=NA12878J_HiSeqX_R1.chr1.bam FASTQ=NA12878J_HiSeqX_R1.chr1_1.fastq SECOND_END_FASTQ=NA12878J_HiSeqX_R1.chr1_2.fastq INCLUDE_NON_PF_READS=true VALIDATION_STRINGENCY=SILENT`

### SRR794330
This is a NA19240 dataset from 1000 Genomes Project and consists of the following files:
* [SRR794330_1.filt.fastq.gz](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase3/data/NA19240/sequence_
read/SRR794330_1.filt.fastq.gz)
* [SRR794330_2.filt.fastq.gz](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase3/data/NA19240/sequence_
read/SRR794330_2.filt.fastq.gz)
* [SRR794330.filt.fastq.gz](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase3/data/NA19240/sequence_
read/SRR794330.filt.fastq.gz)