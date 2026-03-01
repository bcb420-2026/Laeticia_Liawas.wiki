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

## Running the GSEA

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

I followed the tutorial for this, note that you can use `system("command here")` to run system commands i.e. terminal. The GSEA process takes a long time, for a sanity check if you navigate to the directory where you can find the in-progress output and if there is a file that is increasing in size, the GSEA is running. You might get some warnings, but if you just specify the exact file locations for the GSEA jar, the output and working directories, I think you should be fine.

I might consider not redirecting the output to a different file because seeing the output messages lets me know it's still running? Either that, or I might use a timer to print the elapsed time when it is done. Elapsed time for this was: `elapsed time is 468.650000 seconds` or close to 8 mins.

To access results, go to: `gsea_home > reports_cache_foo > [click the file] > find where the index.html file is located through the "file" option`. Or you can look for the `gsea_results` files in the directories for each pheno. Because mesenchymal genes have positive scores, and immunoreactive genes have negative scores, I assume na_pos is mesenchymal, and na_neg is immunoreactive. To find the top gene in the gene set, go to the detailed results for the phenotype, then look at the GS details. Then, scroll until you see the list of genes in the gene set.

## Questions

1. 
* [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) = using this because this contains the list of ranked genes which we want to analyse, i.e. conduct GSEA on
* genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from September 1, 2025 containing GO biological process, no IEA and pathways. = using this gene set because it is updated, and we want to understand which pathways and/or processes are enriched in our ranked list. We exclude IEA because we want to prioritise terms which are more likely to be accurate and have some form of evidence associated with it.
* maximum geneset size of 200 = use this to increase the 'specificity' of the terms that appear i.e. to avoid getting results that are strong but too broad.
* minimum geneset size of 15 = use this to limit the 'specificity' of the terms that appear i.e. avoid getting results that have too few genes
* gene set permutation = for significance testing. Less stringent than phenotype permutation, but an alternative if too few samples. Tests whether the observed enrichment score is higher than what you would get by chance from a random set of genes. 

2. For mesenchymal, top gene set was `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`. p-value = 0.00, ES = 0.8, NES = 2.55 , FDR = 0.00. 72% of the 82 genes in the gene set contribute to the leading edge. FBN1 is the top gene in the gene set. For immunoreactive, top gene set was `HALLMARK_INTERFERON_ALPHA_RESPONSE`. p-value = 0.00, ES = -0.85, NES = -2.93 , FDR = 0.00.  56% of 152 genes contributed to the leading edge. Top gene in the gene set was GBP4.

# References

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102