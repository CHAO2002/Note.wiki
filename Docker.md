# Architecture

![The architecture of Docker](https://docs.docker.com/images/Container%402x.png)

# Instruction

1. `docker build [OPTIONS] PATH|URL|-` Build an image from a Dockerfile

* `--tag , -t` Name and optionally a tag in the ‘name:tag’ format
* `--build-arg` Set build-time variables
* `--no-cache` Do not use cache when building the image

2. `docker run [OPTIONS] IMAGE [COMMAND] [ARG...]` Run a command in a new container

* `--name` Assign a name to the container
* `--interactive , -i` Keep STDIN open even if not attached
* `--detach , -d` Run container in background and print container ID
* `--volume , -v` Bind mount a volume
* `--workdir , -w` Working directory inside the container