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