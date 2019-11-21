# Pipeline Content

## Global workflow

This workflows takes fastq files, genome sequences and known SNP annotations as input, and returns mapped reads along side with optional quality metrics.

## FastQC

[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) stands for FastQ Quality Control. There is no publication associated with this tool, however, it remains an inescapable classic in bioinformatics.

This tool compiles a lot of informations about the raw reads obtained from sequencers. Actually, this tool does not perform any process **required** for the whole splicing analysis; however, it's a good practice.

Citation:
* Andrews, Simon. "FastQC: a quality control tool for high throughput sequence data." (2010).

## MultiQC

[MultiQC](https://multiqc.info/), just like FastQC, do not have any other purpose than quality metrics. It gathers all Flagstat and all FastQC individual metrics into one single report.

Citation:
* Ewels, Philip, et al. "MultiQC: summarize analysis results for multiple tools and samples in a single report." Bioinformatics 32.19 (2016): 3047-3048.

## BWA

BWA stands for Burrows-Wheeler Alignment/Algorithm is a popular aligner for non-gaped reads. It uses the well known transform to map reads over a genome sequence.

Citation:
* Li H. (2013) Aligning sequence reads, clone sequences and assembly contigs with BWA-MEM. arXiv:1303.3997v2 [q-bio.GN]

## Picard

Picard is a tool suite designed to manipulate SAM/BAM/CRAM/VCF files. Here, it does not produce any data, only converts/sorts if requested by the user.

There is no publication related to Picard, to cite him, one should point to:
* http://broadinstitute.github.io/picard.

## GATK

GATK stands for Genome Analysis Took-Kit. It's a set of tools designed to perform SNV/Indel calling (alongside smaller applications). It's still part of the best practice in bioinformatics, even though the wind slowly changes.

Citation:
* The Genome Analysis Toolkit: a MapReduce framework for analyzing next-generation DNA sequencing data McKenna A, Hanna M, Banks E, Sivachenko A, Cibulskis K, Kernytsky A, Garimella K, Altshuler D, Gabriel S, Daly M, DePristo MA, 2010 GENOME RESEARCH 20:1297-303

## Samtools

Samtools is a set of tools used to handle SAM/BAM/CRAM formats. This is an extremely popular tool among bioinformatics. Here, it does not produce any data, only converts/sorts if requested by the user.

Citation:
* Li H, Handsaker B, Wysoker A, Fennell T, Ruan J, Homer N, Marth G, Abecasis G, Durbin R, and 1000 Genome Project Data Processing Subgroup, The Sequence alignment/map (SAM) format and SAMtools, Bioinformatics (2009) 25(16) 2078-9 [19505943]

## Snakemake

[Snakemake](https://snakemake.readthedocs.io) is a pipeline/workflow manager written in python. It is used to handle the tools interaction, dependencies, command lines and cluster reservation. It is the skeleton of this pipeline. This pipeline is powered by the [Snakemake-Wrappers](https://snakemake-wrappers.readthedocs.io), the [Snakemake Workflows](https://github.com/snakemake-workflows), and the [conda](https://anaconda.org) project.

Citation:
* Köster, Johannes, and Sven Rahmann. "Snakemake—a scalable bioinformatics workflow engine." Bioinformatics 28.19 (2012): 2520-2522.