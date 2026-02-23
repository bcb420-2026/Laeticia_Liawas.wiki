# Overview

Notes for the week 4 reading "Count-based differential expression analysis of RNA sequencing data using R and Bioconductor" (Anders et al., 2013)

# Entry

Paper describes the general method for analysing experimental results where observations are in the form of 'counts' and the goal is to discover changes in abundance. 

<img width="491" height="627" alt="image" src="https://github.com/user-attachments/assets/a006c4f8-1e72-4a51-81f9-33082f44cc36" />

Figure adapted from Anders et al. (2013).

* Replications are often low in number, around 2, thus statistics need to perform well in low sample data.
* Various extensions to the protocol through specialised packages e.g. exon-level counting as opposed to gene-level counting.
* Multiple possible entry points in the protocol, depending on the beginning file and processing.
* DESeq is less powerful, while edgeR is more sensitive to outliers.

## Recommendations

* As many replicates as possible, especially in observational results (e.g. samples from patients vs samples in cell line)
* Control for confounding factors as much as possible, e.g. randomisation, blocking
* Some steps are done best in different software
* Keep record of all commands used and versions

## Equipment

* OS -- this paper assumes Unix-like OS with bash shell
* Aligner to map short reads e.g. tophat2, should be able to deal with reads that straddle introns
* Optional tool to visualise alignment files e.g. IGV
* R
* Bioconducter packages e.g. ShortRead, DESeq, edgeR and dependencies
* samtools for dealign with SAM and BAM files
* HTSeq for counting mapped reads
* Optional SRA toolkit for using SRA files

* Make sure gene annotation used uses same coordinate system as whatever ref. genome you use.

## Procedure

Full procedure in the original paper (Anders et al., 2013).

* Assess sequence quality control (ShortRead)
* Collect metadata of experimental design
* Align reads using tophat2, to ref. genome
* Organise, sort and index BAM files, create SAM files
* Optional, inspect with IGV
* Count reads with HTSeq (htseq-count)
* Differential expression analysis: essentially, filter weakly expressed and non-aligned features, normalise, set up design matrix, test for diff. exp. and plot. Commands/functions depends on the package you use, paper has examples for DESeq and edgeR
* Can plot mean-variance plot to visualise mean-variance relationship
* Create persistent storage of results, e.g. csv file?

## Troubleshooting

* Error when loading a package: ensure most recent version of R, reinstall packages
* Error in mapping to genome: Check command submitted, in case wrong file submitted or version mismatch (check docs)
* Error in counting features: use Ensembl GTF file format, or coerce into a valid format
* Error in fitting models: Ensure up to date software, check the command


# References

Anders, S., McCarthy, D. J., Chen, Y., Okoniewski, M., Smyth, G. K., Huber, W., & Robinson, M. D. (2013). Count-based differential expression analysis of RNA sequencing data using R and Bioconductor. Nature Protocols, 8(9), 1765–1786. https://doi.org/10.1038/nprot.2013.099