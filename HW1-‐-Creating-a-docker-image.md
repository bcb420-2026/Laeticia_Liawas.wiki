# Overview

This journal entry details notes for creating a Dockerfile.

# Objectives

Create a docker file as detailed in the homework assignment 1.


# Duration
Estimated 30 mins; actual 1 hour-ish?

# Entry

I based this off of this [docker tutorial](https://docker-curriculum.com/#our-first-image), and the [bcb420 base image](https//hub.docker.com/repository/docker/risserlin/bcb420-base-image).

To create a new image, first I need to open a new plaintext file.

First we must specify the base image. Since we are building off of the bcb420 base image, I put the following to denote that:

`FROM risserlin/bcb420-base-image:winter2026`

Then, I write the following RUN commands to run the following R commands to install the packages DESeq2, pheatmap and enrichplot.

`RUN R -e 'BiocManager::install(c("DESeq2", "enrichplot")'`

`RUN install2.r -d TRUE -r "https://cran.rstudio.com" pheatmap`

These lines were modified from the Dockerfile in lecture 1. Note: be careful of quotation marks. In particular, make sure package names in RUN commands have "" around them.

After that, save this file as 'Dockerfile'. Then, cd into the directory with this file, run WSL, then run `docker build -t [NAME OF IMAGE] .`. NOTE: DO NOT FORGET THAT DOT AT THE END, IT DENOTES THE FILE WHERE THE DOCKERFILE IS LOCATED

With this command, docker will look for the Dockerfile in the directory given (which is the current working directory, denoted by .), and build it. If it asks to login, run docker login (make sure you are logged in at Docker desktop) (I think?). -t [NAME] lets us name the image, otherwise it will not have any name.

After successful building, the image should be available at the Images tab in the Docker desktop app. To test it out, we can run it the same way, but replacing the base image with the one we made:

`docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 laaeett/bcb420-laeticia-image`

Then, run RStudio as before.

For the notebook, I need to do the following:

* create a 5 by 10 matrix of random integers
* define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
* define row names as gene1, gene2, gene3 ...
* Compute the fold change for each gene

I assume that there is no specific way I need to do this? I sampled 50 numbers from 1 to 30 with replacement (`sample()`), then created a matrix from these numbers, then made a dataframe where each column i in the df = matrix[,i]/matrix[,i+5]. This is because each column in the matrix pairs up with the corresponding control column, which is 5 columns away from it. The notebook (and the dockerfile) has been pushed into the repo. 

# References

Isserlin, R. (2026). Lecture 1 - Docker. BCB420H1 S LEC0101 (Quercus). https://q.utoronto.ca/courses/415975/files/41111362?module_item_id=7359320.

Srivastav, R. (2025). Our First Image. A Docker Tutorial for Beginners. https://docker-curriculum.com/#our-first-image.