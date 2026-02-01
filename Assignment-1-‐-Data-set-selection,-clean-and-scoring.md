# Overview

In this assignment, I need to choose an expression data set and perform some processing and begin analysis with it. 

# 1/28/2026

From the [assignment Quercus page](https://q.utoronto.ca/courses/415975/assignments/1653016), I need to choose a dataset that satisfies the following:

* with good coverage -- not a small subset of genes, in lecture I think it was briefly mentioned to be 3 x 3?;
* not much older than ten years (quality!);
* with sufficient numbers of replicates - 3 replicates would be good I think;
* collected under interesting conditions - the results must reflect some biological property, some physiological expression;
* Contains at least 2 classes, or conditions to enable differential expression calculation
* mapped to unique human gene identifiers. 

I like the idea of using GEOmetadb for the initial search because I can use SQL queries, however I would prefer not to download the .sqlite file locally, and the downloaded database is also often not very up to date as I'd like. So, I would prefer to look for it through the [GEO website](https://www.ncbi.nlm.nih.gov/geo/).

When using GEO datasets, I should cite the accession number in the in-text citations.

To cite the GEO database:
* Original paper: https://doi.org/10.1093/nar/30.1.207
* Latest paper: https://doi.org/10.1093/nar/gks1193

To convert DOIs to bibtex (because I need a `references.bib` file), I can use this page: [doi2bib](https://www.doi2bib.org/)

[This website](https://www.ncbi.nlm.nih.gov/geo/info/qqtutorial.html) shows keywords for dataset queries in GEO.

# 1/29/2026

I considered finding datasets relating to diabetes, tuberculosis, eczema and tropical mosquito-borne diseases like dengue. They were conditions which people I know are experiencing or had experienced, so I thought it would be interesting to learn more about them for this assignment.

In GEO, I used this pattern for search query:

`("Homo sapiens"[Organism] AND (<condition>) AND 2020/01[PDAT] : 2026/01[PDAT]`

`AND "expression profiling by high-throughput sequencing"[GTYP]) AND "Homo sapiens"[porgn] NOT scRNA-seq[All Fields]`

I chose to look for experiments relating to diabetes, because I thought it would be interesting. Many people I know also have experienced this disease, so I wanted to learn more about it through this assignment.

In using 'dengue' as the search term, I came across this GSE: [Unraveling potential gene biomarkers for dengue infection through RNA sequencing](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE279208). In this pilot study, the authors wanted to look for biomarkers for identifying dengue progression, by collecting blood samples from healthy patients, patients with dengue fever and potential to progress to a more severe state ('warning signs') and patients with severe dengue infection. They then quantified the total mRNA from the blood samples.

The DOI for the original paper is: https://doi.org/10.1007/s11262-024-02114-2

Next, I need to be able to firstly, download the dataset in a 'hands-off' way i.e. not manually, then compute overview statistics for data quality, map to HUGO symbols, and then handle outliers if needed.

# 2/1/2026

Because the previous dataset was potentially difficult to work with, I decided to try choosing a different one. Using the same method previously, I chose another dataset which is [Innate Lymphoid Cells Activation and Transcriptomic Changes in Response to Human Dengue Infection](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE155672). This study was done to explore the role of helper innate lymphoid cells in dengue virus infections. The authors quantified the RNA in hILCs from infected patients in the febrile phase (one day before fever subsides) and the convalescent phase (two months after discharge from the hospital). They collected blood samples from patients of dengue fever (DF) and dengue haemorrhagic fever (DHF) from these two periods, quantified and phenotyped hILCs using flow cytometry and conducted RNA-seq. The accession number for this series is `GSE155672`.

The DOI for the original paper is: https://doi.org/10.3389/fimmu.2021.599805.

Sometimes the connection to NCBI cannot be established, leading to files not being able to be pulled by GEOquery (e.g. the error says a connection couldn't be established, or HTTP 403 error thrown). In this case, you can really only wait and try again.
