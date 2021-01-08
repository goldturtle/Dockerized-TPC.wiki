

# Build Images
## Build ubuntu-tpc-hmm
1. Clone the [libtpc](https://github.com/TextpressoDevelopers/libtpc) repository.
2. Change to the branch hmm
3. Build the image
> 
> `docker build --no-cache -t ubuntu-tpc-hmm`.
>

## Build tpc-full-hmm and tpc-lite
1. Clone the [docker-tpc-hmm](http://home.goldturtle.org:8980/goldturtle/docker-tpc-hmm) repository.
2. Build the tpc-full-hmm image
>
> `docker build -f Dockerfile-full -t tpc-hmm-full`.
>




