## Recap Assignment 1 and 2

The first step of A3 was to recap assignments 1 and 2. I found this step relatively straightforward, and just took chunks of my code and results from A1 and A2 and inputted them into A3. I actually did not use the suggestion to add a file within an r code block, as when I tried that, my table of contents did not work properly. 

### Interpretation
The authors in the original paper concluded that in samples after Adoptive Cell Therapy,
there was an increase in the strength and number of tumor infiltrating lymphocytes
(TILSs), as well as an increase in interferon-activated myeloid T-cells (Barras 2024). 
This suggests that there seems to be an overall improved immune response towards 
the tumor after cell therapy. Upon looking at the over-representation results for
down-regulated and up-regulated genes, however, there does not seem to be much 
correlation between the papers findings and the over-representation results. 
The overrepresentation results list common metabolic process such as "small 
molecule metabolic process" and "mitochondrial ATP synthesis coupled electron 
transport" as top hits, but these are not indicative of anything as they are 
very general/broad processes

## Assignment 3

The main chunk of assignment 3 was to perform non-threshold Gene set Enrichment Analysis, and visualize the GSEA using Cytoscape (creation of an Enrichment Map), and lastly interpret and have a more granular understanding of the results.

### Non-threshold GSEA

There are a lot of existing gene set analysis algorithm that are non-thresholded, but I used GSEA, as it is very popular, and well trusted throughout literature (the number of citations it has tops all other methods). Initially, I wanted to use fGSEA, as my GSEA was not working on my desktop and R for some reason. I then realized that there was an issue with my ranks file, so I fixed that up and the R GSEA started working. I decided to use the R version, and once all my relevant files were generated, I set `run_gsea` to FALSE. In terms of gene sets, I used the ones from the BaderLab.

### Visualizing GSEA in Cytoscape

I did not really have any issues with this section. However, I had a lot of different clusters in my enrichment map, so I had a lot of figures in my report to capture this. 

The figure below shows the enrichment map representing gene sets for two groups: pre-ACT patients and post-ACT patients. Nodes in blue represent gene sets that are down-regulated in post-ACT patients. Nodes in red represent gene sets that are up-regulated in post-ACT patients: 

![image](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/e173b5e2-41fd-45f6-8802-b97aab2aaedb)


For my annotated network (figures below), I decided to annotate each gene set with its pathway name. I also decided to ensure that there are not any overlaps in cluster names, to ensure a clear image and no overlapping words. I also added a figure legend to both the images below: 
![image](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/d960ee2e-6d23-407b-aeaa-724e940c61b4)


![image](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/0c78d0ab-4c1b-4fd6-883e-4b6dd901bb27)

### Pathway/Theme to Investigate More Closely
The pathway that I chose to investigate in more detail was the FCERI MEDIATED NF-KB ACTIVATION pathway. I decided to choose this pathway as it is found in one of the most prevalent themes in our network above, and is up-regulated in post-ACT patients. Thus, I wanted to investigate it in a bit more detail, to see if I can find any information and insights as to why pathways that mediate release of inflammatory molecules are up-regulated. Below, I used STRING to generate the pathway as a gene network. I was unable to, however annotate the network or pathway with my log fold expression values and p-values, because every time I tried to import my rank file, and select gene names as the parameter, Cytoscape wouldn’t generate the correct output.

![image](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/4bace825-ffe7-4af0-abf4-dfca357b63b5)


