These instruction will show you how to classify papers using the Textpresso Neural Networks framework. If any instructions are unclear, feel free to drop us an email at textpresso (at) caltech (dot) edu.


# Start the Docker Image
## Prepare the Image

* Go to [textmining.textpresso.org/tpnn](http://textmining.textpresso.org/tpnn), choose the version directory and download the image `tpc-hmm-tpnn.tgz`.
* Load the Docker image
>
>  `docker load < tpc-hmm-tpnn.tgz`
>

## Run the Docker Image
* Make your working directory:
>
> `mkdir -p <full path of your classifier directory>`
>
* Start the image. A bash shell within the container will be started:
>
>`docker run -v <full path of your classifier directory>:/classifier -it tpc-hmm-tpnn bash`
>


# Prepare The Corpus
## vvv
# Train the Model
# Classify New Papers