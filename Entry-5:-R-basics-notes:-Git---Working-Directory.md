### 1. Git Version Control 

`Version Control`--> `Git`--> enter repo URL

### 2. Working Directory
To locate files in computer, need to specify filename and its directory. Working directory is assumed if no path is specified. `getwd()` lists the current path of the Working Directory. Can change the working directory using `setwd()`. When working on a project, sometimes you want to start in your working directory right away instead of typing the setwd() command. This can be done in an R script called .Rprofile. Other things that could go into .Rprofile are libraries, constants and preloaded functions. `ls()` lists the current workspace contents. 

### 3. Help in R
`help()` or `?<function name>`: help in understand what a particular function does, etc. 
`apropos(<keyword>)`: finds list of functions that have keyword. Case-sensitive. 
`dput()` and `head()`: use these functions to create a small, reproducible dataset s.t. a helper can easily understand and decide how to help you. Aka, always post minimal code that reproduces your error.
 


