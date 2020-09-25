# Common Build Steps
## Docker build
1. Get the info of server.
2. Login the server with SSH client.
3. Build or download Dockerfile from the buyippee under Repository [docker-build-file](https://github.com/continental-it/docker-build-file).
4. Check if there are the needed files in the same directory of Dockerfile.
5. Create image by `docker build`, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
6. The new created image will show in `docker images`
7. Create container by `docker run` with setting volume, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
8. The new created container will show in `docker ps -a`
9. `docker exec` to Login the container if it is running, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
10. `php -v` & `apache2 -v` check the version of PHP(5.5.9) and Apache(2.4.7).
11. `service apache2 status` check if the Apache server is running
12. *install php5-mysql, sudo, vim, git, composer.
13. *change the root of Apache to the volume folder which be set while running a container.
* the default root of Apache is /var/www/html
* edit the /etc/apache2/apache2.conf 
* edit the /etc/apache2/sites-available/000-default.conf
14. *Add the connect permission of the volume folder
<pre><code>
&lt;Directory [the path of volume folder]&gt;
    Options FollowSymLinks
    AllowOverride All
    Require all granted
&lt;/Directory&gt;
</pre></code>
15. *change the log position of Apache to the volume folder
* the config is in the ErrogLog of /etc/apache2/sites-available/000-default.conf
* the value of ErrogLog is ${APACHE_LOG_DIR}/error.log
* the value setting is stored in /etc/apache2/envvars
* the default value of ${APACHE_LOG_DIR} is /var/log/apache2
16. *`a2enmod rewrite` turn on the rewrite mode of Apache server
17. *`a2enmod headers` turn on the headers mode of Apache server
18. `service apache2 restart` **Remember to restart Apache server whenever the setting of server changed.**
19. Build SSH connection to authentication agent, see the first of reference.
20. git clone the buyippee project under the volume folder
21. `chmod -R 777 [the path of project]` enable the writing permission of project for the remote connection from local IDE.
22. SSH remote connection to Linux Folder by VSCode, see the second of reference.
23. Download the setting file from UAT server by FTP.
* ./newVer/cms/protected/config/database.php
* ./newVer/protected/config/database.php
* ./include/inc.config.php

*Optional if download file from the buyippee under Repository docker-build-file(have done while building)

# Projects specific build steps:
## buyippee-hk
> Environment: 
> * Ubuntu: 14.04
> * PHP: 5.5.9
> * Apache: 2.4.7
> * composer: 1.10.10
> * Yii: 1.1
* [Dockerfile](https://github.com/continental-it/docker-build-file/tree/develop) / buyippee

## buyippee-tw-hk
> Environment: 
> * Ubuntu: 14.04
> * PHP: 5.5.9
> * Apache: 2.4.7
> * composer: 1.10.10
> * Yii: 1.1
* [Dockerfile](https://github.com/continental-it/docker-build-file/tree/develop) / buyippee

## buyippee-tw-tw
> Environment: 
> * Ubuntu: 14.04
> * PHP: 5.5.9
> * Apache: 2.4.7
> * composer: 1.10.10
> * Yii: 1.1
* [Dockerfile](https://github.com/continental-it/docker-build-file/tree/develop) / buyippee

## buyippee-tw-dbsync
> Environment: 
> * Ubuntu: 
> * PHP: 7.2.24
> * NginX: 1.16.1
> * composer: 1.10.10
> * Laravel: 
* [Dockerfile](https://github.com/continental-it/docker-build-file/tree/develop) / nginx-laravel-php72
* 

## buyippee-tw-mail-service
> Environment: 
> * Ubuntu: 
> * PHP: 7.2.24
> * NginX: 1.16.1
> * composer: 1.10.10
> * Laravel: 
* [Dockerfile](https://github.com/continental-it/docker-build-file/tree/develop) / nginx-laravel-php72


# Recommended Tools
## SSH client
* [Putty](https://www.putty.org/)
* [Xshell](https://www.netsarang.com/en/xshell/)

## FTP 
* [WinSCP](https://winscp.net/eng/download.php)
* [XFTP](https://www.netsarang.com/en/xftp/)

## IDE(IDE(Integrated Development Environment))
* [VSCode](https://code.visualstudio.com/)

# The usage list of buyippee version
* BuyippeeBarcodeLabelSystem --> 倉庫用的 scan tool
* buyippee-hk --> HK buyippee
* buyippee-tw-tw --> TW 前台
* buyippee-tw-hk --> TW 後台(admin + cms)
* buyippee-payment --> TW 金流(離線atm - 玉山銀行)
* buyippee-payment-online --> TW 金流(信用卡 - 藍新)
* buyippee-dbsync --> dbsync 用來同步 HK & TW
* buyippee-mail-service --> TW 用的 mail service, Laravel + AWS SES/SNS

***

## Reference
* [Permission denied (publickey)](https://blog.csdn.net/YanceChen2013/article/details/82218356)
* [VSCode Remote SSH Linux Folder](https://www.footmark.info/software/editor/vscode-remote-ssh-linux-folder/)
* [Apache log directory](https://stackoverflow.max-everyday.com/2019/04/apache-log-dir/)
* [Apache Logging Basics](https://www.loggly.com/ultimate-guide/apache-logging-basics/)
* [Composer killed while updating](https://stackoverflow.com/questions/20667761/composer-killed-while-updating)