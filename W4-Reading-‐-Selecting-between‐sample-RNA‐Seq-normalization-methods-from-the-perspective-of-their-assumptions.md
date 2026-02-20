# Overview

Notes on the week 4 reading "Selecting between-sample RNA-Seq normalization methods from the perspective of their assumptions" (Evans et al., 2017).

# Entry

## Reasons to do normalisation

* Number of reads aligned to gene is a random variable, must take into account variability.
* Total no. of reads can vary between samples.
* Proportion of mRNA across conditions may change

## Methods and assumptions

### Library size

* Assumptions: same total expression
* Methods: Total count normalisation, RPKM, FPKM, ERPKM
* Motivation: After dividing by lib. size, reflects proportion of total mRNA/cell taken up by each gene. 

###  Distribution/testing

* Assumptions: DE and non-DE behave the same (same technical effects). Balanced expression.
* Methods: Distribution -- quantile normalisation, upper quartile, median, TMM. Testing -- PoissonSeq, DEGES
* Motivation: Non-DE should have roughly same normalised counts

### Controls

* Assumptions: Existence of controls, controls behave like non-control genes.
* Methods: by housekeeping genes, conventional normalisation with spike-ins, factor analysis of controls (Remove Unwanted Variation -- RUVr, RUVg, RUVs). 
* Motivation: Controls should be non-DE across conditions, so on average, normalised counts for controls should be the same for all conditions.

# References

Evans, C., Hardin, J., & Stoebel, D. M. (2017). Selecting between-sample RNA-Seq normalization methods from the perspective of their assumptions. Briefings in Bioinformatics, 19(5), 776–792. https://doi.org/10.1093/bib/bbx008