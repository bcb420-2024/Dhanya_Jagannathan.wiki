## Recap Assignment 1 and 2

The first step of A3 was to recap assignments 1 and 2. I found this step relatively straightforward, and just took chunks of my code and results from A1 and A2 and inputted them into A3. I actually did not use the suggestion to add a file within an r code block, as when I tried that, my table of contents did not work properly. 

## Assignment 3

The main chunk of assignment 3 was to perform non-threshold Gene set Enrichment Analysis, and visualize the GSEA using Cytoscape (creation of an Enrichment Map), and lastly interpret and have a more granular understanding of the results.

### Non-threshold GSEA

There are a lot of existing gene set analysis algorithm that are non-thresholded, but I used GSEA, as it is very popular, and well trusted throughout literature (the number of citations it has tops all other methods). Initially, I wanted to use fGSEA, as my GSEA was not working on my desktop and R for some reason. I then realized that there was an issue with my ranks file, so I fixed that up and the R GSEA started working. I decided to use the R version, and once all my relevant files were generated, I set `run_gsea` to FALSE. In terms of gene sets, I used the ones from the BaderLab.

### Visualizing GSEA in Cytoscape

I did not really have any issues with this section. However, I had a lot of different clusters in my enrichment map, so I had a lot of figures in my report to capture this. 

### Pathway/Theme to Investigate More Closely

The pathway that I chose to investigate in more detail was the Mefenamic Acid Action Pathway. I decided to choose this pathway as it is found in one of the most prevalent themes in our network above, and also plays a role in treating inflammation. Thus, I wanted to investigate it in a bit more detail. Below, I used STRING to generate the pathway as a gene network. I was unable to, however annotate the network or pathway with my log fold expression values and p-values, because every time I tried to import my rank file, and select gene names as the parameter, Cytoscape wouldn’t generate the correct output. So unfortunately, I had to leave that as is. 

