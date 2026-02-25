# Overview

Entry for the G:Profiler homework assignment. There are questions I need to answer.

# Entry

I used this [gene list](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt), with the [web-based G:Profiler] (https://biit.cs.ut.ee/gprofiler/gost). You can either copy paste your gene list, or upload a file i.e. text file.

<img width="1485" height="652" alt="image" src="https://github.com/user-attachments/assets/0376fd38-ad52-4bd3-8f19-dcbc96d738df" />

Paste the gene list in the box. Under the "Data sources" dropdown, I picked Reactome, Go biologoical process, and Wiki pathways only. Under the "Advanced options" dropdown I chose Benjamini Hochberg for the significance threshold option. All other options were kept constant. I used this G:Profiler version -- `g:Profiler version e113_eg59_p19_6be52918, database updated on 23/05/2025`.

## Questions

1. What is the top term returned in each data source?

<img width="1450" height="208" alt="image" src="https://github.com/user-attachments/assets/a6f10974-33a7-46f2-93ed-f2846b2ad9e6" />

Based on the top result for each source as shown in the detailed results pane:

**GO:BP** -- immune system process
**Reactome** -- Immune system
**WikiPathways** -- TYROBP causal network in microglia

<img width="1489" height="371" alt="image" src="https://github.com/user-attachments/assets/6a07a6d0-0df9-48e2-b19a-e9870599e6db" />

<img width="1501" height="231" alt="image" src="https://github.com/user-attachments/assets/364b9f6c-2afa-42f2-8438-205d3dc22314" />

<img width="1649" height="326" alt="image" src="https://github.com/user-attachments/assets/63f6e17c-22a5-417e-8f9a-86185aaba183" />

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

2871, 2085 and 60, respectively.

3. How many genes from our query are found in the above genesets?

291, 217, and 27, respectively.

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes, the results changed. There are less results now, and they are more specific.

<img width="1484" height="603" alt="image" src="https://github.com/user-attachments/assets/c080a053-d124-4d5d-8123-d66d8a1882a4" />

<img width="1736" height="535" alt="image" src="https://github.com/user-attachments/assets/e324ab18-d153-4598-acf0-3d9150f4f9a3" />

<img width="1555" height="428" alt="image" src="https://github.com/user-attachments/assets/cbe1e278-8d2e-46b3-b56b-5e7f129f1e9a" />

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

I think it represents the immunoreactive cancer expression subtype (G. M. Chen et al., 2018). The terms that come up from the ORA are mostly related to the immune system.

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

The gene is not found annotated in any of the pathways when we reduce the max gene set size. However, if we return it to the default settings, I can see that it is associated to terms relating to T-cells (i.e. activation, proliferation), based on the most 'specialised'/specific terms. It wasn't associated with any terms from Reactome or WikiPathways.

# References

Chen, G. M., Kannan, L., Geistlinger, L., Kofia, V., Safikhani, Z., Gendoo, D. M., Parmigiani, G., Birrer, M., Haibe-Kains, B., & Waldron, L. (2018). Consensus on molecular subtypes of High-Grade serous ovarian carcinoma. Clinical Cancer Research, 24(20), 5037–5047. https://doi.org/10.1158/1078-0432.ccr-18-0784