# Overview

Notes for the week 4 reading "A scaling normalization method for differential expression analysis of RNA-seq data" (Robinson & Oshlack, 2010).

# Entry

* Library scaling may be too simple for amny biological applications.
* TMM estimates scale factors between samples, to be incorporated in DE analysis.
* Assumptions made are similar to ones commonly made in microarray data
* Assumes that most genes are not differentially expressed
* Data itself does not need to be modified: scaling factors are used directly in the statistical model for DGE analysis. 

The math behind TMM is found in this paper.

# References

Robinson, M. D., & Oshlack, A. (2010). A scaling normalization method for differential expression analysis of RNA-seq data. Genome Biology, 11(3), R25. https://doi.org/10.1186/gb-2010-11-3-r25