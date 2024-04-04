**Date**: February 24, 2024 (started and completed) \
**Estimated Duration**: 1 hour \
**Actual Duration**: 1 hour \
**Objective**: Understand characteristics of good bioinformatics workflows and features of workflow managers

# Data provenance
* Workflow managers: a tool used to develop pipelines
* A major challenge for reproducibility is software change (including changes to versions, parameters, reference versions, etc.)
* Allow for automatic software tool version tracking
* Generate execution reports with detailed information such as input parameters to a pipeline
* Make workflow publically available

# Portability
* Pipelines should be executable with the same functionality across different platforms
* Package managers:
    * Automate installation and configuration
    * Allow user to get all tools and dependencies with one command
    * Examples: Homebrew and Conda
* Containers:
    * Allows packaging and distribution of pipelines (including dependencies)
    * Examples: Docker and Singularity 
    * BioContainers were specifically designed for bioinformatics software

# Scalability
* Efficient resource management
* Ability to handle data of all sizes and quantities
* Implement parallelization 
    * Static scheduling
    * Job-queue scheduling
    * Adaptive scheduling
* Dynamically schedule jobs: ensures unused resources can be used by other jobs
    * Handle large datasets and minimize bottlenecks that increase run time

# Re-entrancy
* Problem: when execution of a pipeline is halted because of an error, the pipeline has to be restarted from the beginning which wastes time
* Re-entrancy: allow users to run pipeline from its last successful step
* Minimizes need for recalculation of frequent data-processing steps such as saving reference genomes and index creation

# Graphical workflow managers
* Support user interaction through a GUID
* Point-and-click interface
* Allow users to drag and drop tools into workflows and chain them together
* Create complex computational pipelines with little programming experience
* Examples: Galaxy and KNIME

# Domain-specific language (DSL) workflow managers
* DSL: programming language that is developed to meet a specific need within a particular domain
* Enable the rapid deployment of reproducible, robust, and portable computational pipelines 
* Ability to incorporate existing tools or pipelines written in other languages
* Examples Nextflow and Snakemake
* Well-suited for researchers with programming experience


