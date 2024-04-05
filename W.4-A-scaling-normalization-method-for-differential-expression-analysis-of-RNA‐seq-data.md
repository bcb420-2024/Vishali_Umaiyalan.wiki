**Date**: April 5, 2024 \
**Estimated Duration**: 1 hour \
**Actual Duration**: 1 hour \
**Objective**: Understand why normalization is needed for accurate differential expression analysis

# Background
* Normalization was also important for analyzing microarray data
* Normalization: remove systematic technical effects to ensure technical bias does not have a huge impact on results
* Many different normalization methods:
   * Standardize RNA-seq data by scaling the number of reads in a library
   * Log-transform the gene length-normalized count data and apply quantile normalization (similar to microarray)
   * Normalize read counts by the 'virtual length' of the gene and by the total number of reads
* Library size normalization: 
   * Appropriate for normalizing between replicate samples
   * Too simple for many biological applications due to RNA population composition differences

# Results and Discussion
* Estimated normalization factors should ensure that a gene with the same expression level in two samples is not detected as DE
   * TMM estimates these scaling factors
* Trimmed Mean of M-values (TMM) normalization: account for RNA population differences between samples
* TMM normalization prevents bias in expression detection and is effective in controlling false discovery rates 
* Housekeeping genes in normalization: assume expression of these genes is consistent across samples
* Fisher's exact test: 
   * for two-library comparisons with TMM normalization
   * adjusts effective library sizes based on TMM factors
* Poisson model: 
   * Uses a likelihood ratio (LR) statistic for differential expression
   * Integrates TMM normalization factors as offsets
* Exact Poisson test: 
   * Conducted for replicated groups
   * Calculate probabilities of observing group counts more extreme than observed
   * Uses TMM normalization adjustments

# Conclusion
* TMM normalization: a simple and effective method for estimating relative RNA production levels from RNA-seq data
* Normalization is more important in cases where the distribution of transcripts between samples is very different
* TMM assumes that the majority of genes, common to both samples, are not differentially expressed
* For most applications, this assumption is not violated