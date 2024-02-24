**Date**: February 24, 2024 (started and completed) \
**Estimated Duration**: 1 hour \
**Actual Duration**: 1 hour \
**Objective**: Understand the importance of computational reproducibility and how to achieve it using a framework consisting of five pillars (iterate programming, code version control and sharing, compute environment control, persistent data sharing, and documentation)

# Computational reproducibility
* [Link to paper](https://doi.org/10.1093/bib/bbad375)
* Ability to use materials from a previous study to regenerate output (including figures and tables) to confirm the study's results
* Enhances overall reliability of a study through replicability and robustness
* Replicability: the ability to repeat the entire study and get similar results
* Robustness: the ability for the findings to be generalizable to other situations
* Costs of reproducible research: misleading the community, wasting research funds, slowing scientific progress, tarnishing the reputation of scientific institutions, decreasing public confidence in research

# End-to-end automated processes
* Automated processes usually perform better than manual processes 
* Manual processes are more error-prone and less reproducible
* Usually, web tools prioritize convenience instead of reproducibility
* For end-to-end automated processes, code and data should be linked (i.e. the code should be aware of the location of the data and how to get it automatically)
* Authors should strive to make the reproduction process easy and fast
* Having a master script that coordinates the execution of separate components of the analysis makes reproducibility easier

# Literate programming
* Combines chunks of analytical code with readable text
* Output should contain code along with results (such as graphs, tables, etc.) including an explanation

# Code version control and persistent sharing
* See Figure 3 for an explanation of how version control works
* Sharing code is a standard practice for reproducibility and transparency 
* Executable paper: the idea that the data analysis underlying an entire study can be reproduced with one or a few commands
