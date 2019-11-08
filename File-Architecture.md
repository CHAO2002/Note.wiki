# Property setting
## Path
* {project_root}/src/main/resources/config/application.yml
* {project_root}/src/main/resources/config/application-prod.yml
* {project_root}/src/main/resources/config/application-dev.yml
## Value
* spring:datasource:type
* spring:datasource:url
* spring:datasource:username
* spring:datasource:password


# Database
## URL
* https://www.jhipster.tech/jdl/getting-started#generating-applications
## Default Application Path
* {project_root}/app.jdl
## Usage
1. Create database entities with .jdl Filename Extension
1. In the project root and execute:
"jhipster import-jdl my_file1.jdl"
1. Be careful that the auto-generate process might cover the custom file
## Removed
* There is **no** removed function here.
* Highly recommend that comment the version everytime before execute the database import.
## Update
* `mvn compile liquibase:diff`
* `gradle liquibaseDiffChangelog`
## Recreate
* Basically, this process will create table automatically while the back-end server deployed.
* If there is the need to recreate the non-existing table in Database
Because there is the record of table creation in while generation.
Go to the databasechangelog table to removed the record related the table which need to be recreated.
Deploy back-end server again.
## Note
* There is no way to use jdl to modify the jhi_user table,

There is only way to use ManyToOne relationship connect to user model.(independent of user table)
* There is the required setting in the relationship. For example:

`relationship ManyToOne { Certificate{name required} to CertificateAuthority}`

# React related path
## Front-end main
* {project_root}/src/main/webapp/app/app.tsx
## Router
* {project_root}/src/main/webapp/app/routes.tsx
## Store
* {project_root}/src/main/webapp/app/config/store.ts
## Entities
* {project_root}/src/main/webapp/app/entities
## Model
* {project_root}/src/main/webapp/app/shared/model
## Reducers
* {project_root}/src/main/webapp/app/shared/reducers
## Internationalization
* {project_root}/src/main/resources/i18n
* {project_root}/src/main/webapp/i18n
## Home page
* {project_root}/src/main/webapp/app/modules/home
## Login
* {project_root}/src/main/webapp/app/modules/login
## Header
* {project_root}/src/main/webapp/app/shared/layout/header
## Footer
* {project_root}/src/main/webapp/app/shared/layout/footer


# Icon setting
## URL
* https://www.npmjs.com/package/@fortawesome/react-fontawesome
## Path
* {project_root}/src/main/webapp/app/config/icon-loader.ts
## Register
1. `import {iconName } from "@fortawesome/free-solid-svg-icons/{iconName }";`
1. Add icon to const "loadIcons".
1. the iconName is startwith fa and only used in react registration
## Usage
1. `import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';`
1. `<FontAwesomeIcon icon="{iconName}"/>`
1. iconName is the same name in the official website.


# Other
## Banner
* {project_root}/src/main/resources/banner.txt
## Favicon
* {project_root}/src/main/webapp/favicon.ico
