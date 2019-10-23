# Background
## Jhipster
* Link: [Click Here](https://www.jhipster.tech/)
* Version: 6.3.1
--------------------------------------
## NVM (Node Version Manager)
* Link: [Click Here](https://github.com/nvm-sh/nvm)
* Description: POSIX-compliant bash script to manage multiple active node.js versions
* Version: 1.1.7
--------------------------------------
## Node.js
* Link: [Click Here](https://nodejs.org/en/)
* Description: JavaScript runtime built on Chrome's V8 JavaScript engine.
* Version: 10.16.3
--------------------------------------
## NPM
* Link: [Click Here](https://www.npmjs.com/)
* Description: Essential JavaScript development tools that help you go to market faster and build powerful applications using modern open source code.
* Version: 6.9.0
--------------------------------------
## Redhat JDK
* Link: [Click Here](https://developers.redhat.com/products/openjdk/download)
* Version: java-1.8.0-openjdk-1.8.0.212-3


# Environment(2019.10.23)
## NVM, Node.js, NPM
1. Download nvm-setup.zip
2. Unzip nvm-setpup.zip
3. Install nvm
4. Open CMD
5. Check version "nvm -version"
6. "nvm install 10.16.3"
7. "nvm use 10.16.3"
8. Check version "node -v", "npm -v"
--------------------------------------
## JDK
1. Go to download [Link](https://developers.redhat.com/products/openjdk/download)
2. ZIP: unzip and install, MSI: install
3. Go to system
4. Go to advanced
5. Go to environment variable
6. Add "JAVA_HOME":"{Redhat JDK home}"


# Installation 
1. Open CDN
2. Install JHipster: "npm install -g generator-jhipster"
3. Create a new directory and switch direction of CDN to there.
#### Not recommend to install jhipster in system root
4. Run: "JHipster"
5. Follow instructions on screen [jhipster](https://www.jhipster.tech/creating-an-app/)
6. Model your entities with JDL Studio
7. Download the resulting jhipster-jdl.jh file
8. Generate your entities: "jhipster import-jdl jhipster-jdl.jh"