# Overview

Notes for the week 5 reading "Toward a gold standard for benchmarking gene set enrichment analysis" (Geistlinger et al., 2019)

# Entry

Paper details a way for benchmarking new GSEA/ORA methods.

* EA null hypo can be either "self-contained" (analyse each gene set in isolation, assessing DE of the gene set without comparing to a background) or "competitive" (compare a gene set to a background of all genes not in the set, if level of DE of gene set exceeds background level). 
* Methods can be divided into 3: "overrepresentation" methods i.e. ORA, "gene set scoring" i.e. GSEA, "network-based" i.e. evaluate measures of DE in the context of known interactions
* Can further be categorised into "mixed" hypothesis (diff exp regardless of direction) or "directional" (genes in a set tend to be predominantly up or down reg.)

## Testing benchmarks

* Runtime
* Statistical significance - kind of like some bootstrapping method?
* Phenotype relevance - Basically ranked the gene sets returned based on how relevant they were to a phenotype being investigated. 

## Benchmarking results (Guidelines)

* Paper presents a package `GSEABenchmarkeR` for R/Bioconductor, which implements an executable framework for benchmarking EA methods.
* Based on their framework, came up with a few guidelines for choosing methods.
* **Simple gene lists** - ORA (easy, fast runtime, but remember propensity for type 1 error inflation in the case of coexpression)
* **Pre-ranked gene lists** with gene scrores - pre-ranked GSEA, pre-ranked CAMERA
* **Full expression matrix** - carry out normalisation to get logCPMs
* **Self-contained null** - ROAST, GSVA that test a directional hypothesis, ROAST can also test mixed hypothesis. GSVA has strengths in ability to analyse single samples.
* **Competitive null** - PADOG, but slower and limited to testing a mixed hypothesis in a comparison of 2 sample groups. SAFE for testing a directional hypo, or more complex experimental design. 

# References

Geistlinger, L., Csaba, G., Santarelli, M., Ramos, M., Schiffer, L., Turaga, N., Law, C., Davis, S., Carey, V., Morgan, M., Zimmer, R., & Waldron, L. (2019). Toward a gold standard for benchmarking gene set enrichment analysis. Briefings in Bioinformatics, 22(1), 545–556. https://doi.org/10.1093/bib/bbz158