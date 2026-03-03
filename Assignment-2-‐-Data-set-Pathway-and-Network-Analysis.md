# Overview 

Notes while working on A2. 

Complete report: TBA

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