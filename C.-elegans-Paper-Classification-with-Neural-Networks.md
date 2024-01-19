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
that is located in the classifier/ directory.
The system allows for incremental classifications, i.e., you can add more files into the directory and run the classification again. The script compares files in the fulltext.text/ directory with the fulltext.span/ directory, and only new files are processed. If you want to run a classification from scratch, delete all files within the fulltext.span/ directory.
* Start the Docker Image
Run
>
> `./run_tpnn.sh <full path of classifier directory>`
>
This gets you into a bash shell within the Docker container.
* Run the Classification
Change to the directory /data/textpresso/ with
>
> `cd /data/textpresso`
>
and then run
>
> `./classifyPapers.3.0.sh`
>

## Results

### records/ Directory

### html/ Directory