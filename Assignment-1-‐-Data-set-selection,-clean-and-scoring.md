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

# 2/5/2026

Today I decided to read through the [original publication](https://doi.org/10.3389/fimmu.2021.599805) and related articles for the dataset, to draft the introduction section for the report. For the report I should remember to edit a bit and insert the citations.

To guide the analysis and the report, I have chosen the research question: "Is there a difference in gene expression of hILC cells in DENV patients with differing severity during the febrile phase?".

1: original paper

2: https://doi.org/10.1038/nature12060

3: https://doi.org/10.1016/j.virusres.2022.199018

4: https://doi.org/10.1038/nri3916

5: https://doi.org/10.1038/nri3014

6: 10.3389/fcimb.2020.574417

7: https://doi.org/10.1016/j.it.2020.03.002

Dengue virus (DENV) is a persistent threat, most prevalent in tropical and subtropical areas, to human health (1,2). Clinical manifestations of DENV infection range from asymptomatic to potentially fatal. On the one hand, cases could be asymptomatic or with mild dengue fever (DF). On the other hand, infection could lead to severe illness such as in cases of dengue haemorrhagic syndrome, in which there is unusually high vascular permeability, and dengue shock syndrome (DSS), where hypoglycemia occurs often as a result of the increased vascular permeability (2, 3). DENV infections typically have 2 or 3 phases. The first phase, known as the febrile phase, involves symptoms such as fever and vomiting and commonly lasts for a week. More severe infections may go into a critical phase, where symptoms such as increased vascular permeabilisation start to manifest. The recovery, or convalescent phase is the last phase, in which the patient starts to recover and symptoms start to subside (1,3).

The various ways DENV infection manifests in different individuals arises from interactions between the virus and the host immune system. For example, there is a higher chance of developing a severe disease associated to secondary heterotypic infection, i.e. when DENV infection occurs after treatment of a different infection (4). This effect has then been attributed to deleterious effects of the adaptive immune response towards the host during the second infection, after this response was used to defend against the first (4,5). As a result, while the adaptive immune response has often been the focus of studies on DENV infection, the role of innate immunity should not be neglected, especially since the innate immune response is the first line of defence against infection, and influences the subsequent adaptive response (6). 

One such cell type involved in the innate immune response is the helper innate lymphoid cell (hILC), which is itself a subtype of innate lymphoid cells (7). These cells have been found to play critical roles in the host immune response to various viruses, however many of these findings have only been demonstrated in mouse models and in human systems, there are limited studies on natural infection responses (1). This research gap has thus motivated Poonpanichakul et. al (2021) to investigate the role of hILCs in DENV infection response, and it has motivated me to leverage the provided RNA sequencing data from hILCs in patients in different infection phases and with different disease severities to conduct my own analysis. In this report, I will detail my findings in trying to investigate whether there is a difference in hILC gene expression during the febrile phase of DF and DHF.

I should add the references above to a reference manager (usually i use Mendeley). 

