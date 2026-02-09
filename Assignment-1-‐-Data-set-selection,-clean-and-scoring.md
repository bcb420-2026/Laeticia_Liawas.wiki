# Overview

In this assignment, I need to choose an expression data set and perform some processing and begin analysis with it. 

Link to final notebook: https://bcb420-2026.github.io/Laeticia_Liawas/bcb420-assignment1/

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

# 2/7/2026

EOD NOTE: This entry is very long, I essentially worked on the assignment the whole day!!! 

Today I wanted to try and finish the assignment. Firstly, I copied over the introduction I wrote during the previous day (see the previous entry), and then added the citations.

Next, I will work on the next section, which is selecting a dataset. In this section I added the reason I sought out this dataset, and I also added the GEO query I used to find the dataset. Then I used GEOquery to download the dataset. For GEOquery, there is a function to download only the supp. files, and it only needs the accession no. It returns a dataframe of the files downloaded and info about them. Also, if there are locally stored files from that accession no, it will use those locally stored files instead.

Because there are a lot of rows, I used paged_table from the rmarkdown package to only display a subset of the rows and columns. With this, the table will not look so large, but one could flip through if they wanted to see the rest of the table. I also filtered for febrile phase samples using select from dplyr. Select acts like the SELECT clause from SQL, and filter works like WHERE. Select also has helpers which let you select certain column names, and are kind of like shortcuts to using grep. Also, I created a dataframe for metadata for the dataset, based on the sample names and the example in the class exercise. Even though all the samples I am using have the same phase, I decided to include a column for it anyway. The sample names follow the format of "DISEASE#_PHASE", so I decided to use strsplit similar to in lecture, but also adding an extra step to remove the number. 

(Little tidbit of knowledge I somehow didn't know, seems you can also use tab for autocompleting variable names in RStudio)

I encountered a weird bug when using gsub where the cursor did not reflect the character being deleted when I pressed backspace, also that there was a phantom quotation mark that was throwing an error. I retyped the variable that was causing it, and it seemed to go back to normal. [:digits:] or [:digit:] did not work, but only [0-9] did.

The dataset seems to already have gene names mapped to it, and many of the ensembl ids seem to have versions. Either way, I continued to the cleaning step. 


Firstly, I need to produce overview statistics. From the previous class exercises, from my understanding this is in relation to doing QC steps. I will refer to the DE class exercise for this. I have heard that DESeq2 and edgeR perform relatively similarly. Since DEseq2 appears to have a simpler pipeline, I decided to try it first. I decided to follow the pipeline detailed in the class exercise, including the QC steps.

Referring to   

Other thank doi2bib, you can also use other sources like https://www.bibme.org/ to generate bibtex entries for sources, especially for sources like websites.

For table captions, I decided to just use the headers in each chunk. It may get long, but in my opinion if there is sufficient whitespace between the header and the actual code, readibility is not impeded too much.

Ultimately, I decided not to look for outliers (not counting lowly expressed genes), to stay true to the original article. Because they were the ones who conducted the experiment, I did not see any reason for me to designate any data points as actual technical outliers. I REALLY HOPE this is okay because I really dont see much point in designating outliers by myself, if I didn't do the experiment myself; i.e. how would I know if something went wrong if I didn't do the experiment myself, and have no knowledge of anything that did.

The workflow in the Quercus assignment page asks for identity mapping to be done after cleaning and before normalisation. But, I think I would prefer to do it from the start. Although the dataset already has gene names, I figured it wouldn't hurt to re-map them. Setting up Biomart and mapping seems to take a while.

Interestingly, I couldn't use `hgnc_symbol` as a column name directly. Presumably this is because of the join, similar to how SQL handles identical column names during joins. The way I got it to work was:

dengue_df <- dengue_df %>%

  dplyr::left_join(mapping, 

                   by = join_by(ENSG == ensembl_gene_id)) %>%
  
  dplyr::relocate(colnames(.)[ncol(.)]) %>%
  
  dplyr::mutate(hgnc = colnames(.)[ncol(.)])


Some mapped gene names did not match the names from the dataset. Since the mapping should presumably be from the latest version of the databases, I should probably use those.

It turns out there are some duplicates, and some ensembl ids that do not map to any hgnc symbol. Upon investigating by looking at the duplicated names, a lot of them map to RNAs and not genes. But soem of them also are genes. I decided to move the mapping back to after filtering, because some of them might have low expression counts. I also realise that filtering low counts should probably be done after normalising by CPM. I would like to use filterbyExp from edgeR, so I think I will actually try using that first.

I'm quite confused here, but since edgeR requires the gene mapping, I guess I'll move it back up, before filtering. Then, I'll inspect the gene name mapping again and see if they can be set as rownames.

filterByExp ignores non-numeric columns, so it's fine to put the whole count matrix in DGEList.

Using this following chunk, I realise that after filtering, most of the duplicates are now filtered out:
```{r duplicate-missing-hgnc}
cat(sprintf("No. of duplicates", length(dge$genes$hgnc_symbol[duplicated(dge$genes$hgnc_symbol)])))

cat(sprintf("Duplicated symbols:", unique(dge$genes$hgnc_symbol[duplicated(dge$genes$hgnc_symbol)])))
```

The only duplicates are now from ensembl ids that do not map to any hgnc symbol. Based on the assignment instructions, it seems that the expectation is that we work with genes with HUGO symbols. As such, I decided to remove genes with ensembl ids that do not map to any hgnc symbol, then define the DGEList, then filter lowly expressed genes, then name the count matrix in the DGEList as HUGO gene symbols.

ALSO, I have decided again to use kable, because it would likely make adding captions easier.

I decided against outputting the samples table after TMM normalisation, because from a layman's perspective I think it wouldn't be very easy to interpret.

It wasn't in the assignment instructions, but I added a section header for exploratory analyses. I plan to do the same ones as in the class exercise.

I realise that I need figures to "describe the data". Not exactly sure, but I am thinking of making boxplots for before and after normalisation and cleaning. I also realise that I should do some initial normalisation before filtering, then redo the normalisation.

I also decided to remove summary stats for library size, because I didn't think they were any more informative than the size itself.

For the differential gene expression analysis, I will go with the pipeline described in lecture.

I'm still not sure what a BCV plot shows, so I have to look into that later. I'll call it a day today, and I need to continue with testing hypotheses later.

# 2/8/2026

Biological coefficient of variance is a measure of how dispersed the gene expression values we have are. Higher values mean higher biological variance between replicates, where a value of >1 means there is very strong variability. Not a good sign because mine is kind of really high, but I personally would carry on with the analysis rather than simply remove stuff to make it look better. Since my data had fewer replicates to begin with. I am considering increasing the filtering threshold. I increased it from default values to min count 50, min total 75, but everything seems only slightly better. I think the best thing to do would be to just continue the analysis.

EdgeR pipeline:

* design matrix
* set up comparisons (contrasts) (THIS IS FROM LIMMA)
* estimate dispersal (estimatedisp)
* use that to fit model
* use model to find diff expressed genes

For differential expression, I set the p-value cutoff to be 0.05. This is a commonly accepted cutoff, and after correction we can be even more confident in the results.

I'm actually not sure how to find the final coverage of the dataset. Am I supposed to look for a fastqc file? Was this ever mentioned or did I miss it... :( I'm going to guess that it's how much of the original dataset our current 'working' dataset covers. final size/original size? Perhaps counts, because usually coverage refers to mapped reads right?

Ensembl keeps giving me errors where biomart can't connect. I've found that specifying a mirror helps.



