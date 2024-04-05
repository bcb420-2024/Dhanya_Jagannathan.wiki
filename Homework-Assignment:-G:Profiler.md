In this homework assignment, I will be taking a list of genes, and runnng g:profiler on them to perform a thresholded gene set analysis. I will be taking data from Reactome, GO Biological Pathways, and Wiki Pathways. In order to correct for multiple hypothesis testing, I will be performing the Benjamin Hochberg test. 

To run g:profiler, I used this [website ](https://biit.cs.ut.ee/gprofiler/gost). 


## Questions

**1. What is the top term returned in each data source?** 
* The top term returned in GO:BP was 'immune system/immune response'. 
* The top term returned in Wiki Pathways (WP) is 'TYROBP causal network in microglia' 
* The top term returned in Reactome (REAC) is 'immune system/adaptive immune system'

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**
* There are 2776 genes in the 'immune system' geneset (GO:BP)
* There are 60 genes in 'TYROBP causal network in microglia'(WP)
* There are 2052 genes in 'immune system/adaptive immune system' (REAC)

**3. How many genes from our query are found in the above genesets?**
* There are 425 genes in the 'immune system' geneset (GO:BP)
* There are 294 genes in 'TYROBP causal network in microglia'(WP)
* There are 332 genes in 'immune system/adaptive immune system' (REAC)

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?** 
Yes, this drastically reduced the number of returned genesets by placing a threshold for the number of genes per gene set. 

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?** I think this list most likely represents the immunoreactive cancer expression subtype, as there are a lot of immune system related terms that appear as gene sets form each of the data sources above. 

## Thoughts

I felt this homework assignment really helped me prepare for A2, as A2 is where we perform thresholded gene set analysis. In terms of homework difficulty, I did not find it difficult at all, and the instructions were very straightforward. I also liked how the g:profiler results show detailed graphs with different colors- it is very user friendly. 
