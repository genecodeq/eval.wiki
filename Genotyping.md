This page outlines the steps taken to perform genotyping.

### Performing mapping to variant calls

To perform mapping to variant calls using [samtools recommended workflows](http://www.htslib.org/workflow/) use the following two scripts:

| script filename | remarks |
| ------------- |-------------|
| [samtools.mapping.variantcalls.bqsr.sh](../blob/master/scripts/samtools.mapping.variantcalls.bqsr.sh) |  |
| [samtools.mapping.variantcalls.nobqsr.sh](../blob/master/scripts/samtools.mapping.variantcalls.nobqsr.sh) | BQSR steps are not performed |

To perform mapping to variant calls using [Gatk best practice guide](https://www.broadinstitute.org/gatk/guide/best-practices.php) use the following two scripts:

| script filename | remarks |
| ------------- |-------------|
| [gatk.mapping.variantcalls.bqsr.sh](../blob/master/scripts/gatk.mapping.variantcalls.bqsr.sh) |  |
| [gatk.mapping.variantcalls.nobqsr.sh](../blob/master/scripts/gatk.mapping.variantcalls.nobqsr.sh) | BQSR steps are not performed |

Before using these scripts, you need to configure them by setting the paths to the required tools:

`TOOLSPATH=/enter/your/path/to/tools`

Alternatively, you can also update the paths to all the used tools:

```
PERL=$TOOLSPATH/perl/perl
BWA=$TOOLSPATH/bwa-0.7.12/bwa
SAMTOOLS=$TOOLSPATH/samtools/samtools
BCFTOOLS=$TOOLSPATH/bcftools/bcftools
VCFUTILS=$TOOLSPATH/vcfutils/vcfutils.pl
GATKPATH=$TOOLSPATH/gatk/GenomeAnalysisTK.jar

JAVA=$TOOLSPATH/java/java

AMREF=$TOOLSPATH/1000genomes/hs37d5.seq
REF=$TOOLSPATH/1000genomes/hs37d5.fa
REFNAME=$TOOLSPATH/1000genomes/hs37d5
INDELMILLS=$TOOLSPATH/variants/Mills_and_1000G_gold_standard.indels.b37.vcf
DBSNP=$TOOLSPATH/variants/dbsnp_138.b37.vcf
```

Please consult the paper for the specific versions of the tools that have been used.

Once all the tools have been configured, you can run mapping to variant calls using the following example command (in this case to SRR622461 reads):

`/path/to/gatk.mapping.variantcalls.bqsr.sh /path/to/SRR622461_1.filt.fastq /path/to/SRR622461_2.filt.fastq /path/to/SRR622461.filt.fastq /path/to/output/dir/ SRR622461 test NA12878`

Running this script will produce the mapping (in BAM format) and vcf files using the Gatk Haplotype caller. Please note that arguments `test` and `NA12878` are optional in the command above. Please consult the scripts for further details.

### Reproducing genotyping results presented in tables

1. Download genotyping [results](http://www.petagene.com/eval/genecodeq/results.tar.gz) and unpack them to a directory e.g. /path/to/results

1. Download the compressed version of the hs37d5 human genome reference from [here](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz).

1. Download the Illumina Platinum set of variants for NA12878 (v7.0) from the following [page](http://www.illumina.com/platinumgenomes/).

1. For the Genome in a Bottle evaluation, download the gold standard from [here](http://www.petagene.com/eval/genecodeq/GIABNIST.vcf.gz).

1. For NA19240 dataset, download the high coverage genotypes from [here](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase3/data/NA19240/cg_data/NA19240_lcl_SRR832874.wgs.COMPLETE_GENOMICS.20130401.snps_indels_svs_meis.high_coverage.genotypes.vcf.gz)

1. Download [genotypeMetrics.cpp](../blob/master/src/genotypeMetrics.cpp) and compile with the following command in gcc:

`g++ -o genotypeMetrics genotypeMetrics.cpp` 


* Table 1 in the main part of the paper (also present in SRR622461.gatk.no.bqsr.gatk.results.txt)

`cd /path/to/results/SRR622461.gatk/no.bqsr/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA12878.vcf SRR622461-orig.no.bqsr.gatk.hc.vcf SRR622461-il8b.no.bqsr.gatk.hc.vcf SRR622461-GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf SRR622461-GeneCodeq.ref-hs37d5.no.bqsr.gatk.hc.vcf SRR622461-il8b.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf SRR622461-pblock_p2.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf SRR622461-pblock_p4.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf SRR622461-quartz.no.bqsr.gatk.hc.vcf SRR622461-quartz.ref-hs37d5.no.bqsr.gatk.hc.vcf SRR622461-il8b.quartz.no.bqsr.gatk.hc.vcf SRR622461-leon.no.bqsr.gatk.hc.vcf SRR622461-pblock_p2.no.bqsr.gatk.hc.vcf SRR622461-pblock_p4.no.bqsr.gatk.hc.vcf SRR622461-rblock.t_110.no.bqsr.gatk.hc.vcf SRR622461-rblock.t_115.no.bqsr.gatk.hc.vcf SRR622461-qvz.c3_06.no.bqsr.gatk.hc.vcf SRR622461-qvz.c3_08.no.bqsr.gatk.hc.vcf SRR622461-qualcomp_r50.no.bqsr.gatk.hc.vcf SRR622461-qualcomp_r150.no.bqsr.gatk.hc.vcf`

* Table 6 in supplementary material (SRR622461.mpileup.no.bqsr.results.txt)

`cd /path/to/results/SRR622461.mpileup/no.bqsr/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA12878.vcf SRR622461-orig.no.bqsr.mpileup.vcf SRR622461-il8b.no.bqsr.mpileup.vcf SRR622461-GeneCodeq.vars-h16.no.bqsr.mpileup.vcf SRR622461-GeneCodeq.ref-hs37d5.no.bqsr.mpileup.vcf SRR622461-il8b.GeneCodeq.vars-h16.no.bqsr.mpileup.vcf SRR622461-pblock_p2.GeneCodeq.vars-h16.no.bqsr.mpileup.vcf SRR622461-pblock_p4.GeneCodeq.vars-h16.no.bqsr.mpileup.vcf SRR622461-quartz.no.bqsr.mpileup.vcf SRR622461-quartz.ref-hs37d5.no.bqsr.mpileup.vcf SRR622461-il8b.quartz.no.bqsr.mpileup.vcf SRR622461-leon.no.bqsr.mpileup.vcf SRR622461-pblock_p2.no.bqsr.mpileup.vcf SRR622461-pblock_p4.no.bqsr.mpileup.vcf SRR622461-rblock.t_110.no.bqsr.mpileup.vcf SRR622461-rblock.t_115.no.bqsr.mpileup.vcf SRR622461-qvz.c3_06.no.bqsr.mpileup.vcf SRR622461-qvz.c3_08.no.bqsr.mpileup.vcf SRR622461-qualcomp_r50.no.bqsr.mpileup.vcf SRR622461-qualcomp_r150.no.bqsr.mpileup.vcf`

* Table 7 in supplementary material (SRR622461.gatk.nobqsr.vs.bqsr.results.txt)

`cd /path/to/results/SRR622461.gatk/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA12878.vcf no.bqsr/SRR622461-orig.no.bqsr.gatk.hc.vcf bqsr/SRR622461-orig.gatk.hc.vcf no.bqsr/SRR622461-il8b.no.bqsr.gatk.hc.vcf bqsr/SRR622461-il8b.gatk.hc.vcf no.bqsr/SRR622461-GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/SRR622461-GeneCodeq.vars-h16.gatk.hc.vcf no.bqsr/SRR622461-GeneCodeq.ref-hs37d5.no.bqsr.gatk.hc.vcf bqsr/SRR622461-GeneCodeq.ref-hs37d5.gatk.hc.vcf no.bqsr/SRR622461-quartz.no.bqsr.gatk.hc.vcf bqsr/SRR622461-quartz.gatk.hc.vcf no.bqsr/SRR622461-quartz.ref-hs37d5.no.bqsr.gatk.hc.vcf bqsr/SRR622461-quartz.ref-hs37d5.gatk.hc.vcf no.bqsr/SRR622461-leon.no.bqsr.gatk.hc.vcf bqsr/SRR622461-leon.bqsr.gatk.hc.vcf no.bqsr/SRR622461-pblock_p4.no.bqsr.gatk.hc.vcf bqsr/SRR622461-pblock_p4.gatk.hc.vcf`

* Table 8 in supplementary material (SRR622461.mpileup.nobqsr.vs.bqsr.results.txt)

`cd /path/to/results/SRR622461.mpileup/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA12878.vcf no.bqsr/SRR622461-orig.no.bqsr.mpileup.vcf bqsr/SRR622461-orig.mpileup.vcf no.bqsr/SRR622461-il8b.no.bqsr.mpileup.vcf bqsr/SRR622461-il8b.mpileup.vcf no.bqsr/SRR622461-GeneCodeq.vars-h16.no.bqsr.mpileup.vcf bqsr/SRR622461-GeneCodeq.vars-h16.mpileup.vcf no.bqsr/SRR622461-GeneCodeq.ref-hs37d5.no.bqsr.mpileup.vcf bqsr/SRR622461-GeneCodeq.ref-hs37d5.mpileup.vcf no.bqsr/SRR622461-quartz.no.bqsr.mpileup.vcf bqsr/SRR622461-quartz.mpileup.vcf no.bqsr/SRR622461-quartz.ref-hs37d5.no.bqsr.mpileup.vcf bqsr/SRR622461-quartz.ref-hs37d5.mpileup.vcf no.bqsr/SRR622461-leon.no.bqsr.mpileup.vcf bqsr/SRR622461-leon.mpileup.vcf no.bqsr/SRR622461-pblock_p4.no.bqsr.mpileup.vcf bqsr/SRR622461-pblock_p4.mpileup.vcf`

* Table 9 in supplementary material (NA12878J-chr1.gatk.nobqsr.vs.bqsr.results.txt)

`cd /path/to/results/NA12878J-chr1.gatk/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA12878.chr1.vcf no.bqsr/NA12878J-orig.no.bqsr.gatk.hc.vcf bqsr/NA12878J-orig.bqsr.gatk.hc.vcf no.bqsr/NA12878J-il8b.no.bqsr.gatk.hc.vcf bqsr/NA12878J-il8b.bqsr.gatk.hc.vcf no.bqsr/NA12878J-GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/NA12878J-GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-GeneCodeq.ref-hs37d5.no.bqsr.gatk.hc.vcf bqsr/NA12878J-GeneCodeq.ref-hs37d5.bqsr.gatk.hc.vcf no.bqsr/NA12878J-il8b.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/NA12878J-il8b.GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p2.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf  bqsr/NA12878J-pblock_p2.GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p4.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/NA12878J-pblock_p4.GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-quartz.no.bqsr.gatk.hc.vcf bqsr/NA12878J-quartz.bqsr.gatk.hc.vcf no.bqsr/NA12878J-quartz.ref-hs37d5.no.bqsr.gatk.hc.vcf bqsr/NA12878J-quartz.ref-hs37d5.bqsr.gatk.hc.vcf no.bqsr/NA12878J-il8b.quartz.no.bqsr.gatk.hc.vcf bqsr/NA12878J-il8b.quartz.bqsr.gatk.hc.vcf bqsr/NA12878J-leon.bqsr.gatk.hc.vcf no.bqsr/NA12878J-leon.no.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p2.no.bqsr.gatk.hc.vcf bqsr/NA12878J-pblock_p2.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p4.no.bqsr.gatk.hc.vcf bqsr/NA12878J-pblock_p4.bqsr.gatk.hc.vcf no.bqsr/NA12878J-rblock_r110.no.bqsr.gatk.hc.vcf bqsr/NA12878J-rblock_r110.bqsr.gatk.hc.vcf no.bqsr/NA12878J-rblock_r115.no.bqsr.gatk.hc.vcf bqsr/NA12878J-rblock_r115.bqsr.gatk.hc.vcf`

* Table 10 in supplementary material (NA12878J-chr1.mpileup.nobqsr.vs.bqsr.results.txt)

`cd /path/to/results/NA12878J-chr1.mpileup/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA12878.chr1.vcf no.bqsr/NA12878J-orig.no.bqsr.mpileup.vcf bqsr/NA12878J-orig.bqsr.mpileup.vcf no.bqsr/NA12878J-il8b.no.bqsr.mpileup.vcf bqsr/NA12878J-il8b.bqsr.mpileup.vcf no.bqsr/NA12878J-GeneCodeq.vars-h16.no.bqsr.mpileup.vcf bqsr/NA12878J-GeneCodeq.vars-h16.bqsr.mpileup.vcf no.bqsr/NA12878J-GeneCodeq.ref-hs37d5.no.bqsr.mpileup.vcf bqsr/NA12878J-GeneCodeq.ref-hs37d5.bqsr.mpileup.vcf no.bqsr/NA12878J-il8b.GeneCodeq.vars-h16.no.bqsr.mpileup.vcf bqsr/NA12878J-il8b.GeneCodeq.vars-h16.bqsr.mpileup.vcf no.bqsr/NA12878J-pblock_p2.GeneCodeq.vars-h16.no.bqsr.mpileup.vcf bqsr/NA12878J-pblock_p2.GeneCodeq.vars-h16.bqsr.mpileup.vcf no.bqsr/NA12878J-pblock_p4.GeneCodeq.vars-h16.no.bqsr.mpileup.vcf bqsr/NA12878J-pblock_p4.GeneCodeq.vars-h16.bqsr.mpileup.vcf no.bqsr/NA12878J-quartz.no.bqsr.mpileup.vcf bqsr/NA12878J-quartz.bqsr.mpileup.vcf no.bqsr/NA12878J-quartz.ref-hs37d5.no.bqsr.mpileup.vcf bqsr/NA12878J-quartz.ref-hs37d5.bqsr.mpileup.vcf no.bqsr/NA12878J-il8b.quartz.no.bqsr.mpileup.vcf bqsr/NA12878J-il8b.quartz.bqsr.mpileup.vcf no.bqsr/NA12878J-pblock_p2.no.bqsr.mpileup.vcf bqsr/NA12878J-pblock_p2.bqsr.mpileup.vcf no.bqsr/NA12878J-pblock_p4.no.bqsr.mpileup.vcf bqsr/NA12878J-pblock_p4.bqsr.mpileup.vcf no.bqsr/NA12878J-rblock_r110.no.bqsr.mpileup.vcf bqsr/NA12878J-rblock_r110.bqsr.mpileup.vcf no.bqsr/NA12878J-rblock_r115.no.bqsr.mpileup.vcf bqsr/NA12878J-rblock_r115.bqsr.mpileup.vcf`

* Table 11 in supplementary material (SRR794330.gatk.nobqsr.vs.bqsr.results.txt)

`cd /path/to/results/SRR794330.gatk/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA19240_lcl_SRR832874.wgs.COMPLETE_GENOMICS.20130401.snps_indels_svs_meis.high_coverage.genotypes.vcf no.bqsr/SRR794330-orig.no.bqsr.gatk.hc.vcf bqsr/SRR794330-orig.gatk.hc.vcf no.bqsr/SRR794330-il8b.no.bqsr.gatk.hc.vcf bqsr/SRR794330-il8b.gatk.hc.vcf no.bqsr/SRR794330-GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/SRR794330-GeneCodeq.vars-h16.gatk.hc.vcf no.bqsr/SRR794330-quartz.no.bqsr.gatk.hc.vcf bqsr/SRR794330-quartz.gatk.hc.vcf`

* Table 12 in supplementary material (SRR794330.mpileup.nobqsr.vs.bqsr.results.txt)

`cd /path/to/results/SRR794330.mpileup/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/NA19240_lcl_SRR832874.wgs.COMPLETE_GENOMICS.20130401.snps_indels_svs_meis.high_coverage.genotypes.vcf no.bqsr/SRR794330-orig.no.bqsr.mpileup.vcf bqsr/SRR794330-orig.mpileup.vcf no.bqsr/SRR794330-il8b.no.bqsr.mpileup.vcf bqsr/SRR794330-il8b.mpileup.vcf no.bqsr/SRR794330-GeneCodeq.vars-h16.no.bqsr.mpileup.vcf bqsr/SRR794330-GeneCodeq.vars-h16.mpileup.vcf no.bqsr/SRR794330-quartz.no.bqsr.mpileup.vcf bqsr/SRR794330-quartz.mpileup.vcf`

* Table 13 in supplementary material (NA12878J-chr1.gatk.nobqsr.vs.bqsr.GIAB.results.txt)

First, one needs to extract chromosome 1 variants from the Genome in a Bottle gold standard (GIABNIST.vcf). That can be done using the following command in Linux systems:

`grep "^1[[:space:]]" /path/to/GIABNIST.vcf > /path/to/GIABNIST.chr1.vcf`

`cd /path/to/results/NA12878J-chr1.gatk/`

`/path/to/genotypeMetrics all /path/to/hs37d5.fa /path/to/GIABNIST.chr1.vcf no.bqsr/NA12878J-orig.no.bqsr.gatk.hc.vcf bqsr/NA12878J-orig.bqsr.gatk.hc.vcf no.bqsr/NA12878J-il8b.no.bqsr.gatk.hc.vcf bqsr/NA12878J-il8b.bqsr.gatk.hc.vcf no.bqsr/NA12878J-GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/NA12878J-GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-GeneCodeq.ref-hs37d5.no.bqsr.gatk.hc.vcf bqsr/NA12878J-GeneCodeq.ref-hs37d5.bqsr.gatk.hc.vcf no.bqsr/NA12878J-il8b.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/NA12878J-il8b.GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p2.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf  bqsr/NA12878J-pblock_p2.GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p4.GeneCodeq.vars-h16.no.bqsr.gatk.hc.vcf bqsr/NA12878J-pblock_p4.GeneCodeq.vars-h16.bqsr.gatk.hc.vcf no.bqsr/NA12878J-quartz.no.bqsr.gatk.hc.vcf bqsr/NA12878J-quartz.bqsr.gatk.hc.vcf no.bqsr/NA12878J-quartz.ref-hs37d5.no.bqsr.gatk.hc.vcf bqsr/NA12878J-quartz.ref-hs37d5.bqsr.gatk.hc.vcf no.bqsr/NA12878J-il8b.quartz.no.bqsr.gatk.hc.vcf bqsr/NA12878J-il8b.quartz.bqsr.gatk.hc.vcf bqsr/NA12878J-leon.bqsr.gatk.hc.vcf no.bqsr/NA12878J-leon.no.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p2.no.bqsr.gatk.hc.vcf bqsr/NA12878J-pblock_p2.bqsr.gatk.hc.vcf no.bqsr/NA12878J-pblock_p4.no.bqsr.gatk.hc.vcf bqsr/NA12878J-pblock_p4.bqsr.gatk.hc.vcf no.bqsr/NA12878J-rblock_r110.no.bqsr.gatk.hc.vcf bqsr/NA12878J-rblock_r110.bqsr.gatk.hc.vcf no.bqsr/NA12878J-rblock_r115.no.bqsr.gatk.hc.vcf bqsr/NA12878J-rblock_r115.bqsr.gatk.hc.vcf`