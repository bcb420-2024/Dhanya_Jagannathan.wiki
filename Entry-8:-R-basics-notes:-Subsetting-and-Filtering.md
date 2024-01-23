### 1. Basics on Subsetting and Filtering

[]: extracts one or more elements. 
[[]]: extracts a single element. 
$: extracts a single element that is named. 

Note: a 'single element' should be atomic, and not a range/collection. 

Can specify the number of rows that we want in a vector: `plasmidData[c(1, 2), ]`. Can also use this method to extract multiple of the same row. 

`grep()`: will match substrings in strings and returns indices vector. 
Ex: `grep("Tet", plasmidData$Marker)`. Will look for the specified substring in the current column, and return the indices of the relevant positions that have that substring as a vector. 

`order()`: gives the indices of the elements (where the elements are sorted). 


### 2. Control Structures of R

Conditional expressions: anything that can be converted into TRUE or FALSE. 
Vectorized == can apply it to a whole vector of conditions at once. 



