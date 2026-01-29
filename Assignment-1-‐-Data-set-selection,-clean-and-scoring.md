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

In GEO, I used this search query:

`("Homo sapiens"[Organism] AND ("diabetes mellitus"[MeSH Terms] OR "diabetes insipidus"[MeSH Terms]`

`OR diabetes[All Fields]) AND 2020/01[PDAT] : 2026/01[PDAT]`

`AND "expression profiling by high-throughput sequencing"[GTYP]) AND "Homo sapiens"[porgn] NOT scRNA-seq[All Fields]`

I chose to look for experiments relating to diabetes, because I thought it would be interesting. Many people I know also have experienced this disease, so I wanted to learn more about it through this assignment.

