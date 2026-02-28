# Overview

I need to run GSEA on a given ranked list of genes, and answer the following questions.

Questions:

1. Explain the reasons for using each of the above parameters.
2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? 

For each of the genesets answer the below questions:
1. What is its pvalue, ES, NES and FDR associated with it.
2. How many genes in its leading edge?
3. What is the top gene associated with this geneset.

# Entry

I used this docker image: https://hub.docker.com/r/risserlin/workshop_base_image.

Also using this tutorial: https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html

Geneset: https://download.baderlab.org/EM_Genesets/September_01_2025/Human/...

Params to use: maximum geneset size of 200, minimum geneset size of 15, gene set permutation

Command options for GSEA:

* rnk - path to the rank file
* gmx - path to the gene set definition (gmt) file
* collapse - true/false indicates whether the expression/rnk file needs to be collapsed from probes to gene symbols
* nperm - number of permutations
* scoring_scheme -
* rpt_label - name of the directory with output
* rnd_seed - random seed to use
* set_max - maximum size for individual gene sets. In GSEA interface this is set to 500 but we prefer to use a more stringent setting of 200.
* set_min - minimum size for individual gene sets
* zip_report - true/false to zip output directory
* out - directory where to place the result directory.




# References
