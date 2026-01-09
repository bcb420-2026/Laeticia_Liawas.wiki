# Overview
Docker is similar to a virtual machine, but for specific software. For example, you can use images of a software (e.g. RStudio) and use it through Docker containers. One of the uses for it is that you don't need to face difficulties when the tools you want to use are only available for certain versions of programmes or languages. For example, if you have been using R 4.4 but the tool you want only works with 4.5, then you can complete one part of your work in an image of a container with one version, and continue it in an image for a container for the other version. This entry is about opening a Docker image.

# Objectives
* Install and run a docker image of the course base image (bcb420-base-image:winter2026).

# Duration
Estimated 30 mins; actual 1 hour?

# Entry
To use docker you need to install it first (https://www.docker.com/products/docker-desktop). For the laptop I am currently using (Windows, Intel chip), I used the AMD64 installer. 

Then, to use a docker container, I first needed the container for the course. In the GUI, I searched for the bcb420-base-image and pulled the one with the winter2026 tag. This container has RStudio with some useful CRAN/Bioc packages installed.

You can use the GUI to run the image, but you can also use the terminal. I think that the latter is easier.

### Steps:

1. Open the terminal and cd into the directory you want **DO NOT forget this or else stuff wont save at the place you expect them to**. In this course I have cloned the course repo, and I should cd into the local copy of the repo going forward (bcb420). Then launch WSL. (Not sure if you can do it in Powershell, but I can't get it to work? So might as well launch WSL)

2. Run the command: `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026`
PASSWORD is to set the rstudio password (username is rstudio), doesn't matter if multiple users are not using this.
-v "$(pwd)":/home/rstudio/projects is so that any files we create can be saved to my own machine.
-p 8787:8787 is to specify the port that will be used to open RStudio.

3. Go to `localhost:8787` (or whatever port # is specified in the -p option), and login to RStudio with the username `rstudio` and the password denoted in `PASSWORD=`.

4. When done, save everything, close the window and terminate the program by Ctrl + C. If you do this, all processes will be forcibly terminated so be sure to save everything. Files on the desktop will show up in the /projects directory on the docker RStudio.

5. When relevant, push changes to github.

# References

Isserlin, R. (2026). Lecture 1 - Docker. BCB420H1 S LEC0101 (Quercus). https://q.utoronto.ca/courses/415975/files/41111362?module_item_id=7359320.