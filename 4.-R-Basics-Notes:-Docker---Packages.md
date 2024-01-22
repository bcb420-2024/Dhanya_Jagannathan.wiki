### 1. Docker Basics 

One of the best solutions to reproducibility issues in bioinformatics pipelines is to contain the workflow in its own environment. Docker is one program that allows for this compartmentalization. This course will use the `[bcb420-base-image:winter2024](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image)` docker image to run all submitted R notebooks. A 'container' is an instance of an image. Image is built based on a set of commands in Dockerfile. 

Container: an image instance; self-contained system; multiple containers can be derived from same image. 
Image: has blueprint for container (with necessary packages, etc) and is built from Dockerfile. 

### 2. R Packages

You can first install an R package, and use its functions by prefixing w/ package name, double colon and the function. Like: `package::function())`. You can also import a package by typing for ex `library(sequinr)`. This is less lines, but it doesn't really specify exactly which package an R function that you may use comes from. Note: a package does not have to be loaded in order for it to be used. 

Some basic commands in R Studio: 

`library()`: lists all packages installed on computer

`search()`: shows which packages are currently loaded

`install.packages(...)`: command to install a package 

`library(help='<package name>'`): shows package info 

`ls("package:<package name>")`: lists all of the package functions

`?<package name>::<function name>`: what does method 'a' do. Can also add actual example inputs in <function name>. 

`data()`: what is example data in package? Can load things and describe their data. 


