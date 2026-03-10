# Overview 

Notes while working on A2. 

Complete report: https://bcb420-2026.github.io/Laeticia_Liawas/bcb420-assignment2

# 3/1/2026

I did not find a lot of significant DEGs last time, and as of now I don't really have any feedback now. So as of now I am considering using uncorrected p-values for the ORA analysis. 

To prevent redownloading the data, I should specify the location of the data if needed. Though I think theoretically I only need the .RDS of the DGEList object.

# 3/2/2026

I started the Introduction, and included a brief summary of what has been done previously.

I also went back to the A1 file to create an RDS of the differential expression analysis result table.

I have decided to filter the results to p-value < 0.05. I have also decided to use g:profiler. I found that if I set a p-value that is too low, I don't get many significant terms in the ORA. Since 0.01 - 159, and 0.05 - 558, I should just keep it as 0.05. Besides, I need to work with subsets of this list later for upregulated and downregulated ORA.

For the sources, I decided to include GO:bp, WP and REAC databases. Then, from the results I filtered it for results between 10 and 200 genes inclusive. Small changes in these thresholds don't seem to affect the results too drastically. 

Interactive gprofiler manhattan plots are cool but they reduce performance a lot. I might turn it on for the final output if it does not tank performance too bad, but for now I kept it as non-interactive.

Using the same parameters for upregulated genes from the whole list did not yield any significant terms. Even removing the limits did not yield any significant results. I have decided to keep the filtering anyway, to preserve specificity of the gene sets and so that even though the results were not statistically significant, it still be interesting to look at the top results.

Interestingly, repeating the same ORA for downregulated genes yielded more significant results.

# 3/3/2026

I decided to start with the GSEA for now, and I have decided to download the GMT from [here](https://download.baderlab.org/EM_Genesets/March_02_2026/Human/). For reproducibility's sake, I decided to explicitly use March 02 2026, instead of relying on the current release link. I also changed the ORA step to directly use the GMT so that they are more comparable.

# 3/5/2026

Differentiation-related terms were enriched in the downreegulated genes, while not very many terms were significantly enriched in the upregulated genes. This may imply that certain genes especially ones relating to positive regulation of differentiation (into macrophages) being downregulated is more correlated with disease severity? Or protein modifications...

I'm pretty confident my design was right (DHF - DF), and labelling of samples was done right too, but all the sources I see imply more macrophages?? Bro

But there is a review that mentions a TF relating to diff. also being downregulated. Also this paper https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0007892#s3 describes finding that immune response is lower in DHF...

hILCs signal for adaptive immunity cells to differentiate. Which means that if it is downregulated, there might be a lower immune and defense response 'activity', which makes sense actually. Also IFN lower in DHF, which I think also makes sense here actually. 

I'm deciding to continue onto the the GSEA portion. I changed my mind haha and I decided to use the fgsea r package for this part.

# 3/7/2026

Loading the GMT file with gmtPathways from fgsea package, seems to take a while. Probably because of the big file size.
You can use the collapsedPathways function from fgsea to collapse pathways that are similar. You need to filter for significance or else it'll take super long.

I keep getting repeats even with collapsed pathways. I decided to try pass it to unique() before plotting to get rid of those repeats. Upon inspecting the fgsea results, they are in fact basically the exact same. The results are difficult to interpret because there does not seem to be a clear theme to the enriched pathways.

# 3/8/2026

Today I hopefully can complete the visualisation using Cytoscape.

So I might redo the analysis separately for the cytoscape visualisation. The original pathway names are horrible for plotting but I need to have exact matches for the enrichment map visualisation :(

# 3/9/2026

I think I can just export the results from R into a file matching the format detailed here: https://enrichmentmap.readthedocs.io/en/latest/FileFormats.html#generic-results-files

It seems .rnk and the enrichment file needs to be tsv. Enrichment file needs to specifically have phenotype +1, -1, and without quotes. Also, specifically use \t. If you want to include NES, put it (the column) after FDR.

Rank file needs to be sorted in descending order. When writing files, it might be best to specify `quote = FALSE` with write.table().

I also downloaded AutoAnnotate to be able to annotate the visualisation. 

Extra note, gprofiler2 needs internet access to work. 




