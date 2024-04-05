**Date**: April 5, 2024 \
**Estimated Duration**: 1 hour \
**Actual Duration**: 0.5 hour \
**Objective**: Understand the importance of normalization when working with RNA-seq data and the assumptions that are need to be met for different normalization methods

# Background
* RNA-seq: study the behavior of genes under different conditions
* Normalization is important for downstream analyses (errors can skew results)
* Incorrect normalization can cause inflated false positives in differential expression analysis
* Normalization methods have a set of associated assumptions that must be met for correct normalization
* Comparing raw read counts can be problematic because:
    * read counts is generally considered a random variable
    * read counts can vary across samples so a large difference in a gene's read counts between different conditions may be the result of differential coverage and not differential expression

# Normalization methods and assumptions
* Normalization by library size: 
    * simple division by total read count in a sample
    * assumes uniform total expression across conditions
    * examples: RPKM, FPKM, and ERPKM
* Normalization by distribution/testing
    * based on the distribution of read counts or testing to find non-DE genes
    * assumes balanced expression and similar behavior of DE and non-DE genes
    * examples: Quantile, Upper Quartile, Median, DESeq, and TMM
* Normalization by controls
    * uses control genes or external controls like spike-ins
    * used when assumptions are violated, ensuring controls are non-DE and technically reflective of all genes

# Importance of the assumptions
* performance of normalization methods is closely tied to their assumptions
* deviations from these assumptions can lead to significant errors in downstream analyses