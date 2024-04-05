# Assignment 2: Differential Gene Expression and Preliminary ORA


## Assignment 1 Recap 
The first step for A2 was to recap the steps and results of A1, where I selected my dataset, mapped genes to HGNC symbols, and filtered and normalized my data. I did not have any difficulties when doing this, as all that I had to do was transfer some of my code from A1 over to A2. The plots below show pre- and post- normalized data: 
![prenormalization](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/d005c73e-bb95-4aac-9363-eb1f66c5d812)

![postnormalization ](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/ec2e1f5b-cfd4-44d0-be73-700710439716)



## Differential Expression 
The next step in the process was Differential Expression- which involved calculating p-values to see which genes (if any) were significantly up-regulated or down-regulated between the two groups. In addition, correction for multiple hypothesis testing was also performed to ensure the effects of multiple hypothesis testing (false positives) does not affect our analysis. Afterwards, a heat-map visualization of the expression values for each gene was created, to identify any patterns. 

Here is an MA plot that displays the differential gene expression between our two groups of samples: pre- and post- ACT.

![image](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/1b0a83da-3cc8-4aff-9608-4d3933440176)

The following is a heatmap of our data, along with annotations, to see how the data seems to cluster. Based on what is shown in the heatmap below, there does seem to be some minimal clustering of genes that are overexpressed in some pre-ACT samples.

![image](https://github.com/bcb420-2024/Dhanya_Jagannathan/assets/113145355/2b2f9379-e42f-4fe0-bf96-0ec8c3334cc7)


## Over representation Analysis
The last step in A2 was to perform Over-Representation Analysis (ORA). ORA involved identifying whether any genes that were significantly differentially expressed are primarily found in certain pathways. This kind of analysis helped my see the bigger picture of what was going on in my data.  Essentially, our main goal here is to see whether our upregulated or downregulated genes all share some kind of common characteristic (maybe some of them are from the same pathway, etc). By doing this, we can then make conclusions about what kind of genes are overexpressed/underexpressed and ensure that it aligns with literature. This involved running g:profiler on up- and down-regulated genes. 

