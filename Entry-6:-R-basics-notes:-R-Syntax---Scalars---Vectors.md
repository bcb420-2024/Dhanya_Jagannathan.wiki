### 1. Simple R commands + Variables

R command line can evaluate expressions (like mathematical ones, boolean, etc). 
Example from chapter notes: `tail(numbers, 1)` returns the last (1) element of vector 'numbers'. The second parameter indicates how many elements to return starting from the end. 

`numbers <- sample(1:20, 5)`: assigns a vector of 5 random numbers sampled from 1-->20. 

Putting parentheses around entire expressions evaluates the expression and then prints the result. 
Note: All data types in R can be assigned to variables. 


### 2. Overview

Scalars- single, atomic values. 
Vectors- Sequence of scalars, all elements must all be of the same type. 
Matrices- Vectors with one or more dimensions. 
Data frames- think of them like spreadsheets; all columns (think of them as vectors) have same number of elements (length), and columns can have different data types (one column can be all strings, another column can be all booleans, etc). 
Lists- a vector but better, elements dont have to be atomic, and dont all have to be of the same type. List elements can be matrices, functions, other lists, etc. 


### 3. Scalars

Think of them as single element vectors (with length of 1). NOTE: R does not follow python indexing rules (first element is index 1). So technically, you can index scalars. 
If you type a function name without parentheses, it will return the functions source code. 
Scalar types have modes: logical, numerical, character. 

`matrix(1:4, nrow=2)`: Two row matrix storing the values 1-4. 

`1:6 > 4`: Vectorized operations; boolean operation will take place for every element in sequence 1:6. 
`c <- 7L`: If you want a number to be an integer, and not the default floating point number, write it with an 'L' after. 

### 4. Vectors

There are lots of ways to retrieve specific elements from a vector. 

`head()`: retrieves the first n vector elements. 

`tail()`: retrieves the last n vector elements.

The range operator (the colon, e.g., 1:4) makes a sequence and returns it in a vector (can write sequences in vectors). 

`seq(from, to, by)`: generates a vector from some number to some number (inclusive), with a step size. 

Lets say myVec is a vector of integers. If we say something like `myVec > 4`, we will get a vector of booleans (each element in the boolean vector corresponds to whether the corresponding element in myVec at that index is > 4). Logical vectors can be used for filtering: 

`myVec[myVec > 4]`: returns all the values in myVec that are greater than 4. 

`(1:20)[c(TRUE, FALSE)]`: returns all odd numbers of the sequence from 1-->20. The logical vector is reused for each element in the sequence, and the subsetting only returns the values with true (the odd ones). 

`names()`: retrieves names. 

Also note that vectors are mutable, they can grow and shrink: 

`x[4] <- 4; x`: adding the value 4 to vector x. 

You can also add to any index of choice, and the empty indices will be filled with 'NA'. 

`(x <- x[-(5:6)])`: Here, you are reassigning the vector x to the original vector x but with elements at index 5 and 6 removed (reassigning).

Many of the functions we use on vectors are executed on every element of the vector (these are called vectorized operations). 

### Matrices + other objects

Matrices are used to represent multi-dimensional data. Vectors are just constrained matrices where nrow and ncol are fixed. So, matrices also follow that all matrix elements must be of the same type. 

`dim()`: allows us to specify the size of each dimension in matrix. Ex: `dim(a) <- c(2,6)`, where 'a' is a sequence of numbers (basically splitting up 'a' into rows and columns). Dim also tells us the number of rows and columns in a matrix. `nrow()` and `ncol()` give the number of rows and columns in a matrix, respectively. 

`rbind()`: allows us to join two vectors into a matrix. Ex: `m1 <- rbind(a, b)` binds two vectors/matrix + vector together to create a matrix, but binds it as two different rows. 

`cbind()`: similar to 'rbind()', but joins two vectors as columns (vertically). 


