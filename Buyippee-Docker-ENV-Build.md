# Common Build Steps
## Docker build
1. Get the info of server.
1. Login the server with SSH client.
1. Build or download Dockerfile from the buyippee under Repository [docker-build-file](https://github.com/continental-it/docker-build-file).
1. Check if there are the needed files in the same directory of Dockerfile.
1. Create image by `docker build`, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
1. The new created image will show in `docker images`
1. Create container by `docker run` with setting volume, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
1. The new created container will show in `docker ps -a`
1. `docker exec` to Login the container if it is running, see [Docker CLIs](https://github.com/CHAO2002/Note/wiki/Docker)
1. Continue steps depend on the environment of project.


## Apache server
> [Dockerfile](https://github.com/continental-it/docker-build-file/tree/develop) / buyippee environment: 
> * Ubuntu: 14.04
> * PHP: 5.5.9
> * Apache: 2.4.7
> * composer: 1.10.10
> * Yii: 1.1

1. *install php5, apache2, sudo, vim, git, composer.
2. `php -v` & `apache2 -v` check the version of PHP(5.5.9) and Apache(2.4.7).
3. `service apache2 status` check if the Apache server is running
4. *change the root of Apache to the volume folder which be set while running a container.
* the default root of Apache is /var/www/html
* edit the /etc/apache2/apache2.conf 
* edit the /etc/apache2/sites-available/000-default.conf
5. *Add the connect permission of the volume folder
<pre><code>
&lt;Directory [the path of volume folder]&gt;
    Options FollowSymLinks
    AllowOverride All
    Require all granted
&lt;/Directory&gt;
</pre></code>
6. *change the log position of Apache to the volume folder
* the config is in the ErrogLog of /etc/apache2/sites-available/000-default.conf
* the value of ErrogLog is ${APACHE_LOG_DIR}/error.log
* the value setting is stored in /etc/apache2/envvars
* the default value of ${APACHE_LOG_DIR} is /var/log/apache2
7. *install php5-mysql, php5-fpm, php5-mcrypt, php5-curl, php5-dev 
8. *`a2enmod rewrite` turn on the rewrite mode of Apache server
9. *`a2enmod headers` turn on the headers mode of Apache server
10. `service apache2 restart` **Remember to restart Apache server whenever the setting of server changed.**
11. Build HTTPS/SSH(see the first of reference) connection to authentication agent.
12. Git clone the buyippee project under the volume folder

*Optional if download file from the buyippee under Repository docker-build-file(have done while building)


## NginX server
> [Dockerfile](https://github.com/continental-it/docker-build-file/tree/develop) / nginx-laravel-php72 environment: 
> * Ubuntu: 18.04
> * PHP: 7.2.24
> * NginX: 1.16.1
> * composer: 1.10.10
> * Laravel: 5.7.29

## Remote connection from IDE
1. `chmod -R 777 [the path of project]` enable the writing permission of project for the remote connection from local IDE.
2. SSH remote connection to Linux Folder by VSCode, see the second of reference.

***

# Projects Specic Bifuild Steps:

## buyippee-hk
* Environment: Apache server
1. Create dictionary under the project.
* ~/assets
* ~/barcode
* ~/barcode/pdf
* ~/cms/assets
* ~/cms/protected/runtime
* ~/logs
* ~/protected/runtime
* ~/userUpload
* ~/upload

2. Chmod the target folder below:
* ~/barcode
* ~/barcode/pdf
* ~/protected/runtime
* ~/cms/protected/runtime
* ~/logs

3. Download zip file from [production server](https://www.buyippee.com/upload/File/common_library.zip)
4. Unzip the zip file and place all under the root of project.(~/)
5. Download the banner resources from container uat-buyippee-hk and place in ~/upload/images.
6. Edit the url of $api in the MyBeeMailer class of ~/include/class.mybeemailer.v2.php.


## buyippee-tw-hk
* Environment: Apache server
1. Chmod the target folder so that the setting files can be uploaded by FTP.
2. Download the setting file from container uat-buyippee-tw-admin by FTP.
* ~/include/inc.config.php


## buyippee-tw-tw
* Environment: Apache server
1. Chmod the target folder so that the setting files can be uploaded by FTP.
2. Download the setting file from container uat-buyippee-tw-view by FTP.
* ~/newVer/cms/protected/config/database.php
* ~/newVer/protected/config/database.php
* ~/include/inc.config.php
3. Edit imgurl in the params of ~/newVer/protected/config/main.php to point the correct image route.
4. Edit the url in the sendEMailByMailerService function of ~/include/class.mybeemailer.php.


## buyippee-tw-dbsync
* Environment: NginX server
* **Don't run `composer update` or `composer install` on the live server because it will use a lot of memory resource.**
1. Run `composer update` in a local environment or download composer.lock file from container uat-buyippee-tw-dbsync.
1. Upload composer.lock file under the root of project.
1. Run `composer install` on the live server.
1. Write the setting file ~/src/GlobalSetting.php or download this from container uat-buyippee-tw-dbsync.
1. Write the bash file outside the project or download run_dbsync.sh from container uat-buyippee-tw-dbsync.
1. Run the bash file with nohup so that it can run as PID under background and can reference run_command.sample from container uat-buyippee-tw-dbsync.
1. Save the PID as environment variable so that can monitor or kill it in the future. For instance, `HISPID=$!`.
1. Go to /logs to see if there is records in the dbsync.log file.
1. Edit the url in the sendEMailByMailerService function of ~/src/Mailer/BaseMailer.php.


## buyippee-tw-mail-service
* Environment: NginX server
* **Don't run `composer update` or `composer install` on the live server because it will use a lot of memory resource.**
1. Run `composer update` in a local environment  or download composer.lock file from container uat-buyippee-tw-mailer.
1. Upload composer.lock file under the root of project.
1. Run `composer install` on the live server.


***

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