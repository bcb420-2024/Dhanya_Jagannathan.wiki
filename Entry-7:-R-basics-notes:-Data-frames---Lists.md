### 1. Basic Commands + Operations on Dataframes

Reading in a data frame: 

`( plasmidData <- read.table(
                    file.path("data_files","plasmidData.tsv"),
                    sep="\t",
                    header=TRUE,
                    stringsAsFactors = FALSE) )`

`rownames(plasmidData) <- plasmidData[ , 1]`: assigning the rownames of the data frame to be the first column vector of plasmidData. 

`$names`: gets the names of the columns of the data frame. 

`$row.names`: gets the names of the rows in the df. 

`x <- plasmidData[2, ]`: x is a data frame and NOT a vector, since it contains different types. 

To retrieve a row (or column) in the df, you can refer to it by using the specific row/column name. We can also remove rows in the df: `plasmidData <- plasmidData[-2, ]`.

We can also use rbind to bind back a row to a df. Ex: `plasmidData <- rbind(plasmidData, x)`. Or, we can add a new row from scratch using rbind.  

### 2. Lists

R lists are just "ordered collections of components", and these components can be of different types. Components can be of different size. `list()` function creates lists. List elements are accessed with double brackets, or by the elements name (if the element is given one). Ex: `pUC19[[2]]` or `pUC19$ori`. 

Function that iterated over all list elements: `lapply()`: `lapply(plasmidDB, function(x), {return(x$ori)})- this command applies the function to all items in the plasmidDB list, and returns the ori attribute of each element. 




