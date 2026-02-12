# Overview

In this journal entry, I will address the following questions/steps:

Find out the following information:

1. What sort of data is it? What sort of information does it offer us?
2. When and where was it published? Was it published?
3. Is this annotation set updated regularly or is it a static source?
4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
5. How is the data formatted and released? Does it exist in some sort of standard file format?
6. What identifiers are associated with these annotations?

# Entry

The database I chose is: [WikiPathways](https://www.wikipathways.org/organisms/human.html). 

1. WikiPathways is an open-source database that provides intormation on pathways in various organisms, including but not limited to humans. Each entry is a pathway (in either a disease condition or non-disease condition), and the database maps gene (or rather, gene products) and metabolites, as well as identifiers for them, onto pathways. The pathways are derived from published articles. The database is curated by the WikiPathways team and the community, and anyone can update it using the [WikiPathways plugin](https://pathvisio.org/plugins/wikipathways.html) for [PathVisio](https://pathvisio.org/).

2. It was first published in 2009, in PLoS One (Kelder et al., 2009). The latest publication for the project was in 2023, in Nucleic Acids Research (Agrawal et al., 2023). 

3. The website itself is being updated quite frequently according to the [github commits](https://github.com/wikipathways/wikipathways-database/commits), and entries are also curated [weekly](https://www.wikipathways.org/help.html#create).

4. Data from this database can be downloaded from the website itself. You can go to [this website](https://www.wikipathways.org/download.html) to select the file format you need, and download it [here](https://data.wikipathways.org/current/gmt/). There is also an API for downloading from the database, and there are packages in R and Python dedicated to pulling from this database. You can also access the data using the terminal through Bash scripting.

5. From the [download page](https://www.wikipathways.org/download.html) the pathways can be downloaded in various file formats, including standard formats like GMT, JSON, and XML. You can also download images of the pathways in various file formats.

6. What identifiers are associated with these annotations?

There are various identifiers used for different types of members of pathways, including:

* Gene products: Ensembl identifiers, NCBI gene
* Protein: UniProt identifiers
* Metabolite: various, including wikidata, hmdb, chebi, kegg.compound, cas, 

# References

Kelder, T., Pico, A. R., Hanspers, K., Van Iersel, M. P., Evelo, C., & Conklin, B. R. (2009). Mining biological pathways using WikiPathways web services. PLoS ONE, 4(7), e6447. https://doi.org/10.1371/journal.pone.0006447

Agrawal, A., Balcı, H., Hanspers, K., Coort, S. L., Martens, M., Slenter, D. N., Ehrhart, F., Digles, D., Waagmeester, A., Wassink, I., Abbassi-Daloii, T., Lopes, E. N., Iyer, A., Acosta, J. M., Willighagen, L. G., Nishida, K., Riutta, A., Basaric, H., Evelo, C. T., . . . Pico, A. R. (2023). WikiPathways 2024: next generation pathway database. Nucleic Acids Research, 52(D1), D679–D689. https://doi.org/10.1093/nar/gkad960

