# Overview

Notes for the week 1 reading, "Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers" (Wratten et al., 2021).

# Entry

<img width="970" height="560" alt="image" src="https://github.com/user-attachments/assets/5671e6b4-7ab8-4dfe-b870-9e8a8e9ce503" />

Table adapted from Wratten et al. (2021).

This paper details the benefits of including workflow managers in one's bioinformatics pipeline.

## Data provenance 

* Any change in software, parameters or reference annot. can alter results.
* Data provenance describes the trail of methods, versions and args that were used to generate a set of files.
* Workflow managers automate the process of input params and software tool version tracking.

## Portability

* Executing the same pipeline in different machines can still be impossible owing to missing dependencies or incompatible software versions.
* Workflow managers utilise package managers and containerisation software.
* Package managers e.g. Homebrew, Conda, automate process of installing and configuring software, enabling users to obtain all tools with a single command.
* Containers are virtualisation software which allow packaging and distribution of pipelines together with their corresponding dependencies, e.g. Docker, Singularity, repositories like Dockstore, BioContainers.

## Scalability

* Being able to run the pipeline at any scale in a fast and resoure- and cost- efficient way
* Resource management is important
* Done by workflow managers through parallelisation in a number of ways.
* Also achieved beyond local infrastructure through built-in support for high-performance computing environments, cloud computing services.

## Re-entrancy

* Many workflow managers offer the ability to resume analysis from an intermediate step after error or manual intervention, e.g. by caching intermediate results.

## Choosing tools

* Tradeoffs include ease of use, flexibility, feature richness, availability of learning resources, access to preimplemented pipelines, differences in portability and scalability. 
* Also personal considerations e.g. programming lang. prefs, access to local community, institutional support, uptake by global community, long-term support, active development.

### Graphical

* Galaxy
* KNIME

### Domain-specific language

* Nextflow - similar to Groovy language
* Snakemake - similar to Python language, conceptually like Make

### Programming library based

* SciPipe - Go
* Luigi - Python
* Support fewer features

### Workflow specifications

* CWL
* WDL
* Tools have been developed to read these filetypes

### Ready to use pipelines

* From pipeline collections
* Uncurated, curated and community-curated
* Galaxy Community project, KNIME Hub
* snakePipes, GenPipes, BioWDL
* nf-core project, Snakemake-Workflows
* Enable citability for pipelines

# References

Wratten, L., Wilm, A., & Göke, J. (2021). Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers. Nature Methods, 18(10), 1161–1168. https://doi.org/10.1038/s41592-021-01254-9