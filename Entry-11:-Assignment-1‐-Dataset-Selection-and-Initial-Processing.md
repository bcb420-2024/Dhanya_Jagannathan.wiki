# Assignment 1: Dataset Selection + Initial Processing


## Dataset Selection 
Initially, I was thinking of just choosing a dataset that satisfies the general technical requirements of having enough samples, not from too long ago, etc. However, I soon realized that if the dataset is not of interest to me, then I would have a difficult time doing the downstream assignments. So, I was luckily able to find a really interesting dataset from a study involving adoptive cell therapy.

The expression dataset that I have selected is [GSE221253](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE221253), which I took from the GEO expression data repository. This [study](https://www.science.org/doi/10.1126/sciimmunol.adg7995) took samples from 13 patients having metastatic melanoma and performed RNAseq analysis, along with other analyses like spatial proteomics and scRNAseq, on tumor tissues before and after the cell therapy (pre- and post-ACT) in order to gain a better understanding of the interactions and cell states within the tumor microenvironment throughout treatment. For the RNAseq experiment, this resulted in a total of 26 samples, and 13 in each condition (two for each patient, and the experimental conditions being pre- and post-ACT treatment). I decided to choose this dataset because I am really interested in cell and gene therapies as well as synthetic biology. The field of editing cells ex-vivo, to cure various diseases is very interesting to me.


## Initial Processing 
In order to do the initial processing steps in order to prepare my dataset for future assignments, I read up on the class lecture notes that went over how to download the dataset, how to map to HUGO symbols, and how to filter and normalize the dataset. I also learned a lot of cool neat R techniques along the way, when figuring out how to make my RNotebook as clean and concise as possible. As I worked through typing up the RNotebook, I realized the importance of reproducible research, and how it really enables people to replicate analyses of interest without having to worry about dependencies, extra packages, extra softwares, etc. 
