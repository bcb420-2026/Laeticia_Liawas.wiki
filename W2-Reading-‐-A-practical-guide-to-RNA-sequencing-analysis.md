# Overview

Notes for the week 2 reading "From bench to bytes: a practical guide to RNA sequencing data analysis" (Dawadi et al., 2025).

# Entry

This is a guide to RNA-seq analysis, primarily using DESeq2.

## Preprocessing RNA-seq data

* Begins with cleaning the data.
* **Identify potential technical errors**, e.g. leftover adapter sequences, unusual base composition, duplicated reads -- FastQC, multiQC
* Overtrimming can reduce data and weaken analysis
* **Read trimming** to clean data by removing low-quality parts of reads, leftover adapter sequences -- Trimmomatic, Cutadapt, fastp
* **Map to ref. genome** -- STAR, HISAT2, TopHat2.
* Alternative is **pseudo-alignment** with Kallisto or Salmon, estimate transcript abundances without full base-by-base alignment. Suitable for large datasets
* **Post-alignment QC** by removing reads that are poorly aligned or mapped to multiple locations -- SAMtools, Qualimap, Picard. Incorrect mapping can inflate read counts.
* **Read quantification** by counting the no. of reads mapped to each gene -- Counts, HTSeq-count.

## Experimental design and normalisation techniques

* Recommended more than 2 replicates (at least 3) for DGE, and deeper sequencing (sequencing depth ~20-30 million reads per sample). Tools that can model detection power as a fx of read count and expression dist. include Scotty.
* Number of reads cannot be directly comparable between samples because number of reads mapped not only depends on expression level, but also total no. of sequencing reads obtained for the sample. Therefore should normalise counts.
* CPM -- raw read counts for each gene / total no. of reads (seq. depth), then multiply by 1 million. Assumes that all samples comparable if sequenced to the same depth, often does not hold IRL.
* DGE analysis tools usually implement more sophisticated normalisation methods, e.g. DESeq2 -- median-of-ratios, uses a size factor to adjust for sequencing depth. Assumes most genes have a similar expression across samples. This is a problem if a large no. of genes has diff. expression levels between samples.
* edgeR -- Trimmed Mean of M-values (TMM). Genes that are highly or lowly expressed are excluded. Remaining genes used to compute avg. log-fold change to be used as a scaling factor. Assumes remaining genes reflect true depth differences, but may over-trim.
* Longer genes usually yield more reads than shorter ones. Methods like RPKM normalise counts by gene length, but not recommended for between sample comparisons, because they don't fully correct for composition bias.
* TPM -- allows comparison between genes within a sample and for the same gene across samples. Firstly adjusts raw read counts for length, then scale so that total expr. sums to a constant (1 mill.). Doesn't model biological variability, but good for visualisation, reporting and for cross-sample comparisons.

## Data validation and scaling techniques

* Want to validate that replicates within the same group show similar gene expression, while different groups are more distinct. 
* Directly using normalised counts is misleading -- variance in normalised read count depends strongly on the expr. level, where highly expressed genes naturally show more variability than lowly expressed ones. But doesnt reflect true biological variation. 
* Data is further scaled so that differences are placed on more comparable footing. 
* log-transformation, typically log2(counts + 1) or log2(cpm + 1).
* Low counts can be unstable -- diff. of just one read can make a large difference, and high counts may still dominate overall patterns.
* Alternatively, z-score scaling -- shows if gene is higher or lower expression than the average. Could remove info about absolute expr. levels, which may be important.
* Variance stabilising transformation (VST) -- implemented by DESeq2, uses model of the relationship between variance and mean expr. estimated using all genes. Assumes that most genes not strongly differentially expressed.
* Regularised log-transformation -- also in DESeq2, low-count more strongly adjusted to reduce noise from sampling variation, high-count treated normally. If many true low counts, may dampen real count differences.
* PCA -- assess for group separation, consistency between replicates, detect outliers.

## Differential gene expression analysis

* Specialised statistics needed because normalised read counts vary wildly across genes, variance is not constant. Violates assumptions of many regular tests.
* DESeq2 uses negative binom. model. edgeR also does this, but uses a diff. way to estimate gene specific dist (empirical Bayes approach) which is powerful in even small sample studies, but sensitive to extreme outliers and very low-count genes.
* Both incorporate normalisation into models. Thus, performed directly on raw counts.
* limma-voom -- transform to logCPM, estimate mean-var. relationship to assign precision weights. Uses a linear-modelling framework, this allows that framework to work with RNAseq. 
* Significance testing -- p-value, also adjusted with methods e.g. FDR.

## Exploration of inferences

* Visualise results from previous steps: MA plots, volcano plots, heatmaps.

## Experimental validation after data analysis

* Based on DGE results, can validate through: qPCR, Northern/Western blots, IHC. Can also test with additional biological replicates, or independent datasets.
* Functional validation: perturbation of gene expression, e.g. through CRISPR, RNAi.

# References

Dawadi, P., Pokharel, B., Shrestha, A., Niraula, D., Naeem, A., Miura, S., Roy, M., & Nepal, S. (2025). From bench to bytes: a practical guide to RNA sequencing data analysis. Frontiers in Genetics, 16, 1697922. https://doi.org/10.3389/fgene.2025.1697922