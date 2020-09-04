# Tools
## SSH client
* [Putty](https://www.putty.org/)
* [Xshell](https://www.netsarang.com/en/xshell/)

## FTP 
* [WinSCP](https://winscp.net/eng/download.php)
* [XFTP](https://www.netsarang.com/en/xftp/)

# Steps
1. Get the info of server.
1. Login the server with SSH client.
1. Build or get Dockerfile.
1. Check if there are the needed files in the same directory of Dockerfile.
1. Create image by `docker build`, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
1. The new created image will show in `docker images`
1. Create container by `docker run` with setting volume, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
1. The new created container will show in `docker ps -a`
1. `docker exec` to Login the container if it is running, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
1. check the wor