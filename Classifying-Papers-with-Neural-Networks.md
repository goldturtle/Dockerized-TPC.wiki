These instruction will show you how to classify papers using the Textpresso Neural Networks framework. If any instructions are unclear, feel free to drop us an email at textpresso (at) caltech (dot) edu.


# Start the Docker Image
## Prepare the Image

* Go to [textmining.textpresso.org/tpnn](http://textmining.textpresso.org/tpnn), choose the version directory and download the image `tpc-hmm-tpnn.tgz`.
* Load the Docker image
>
>  `docker load < tpc-hmm-tpnn.tgz`
>

## Prepare Directories and Files on Host System and Run the Docker Image
* Make your working directory and some sub-directories therein:
>
> `mkdir -p <full path of your classifier directory>`

> `mkdir -p <full path of your classifier directory>/tmp`

> `mkdir -p <full path of your classifier directory>/raw_files/pdf`

> `mkdir -p <full path of your classifier directory>/tpcas-1`
>
* Copy PDFs to `<full path of your classifier directory>/raw_files/pdf`

The classifying algorithm relies on a pool of articles that contain a training set, a set of papers to be classified, and other articles that will make up a 'background' of articles. Copy all PDFs of these articles into `<full path of your classifier directory>/raw_files/pdf`.

* Start the image. A bash shell within the container will be started:
>
>`docker run -v <full path of your classifier directory>:/data/textpresso -it tpc-hmm-tpnn bash`
>


# Prepare The Corpus
## vvv
# Train the Model
# Classify New Papers