1. I first opened Docker and created a new Dockerfile in my bcb420 directory, and added the following lines to it (to create my image from the base image + install the two packages): 

  `FROM risserlin/bcb420-base-image:winter2024-arm64`

  `RUN R -r 'install.packages(c(“pheatmap”))'`

  `RUN R -e 'BiocManager::install("DESeq2")'`

2. I then ran this command to build the docker image: 

`docker build -t dhanyacustom .`

3. Afterwards, I ran this command, to create my container: 

`docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 dhanyacustom`

4. Lastly, I opened up http://localhost:8787/ and created my .rmd file that generates a random 5 x 10 matrix (genes by conditions) and computes fold change. I then pushed both the Dockerfile and .rmd file to my repo. 

