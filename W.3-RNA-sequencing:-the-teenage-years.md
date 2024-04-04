**Date**: April 4, 2024 \
**Estimated Duration**: 1 hour \ 
**Actual Duration**: 1 hour \
**Objective**: Understand how RNA-sequencing technology has developed over the years, and how it has changed the ability to analyze the transcriptome

# Background
* Most often used for differential gene expression (DGE) analysis
* Workflow:
    * RNA extraction
    * mRNA enrichment or rRNA depletion
    * cDNA synthesis
    * Preparation of an adaptor-ligand sequencing library
    * Sequence library to a read depth of 10-30 million reads per sample
    * Align sequence reads to a reference
    * Filter and normalize
    * Statistical modeling of significant changes in expression across samples
* Also used to analyze mRNA splicing and regulation of gene expression by non-coding RNAs
* Almost 100 distinct methods have been derived from the RNA-seq protocol 

# Advances in RNA-seq technologies
* Short-read cDNA sequencing for DGE: method to detect and quantify transcriptome-wide gene expression
    * Cheaper and easier to use than microarrays
    * Generates high-quality data that captures quantitative expression levels
    * Illumina short-read sequencing platform (dominant platform)
    * Results in cDNA fragments that are usually under 200 bp in length
    * Does not scale to whole-transcriptome analysis
* Long-read cDNA sequencing
    * PacBio and Oxford Nanopore
    * Single-molecule sequencing of complete individual RNA molecules after conversion to cDNA
    * Easier to map reads (because reads are longer, there is less ambiguity) 
* Long-read direct RNA sequencing
    * Sequence RNA directly (without modification, cDNA synthesis, and PCR)
    * dRNA-seq
    * Generates read lengths of around 1000 bp with maximum lengths exceeding 10 kb
    * Improve isoform detection compared with short reads
    * Can estimate poly(A) tail length
* Long-read vs. short-read technologies
    * Long-read platforms: 
         * Cons: lower throughput, higher error rates, depend on having high-quality RNA libraries as input
         * Pros: capture more individual transcripts

# Improved RNA-seq library preparation
* New methods move beyond poly(A) enrichment and accommodate a wider range of RNA types (e.g. non-coding RNAs)
* Tag RNA-seq: 
    * Focus on the 3' ends of transcripts
    * Reduces costs
    * Improves analysis efficiency
* Unique molecular identifiers (UMIs): distinguish between biological and technical duplicates

# Designing better RNA-seq experiments 
* Adequate replication
* Choosing optimal read depth (generally, 10-30 million reads per sample are required)
* Decide between single-end and paired-end sequencing based on research goals
    * Single-end: one end of each cDNA fragment is used to generate sequence read
    * Paired-end: two reads for each fragment

# RNA-seq Data Analysis
* Alignment and assembly
    * FASTQ files
    * Convert each sequence read to one or more genomic coordinates
    * TopHat, STAR, or HISAT
    * Rely on a reference genome
    * Computationally efficient: Sailfish, Kallisto, and Salmon
* Quantification of transcript abundance
    * Counting sequence reads that overlap known genes using transcriptome annotations
    * Tools include RSEM, CuffLinks, MMSeq, and HTSeq
    * Results are combined into an expression matrix
* Filtering and normalization
    * Account for differences in read depths, expression patterns, and technical biases
    * Choice of normalization method has a major impact on results
    * Must choose a normalization method that is most compatible with the hypothesis
    * Tools include edgeR, DESeq2, and limma+voom

# Beyond bulk RNA analysis
* Single-cell RNA-seq and spatial RNA-seq methods: more detailed and localized expression profiles
* Bulk RNA-seq will remain a dominant tool
* scRNA-seq: can be used to study alternative-splicing and allele-specific expression