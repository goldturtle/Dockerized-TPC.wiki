These instructions are based on an updated version of the Neural Network (NN) software.

## Deploy Working Directory
Change to the directory you want the classifier directory to be hosted in and unpack the tar file:
>
> tar xvfz classifier.tgz
>
Then change into the classifier directory
>
> cd classifier
>
## Load the docker image
>
>  `docker load < tpnn.docker.image.tar.gz`
>
## Populate the Text Directory
Put plain text files of documents that are to be classified in the directory
>
> fulltext.text
>