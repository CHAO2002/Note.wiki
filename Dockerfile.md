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

## MAINTAINER (deprecated)
`MAINTAINER <name>` == `LABEL maintainer="SvenDowideit@home.org.au"`

## ENV
* `ENV <key> <value>`
* `ENV <key>=<value> ...` allows for multiple variables to be set at one time.

The ENV instruction sets the environment variable <key> to the value <value>. This value will be in the environment for all subsequent instructions in the build stage and can be replaced inline in many as well.

***Environment persistence can cause unexpected side effects. For example, setting `ENV DEBIAN_FRONTEND noninteractive` may confuse apt-get users on a Debian-based image.  Use `RUN <key>=<value> <command>` for instead.**


***

## Reference

* [Docker Official Doc](https://docs.docker.com/engine/reference/builder/)
* [Docker note book](https://peihsinsu.gitbooks.io/docker-note-book/content/dockerfile-env-vs-arg.html)