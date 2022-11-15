# Architecture

![The architecture of Docker](https://docs.docker.com/engine/images/architecture.svg)

# Instruction

## Create and execute related
1. `docker build [OPTIONS] PATH|URL|-` Build an image from a Dockerfile

* `--tag , -t` Name and optionally a tag in the ‘name:tag’ format
* `--build-arg` Set build-time variables
* `--no-cache` Do not use cache when building the image

2. `docker create [OPTIONS] IMAGE [COMMAND] [ARG...]` Create a new container

* `--name` Assign a name to the container
* `--interactive , -i` Keep STDIN open even if not attached

3. `docker run [OPTIONS] IMAGE [COMMAND] [ARG...]` Run a command in a new container

* `--name` Assign a name to the container
* `--interactive , -i` Keep STDIN open even if not attached
* `--detach , -d` Run container in background and print container ID
* `--volume , -v` Bind mount a volume
* `--workdir , -w` Working directory inside the container

4. `docker exec [OPTIONS] CONTAINER COMMAND [ARG...]` Run a command in a running container

* `--interactive , -i` Keep STDIN open even if not attached
* `--tty , -t` 	Allocate a pseudo-TTY (assign a terminal)

*`docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]` Create a new image from a container’s changes

***This is convenient but not Recommended because comparing to Dockerfile, it is hard for user know what environment of committed image installed exactly**

* `--author , -a` Author (e.g., “John Hannibal Smith hannibal@a-team.com”)
* `--change , -c` Apply Dockerfile instruction to the created image
* `--message , -m` Commit message

## Printer Related
1. `docker ps [OPTIONS]` List containers

* `--all , -a` Show all containers (default shows just running)
* `--format` Pretty-print images using a Go template
* `--quiet , -q` Only display numeric IDs

2. `docker images [OPTIONS] [REPOSITORY[:TAG]]` List images

* `--all , -a` Show all images (default hides intermediate images)
* `--format` Pretty-print images using a Go template
* `--quiet , -q` Only display numeric IDs

## Action Related
1. `docker start [OPTIONS] CONTAINER [CONTAINER...]` Start one or more stopped containers

2. `docker pause CONTAINER [CONTAINER...]` Pause all processes within one or more containers

3. `docker unpause CONTAINER [CONTAINER...]` Unpause all processes within one or more containers

4. `docker restart [OPTIONS] CONTAINER [CONTAINER...]` Restart one or more containers

5. `docker stop [OPTIONS] CONTAINER [CONTAINER...]` Stop one or more running containers

6. `docker rm [OPTIONS] CONTAINER [CONTAINER...]` Remove one or more containers

***Stop the container before removing or use force option**

* `--force , -f` Force the removal of a running container (uses SIGKILL)
* `--volumes , -v` 	Remove anonymous volumes associated with the container

7. `docker rmi [OPTIONS] IMAGE [IMAGE...]` Remove one or more images 

***Remove all dependent containers before removing**

* `--force , -f` Force the removal of a running container (uses SIGKILL)

## Info related
1. `docker info [OPTIONS]` Display system-wide information

* `--format , -f` Format the output using the given Go template

2. `docker stats [OPTIONS] [CONTAINER...]` Display a live stream of container(s) resource usage statistics

* `--all , -a` 	Show all containers (default shows just running)

3. `docker inspect [OPTIONS] NAME|ID [NAME|ID...]` Return low-level information on Docker objects

* `--format , -f` Format the output using the given Go template

`docker inspect -f '{{ .Mounts }}' [containerid]` list volumes file routes in specific docker container

4. `docker logs [OPTIONS] CONTAINER` Fetch the logs of a container

* `--follow , -f` Follow log output
* `--timestamps , -t` Show timestamps

***

## Reference:
* [Docker Official Doc ](https://docs.docker.com/reference/)
* [Stackoverflow Question](https://stackoverflow.com/questions/30133664/how-do-you-list-volumes-in-docker-containers)