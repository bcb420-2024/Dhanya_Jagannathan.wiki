# Entry 2: Docker Set‐up

After setting up my repository + wiki, the next step is to get docker configured:  

1. I first installed [Docker](https://www.docker.com/products/docker-desktop/) for my M1 Mac. 

2. Next, I opened up a terminal window navigated to the directory where I would like to store all of my bcb420 code, and typed the following command: `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64` The `arm64` tag is to make sure that I use the appropriate image for Mac. 

3. Now that I have created a container from the image, I go to `http://localhost:8787/`, and create a random test rnotebook. I then exit out of the container by typing `ctrl-C` in the terminal, and verify that my test notebook file was successfully created and saved to my specified local directory. 