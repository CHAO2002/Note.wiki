# SYNTAX

## ESCAPE
* `# escape=\ (backslash)`
* ``# escape=` (backtick)``

The escape directive sets the character used to escape characters in a Dockerfile. If not specified, the default escape character is \\.

## FROM
* `FROM [--platform=<platform>] <image> [AS <name>]`
* `FROM [--platform=<platform>] <image>[:<tag>] [AS <name>]`
* `FROM [--platform=<platform>] <image>[@<digest>] [AS <name>]`

The FROM instruction initializes a new build stage and sets the Base Image for subsequent instructions. As such, a valid Dockerfile must start with a FROM instruction. The image can be any valid image – it is especially easy to start by pulling an image from the Public Repositories.

## RUN
* `RUN <command>` (shell form, the command is run in a shell, which by default is /bin/sh -c on Linux or cmd /S /C on Windows)
* `RUN ["executable", "param1", "param2"]` (exec form)

The RUN instruction will execute any commands in a new layer on top of the current image and commit the results. The resulting committed image will be used for the next step in the Dockerfile.

Layering RUN instructions and generating commits conforms to the core concepts of Docker where commits are cheap and containers can be created from any point in an image’s history, much like source control.

## LABEL
`LABEL <key>=<value> <key>=<value> <key>=<value> ...`

The LABEL instruction adds metadata to an image. A LABEL is a key-value pair. To include spaces within a LABEL value, use quotes and backslashes as you would in command-line parsing.

## ENV
* `ENV <key> <value>`
* `ENV <key>=<value> ...` allows for multiple variables to be set at one time.

The ENV instruction sets the environment variable <key> to the value <value>. This value will be in the environment for all subsequent instructions in the build stage and can be replaced inline in many as well.

***Environment persistence can cause unexpected side effects. For example, setting `ENV DEBIAN_FRONTEND noninteractive` may confuse apt-get users on a Debian-based image.  Use `RUN <key>=<value> <command>` for instead.**

## COPY
* `COPY [--chown=<user>:<group>] <src>... <dest>`
* `COPY [--chown=<user>:<group>] ["<src>",... "<dest>"]`

***The --chown feature is only supported on Dockerfiles used to build Linux containers, and will not work on Windows containers.**

The COPY instruction copies new files or directories from <src> and adds them to the filesystem of the container at the path <dest>.

## ENTRYPOINT
* `ENTRYPOINT ["executable", "param1", "param2"]` The exec form.
* `ENTRYPOINT command param1 param2`The shell form.

An ENTRYPOINT allows you to configure a container that will run as an executable.

The shell form prevents any CMD or run command line arguments from being used, but has the disadvantage that your ENTRYPOINT will be started as a subcommand of /bin/sh -c, which does not pass signals.

## WORKDIR
`WORKDIR /path/to/workdir`

The WORKDIR instruction sets the working directory for any RUN, CMD, ENTRYPOINT, COPY and ADD instructions that follow it in the Dockerfile. If the WORKDIR doesn’t exist, it will be created even if it’s not used in any subsequent Dockerfile instruction.

## ARG
`ARG <name>[=<default value>]`

The ARG instruction defines a variable that users can pass at build-time to the builder with the docker build command using the --build-arg <varname>=<value> flag. A Dockerfile may include one or more ARG instructions. If an ARG instruction has a default value and if there is no value passed at build-time, the builder uses the default. If a user specifies a build argument that was not defined in the Dockerfile, the build outputs a warning: 

"[Warning] One or more build-args [foo] were not consumed.".

You can use an ARG or an ENV instruction to specify variables that are available to the RUN instruction. Environment variables defined using the ENV instruction always override an ARG instruction of the same name. Consider this Dockerfile with an ENV and ARG instruction.

***It is not recommended to use build-time variables for passing secrets like github keys,**

## VOLUME(Not Recommended)
`VOLUME ["/data"]`

The VOLUME instruction creates a mount point with the specified name and marks it as holding externally mounted volumes from native host or other containers. 

The reasons of not recommended:

***Changing the volume from within the Dockerfile: If any build steps change the data within the volume after it has been declared, those changes will be discarded.**

***The host directory is declared at container run-time: The host directory (the mountpoint) is, by its nature, host-dependent. This is to preserve image portability, since a given host directory can’t be guaranteed to be available on all hosts. For this reason, you can’t mount a host directory from within the Dockerfile. The VOLUME instruction does not support specifying a host-dir parameter. You must specify the mountpoint when you create or run the container.**

## MAINTAINER (Deprecated)
`MAINTAINER <name>` == `LABEL maintainer="SvenDowideit@home.org.au"`

## 

***

## Reference

* [Docker Official Doc](https://docs.docker.com/engine/reference/builder/)
* [Docker note book](https://peihsinsu.gitbooks.io/docker-note-book/content/dockerfile-env-vs-arg.html)
* [Understanding “VOLUME” instruction in DockerFile](https://stackoverflow.com/questions/41935435/understanding-volume-instruction-in-dockerfile)
* [Access Private Repositories from Your Dockerfile Without Leaving Behind Your SSH Keys](https://vsupalov.com/build-docker-image-clone-private-repo-ssh-key/)