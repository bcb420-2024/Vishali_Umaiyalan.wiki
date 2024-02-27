**Start Date**: February 5, 2024 \
**Finish Date**: February 13, 2024 \
**Estimated Duration**: 8 hours \
**Actual Duration**: 8 hours \
**Objective**: Understand file structure for RNA-seq data. Learn how to filter and normalize a chosen data set. 

# Choosing an expression data set (1 hour)
* Searched [GEO database](https://www.ncbi.nlm.nih.gov/geo/) using the keywords: 'X chromosome'
* Looked for recent papers with at least 3 controls and 3 patients
* Chosen data set: [GSE126712](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE126712)
* Publication: [_Integrated functional genomic analyses of Klinefelter and Turner syndromes reveal global network effects of altered X chromosome dosage_](https://www.pnas.org/doi/full/10.1073/pnas.1910003117)
* Published on February 18, 2020
* 55 individuals: 14 females with Turner syndrome (X0), 14 males with Klinefelter syndrome (XXY), 13 male controls, and 14 female controls

# Clean the data and map to HUGO symbols (6.5 hours)
* Counts for each sample were stored in separate files
   * Each file contained a table with the columns: gene_id, transcript_ids, length, effective_length, expected_count, TPM, and FPKM
* expected_count from each separate file was combined to create one count matrix (rows are genes and columns are samples)
* Each file contained the same 60498 genes
* According to the publication, there were 55 individuals, but only 54 files were available 
* HUGO symbols were included but some symbols seemed incorrect (e.g. single-letter gene symbols), so HUGO symbols were manually generated
* 3 genes were duplicated 
* Filtered out genes that did not have at least 1 CPM in at least 3 samples

# Apply Normalization (0.5 hour)
* Used TMM normalization on filtered counts