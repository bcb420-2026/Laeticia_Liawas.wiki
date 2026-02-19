# Overview

Notes for the week 1 reading, "The five pillars of computational reproducibility: bioinformatics and beyond" (Ziemann et al., 2023).

# Entry

<img width="464" height="361" alt="image" src="https://github.com/user-attachments/assets/195611e3-f909-4f65-8396-3dbf389cc50f" />


Figure 1 adapted from Ziemann et al., (2023).

## Importance

* Computational reproducibility is the ability to use materials from a past study to regenerate outputs. 

* Irreproducibility is reaching critical levels in the life sciences, even for computational analyses.

## Recommendations

### End-to-end automated processes

* Bioinformatic workflows need to be formalised into code whenever possible, from inspecting raw data to generating outputs. 

* Removes the need for manual steps, which are time-consuming and prone to error.

* Web-tools might undermine reproducibility for the sake of convenience. 

* Transferring data between compute platforms is not recommended.

* Data should be fetched by the code from a publicly accessibly location.

* However, manual steps e.g. data cleaning can be unavoidable. In this case, retain a raw copy along with cleaned data.

* Randomness also may be unavoidable, e.g. t-SNE. Could set a seed.

* Have a master script that coordinates the execution of different parts to reduce need for commands for reproduction.

* Use free and open-source software.

### Literate programming

* Combining chunks of analytical code with human-readable text as explanations.

* e.g. Sweave, R Markdown/Quatro, Jupyter notebooks

* Provenance of any result can be shown, saves time, accommodates extensive documentation, outputs are arranged, amenable to version control, outputs free from code errors, output formats are flexible.

### Code version control and persistent sharing

* e.g. Git, Mercurial, Subversion

* Keeps complete history of code changes over time, helps collaboration and project management, helps resolve issues, supports documentation best practices, makes work easily shareable, protects against code loss.

### Compute environment control

* Updates to software caan affect results.

* Report exact versions of all software and packages, make archival copies

* Use virtual machines -- runs a system-in-a-system, but size is relatively large

* Use containers -- more lightweight than VMs because shares some parts of the host OS. e.g. Docker.

* Use a package/environment manager system e.g. Conda, Guix. can have different versions of R or Python in the same host system.

* Share these tools as part of the publication process.

* Deposit images into BioContainers registry to ensure long-term availability

### Persistent data sharing

* Facilitates reproduction and auditing, increases efficiency, can uncover inadvertant errors and research integrity problems. 

* Data needs to be findable, accessible, interoperable, reusable. 

* Deposit to a specialised repository if possible, avoid commodity cloud storage, avoid large supp. files, archive and share raw data based on existing standards for the discipline, use machine-readable file formats (e.g. CSV/TSV, XML, JSON, HDF5, Apache Parquet), provide detailed metadata.

* Archive reference data vital to the analysis, e.g. gene function annotation sets

### Documentation

* Methods section should be detailed enough that other researchers can understand and replicate analysis with similar results. 

* Include software and package versions, parameter settings, config files. 

* MDAR checklist for assisting in comprehensive methodological reporting in lifesci.

* Consider depositing protocols in relevant repositories, e.g. protocols.io, Zenodo. Should have a README file, detailed enough with exactly what is needed to reproduce analysis, e.g. RAM, CPU, GPU, software reqs like OS, dependencies, container engine. Also, inputs/outputs and where to find outputs

* Test instructions every time the codebase is updated.

### Continuous validation

* Regular code testing for the above principles

* Incorporate tests at key points in the data analysis, e.g. QC, cleaning, stats, summary of findings

* Recommended to use a dedicated testing package, e.g. testthat (R), pytest (Python).

* Literate programming can be used for validation of outputs

* Automatic execution and testing of code base whenever changes are made.

# References

Ziemann, M., Poulain, P., & Bora, A. (2023). The five pillars of computational reproducibility: bioinformatics and beyond. Briefings in Bioinformatics, 24(6). https://doi.org/10.1093/bib/bbad375