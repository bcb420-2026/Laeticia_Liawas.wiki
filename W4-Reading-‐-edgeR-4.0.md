# Overview

Notes for the week 4 reading "edgeR 4.0: powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets" (Chen et al., 2025).

# Entry

This paper details the many features of the DGE analysis R package edgeR, focusing on new updates for their newest major version, edgeR 4.0. These notes detail things that stuck out to me while reading.

<img width="521" height="856" alt="image" src="https://github.com/user-attachments/assets/fe73d29e-0d74-4ae9-af90-ca7f74e7763b" />

Typical edgeR workflow. Figure adapted from Chen et al. (2025).

* In edgeR, use of an explicit probabilistic count distribution allows edgeR to make meaningful inferences even for low counts.
* QL model adds a second dispersion parameter compared to the older GLM model, increasing ability to model technical and biological variation.
* 4.0 uses a continuous generalisation of the NB distribution, allowing edgeR to accept fractional counts, which can happen in certain preprocessing tools e.g. Salmon, Kallisto
* Also major revision of the QL pipeline based on improvements to classical statistical theory underlying GLMs. 
* Parts rewritten in C++ for speed
* New functionality for differential methylation analysis, diff. transcript expression, diff. exon usage, diff. transcript usage, testing relative to a fold change threshold and pathway analysis
* 4.0 can handle larger datasets than before
* Because edgeR focuses on differential results rather than quantifying abundance, can focus directly on statistical analysis on read counts. No need to adjust for GC content, gene length or mappability because under null hypothesis (no diff. exp), biases affect all samples equally.
* Multiple specialised functions for importing data of intermediate steps from various other tools, or various formats--detailed in paper and in docs
* filterByExpr to filter lowly expressed genes
* Default normalisation by effective library sizes is TMM, but can choose different behaviours, and can also import custom offset matrix to reflect biases from other factors, or offsets from other packages
* glmTreat -- to test diff abundance relative to a higher fold-change threshold
* The paper also mentions (briefly) how to use this package for analysis other than the typical diff. exp. analysis (as mentioned in a previous bullet point)
* Can plot out alt. splicing events in a splicing plot.

# References

Referenced here is the official journal release in NAR:

Chen, Y., Chen, L., Lun, A. T. L., Baldoni, P. L., & Smyth, G. K. (2025). edgeR v4: powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets. Nucleic Acids Research, 53(2). https://doi.org/10.1093/nar/gkaf018