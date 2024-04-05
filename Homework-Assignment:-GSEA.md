## Setting Up GSEA in R

In order to set up GSEA in R, I used the instructions outlined [here ](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html). 
I first used docker with the bcb420 image, to open up an R window. There are a lot of existing gene set analysis algorithm that are non-thresholded, 
but we will be using GSEA, as it is very popular, and well trusted throughout 
literature (the number of citations it has tops all other methods). We will 
also be using gene sets from the BaderLab.

I then defined the path to the shell script to run command line GSEA on: 

`gsea_jar <- "GSEA_4.3.3/gsea-cli.sh"`

I then set up a rank file: 

`rnk_file <- "MesenvsImmuno_RNASeq_ranks.rnk"`

Then downloaded the necessary gene sets from Bader Lab: 

`gmt_url = "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"`

I then rank GSEA using the following parameters: 

`run_gsea <- TRUE
if(run_gsea){
  command <- paste("",gsea_jar,  
                   "GSEAPreRanked -gmx", gmt_file, 
                   "-rnk" ,rnk_file, 
                   "-collapse false -nperm 1000 -scoring_scheme weighted", 
                   "-rpt_label ",analysis_name,
                   "  -plot_top_x 20 -rnd_seed 12345  -set_max 200",  
                   " -set_min 15 -zip_report false ",
                   " -out" , getwd(), 
                   " > gsea_output.txt",sep=" ")
  system(command)
}`

`gmt_file`: This file denotes the genesets we will be using, which is why I specified it in the command above

`rnk_file`: This file denotes the rank file containing all our genes and their associated ranks. This is necessary for the GSEA analysis, as we need a list of genes to determine key up- and down-regulated pathways. 

`-nperm 1000`: We decided to set the number of permutations to 1000, to ensure our analysis is accurate. 

`-set_max 200`: We want to ensure that our analysis does not give gene sets that have a very large size, as if this is the case a lot of our ranked would fall into this gene set pathway, giving a misleading result. 

`-set_min 15`: We want to ensure that the gene sets in our analysis have at least some genes (>15) present so that we dont get misleading tophits (Ex: gene sets with 2 genes and those two genes are found in rank file, would lead to a misleading result). 

## Results
**1. What is the top gene set returned for the Mesenchymal sub type (+ additional stats)?** The top gene set returned for the Mesenchymal subtype is `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`, with a pvalue of 0.00, ES of 0.865, NES of 2.55, FDR of 0.00. There are 146 genes in leading edge, and the top gene associated with this gene set is FBN1 

**2. What is the top gene set returned for the Immunoreactive subtype (+ additional stats)?** The top gene set returned for the Immunoreactive subtype is `HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE`, with a pvalue of 0.00, ES of -0.855, NES of -3.009, FDR of 0.00. There are 79 genes in leading edge, and the top gene associated with this gene set is PROCR



