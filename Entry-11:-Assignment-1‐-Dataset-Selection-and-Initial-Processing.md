# Assignment 1: Dataset Selection + Initial Processing


## Dataset Selection 
Initially, I was thinking of just choosing a dataset that satisfies the general technical requirements of having enough samples, not from too long ago, etc. However, I soon realized that if the dataset is not of interest to me, then I would have a difficult time doing the downstream assignments. So, I was luckily able to find a really interesting dataset from a study involving adoptive cell therapy.

The expression dataset that I have selected is [GSE221253](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE221253), which I took from the GEO expression data repository. This [study](https://www.science.org/doi/10.1126/sciimmunol.adg7995) took samples from 13 patients having metastatic melanoma and performed RNAseq analysis, along with other analyses like spatial proteomics and scRNAseq, on tumor tissues before and after the cell therapy (pre- and post-ACT) in order to gain a better understanding of the interactions and cell states within the tumor microenvironment throughout treatment. For the RNAseq experiment, this resulted in a total of 26 samples, and 13 in each condition (two for each patient, and the experimental conditions being pre- and post-ACT treatment). I decided to choose this dataset because I am really interested in cell and gene therapies as well as synthetic biology. The field of editing cells ex-vivo, to cure various diseases is very interesting to me.


## Initial Processing 
In order to do the initial processing steps to prepare my dataset for future assignments, I read up on the class lecture notes that went over how to download the dataset, how to map to HUGO symbols, and how to filter and normalize the dataset. I also learned a lot of cool neat R techniques along the way, when figuring out how to make my RNotebook as clean and concise as possible. As I worked through typing up the RNotebook, I realized the importance of reproducible research, and how it really enables people to replicate analyses of interest without having to worry about dependencies, extra packages, extra softwares, etc. I first started out my notebook by importing relevant packages that I will be using. 

### Information on Dataset Samples
Based on some supplementary files associated with the paper, each patient constitutes two samples (one taken at pre-ACT, and another taken after ACT). The table I generated in my R notebook show additional sample information like what kind of tissue the samples came from. **This experiment contains 13 biological replicates (13 patients). I am also not quite sure whether there are technical replicates associated with this experiment, and don't know how to handle that quite yet**

### Downloading Data 
Now that we have thoroughly analysed the sample information, we need to actually obtain the gene expression counts data. We first look at what supplementary files exist associated with the experiment, and download necessary data. 

`supplementary_files = getGEOSuppFiles(dataSetId, fetch_files = FALSE)
supplementary_files[[1]] `

`directory <- file.path(getwd())

missing <- supplementary_files[[1]][!unlist(
  lapply(supplementary_files[[1]], FUN=function(x) {
    file.exists(
      file.path(directory, dataSetId, x)
    )
  })
)]

# download the missing supplementary file
if(length(missing) == 1) {
  #get supp file
  supp_files = getGEOSuppFiles(dataSetId, 
                            filter_regex = missing[1], 
                            baseDir = directory, 
                            fetch_files = TRUE)
}
`
### Mapping to HUGO Gene Symbols

940 genes from our original gene expression table were unable to be mapped to HUGO gene symbols. This is actually not that bad! In addition, **there does not seem to be expression values that were not unique for specific genes**. 

### Dataset Filteration and Normalization 

Sample based normalization ensures to adjust for variations in the data and also allows for between sample comparisons. The first code block outputs a density plot of the gene expression data BEFORE filtration and normalization. 
The next couple of code blocks after, filters out the genes with low counts, and performs TMM normalization. Below plots represent pre- and post- normalized data. 
![prenormalization](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/2af0f24a-66b5-4bef-af58-04383f99b6f7)

![postnormalization ](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/ee8077b1-2a17-48e6-9cda-fa2923884a22)


