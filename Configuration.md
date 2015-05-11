# Intro
This project has been developed using Groovy and Grails. This section has the basic guidelines to download the project and do the setup to having it running.

# Requirements
+ Grails 2.3.11
+ PostgreSQL or other JDBC-compliant database

# Setup

## Grails
Please note that using any version besides 2.3.11 may cause some of the grails plugins being used ([Spring Security Core](http://grails.org/plugin/spring-security-core) at a minimum) to fail.  Additionally, we've found that trying to build a WAR for deployment under 3.0 will run into JDK-related issues similar to [this](https://github.com/grails/grails-core/issues/608) and [this](https://jira.grails.org/browse/GRAILS-11715).

## Database Configuration
The first thing that has to be configured is the database that will be used. By default, the project will be using H2.

Once the project has been downloaded, going to: ```Project Folder/grails-app/conf/DataSource.groovy``` the configuration can be done.

Three different databases can be configured:
+ One for development
+ One for testing
+ One for production

For that, in this file, under environments the proper information should be set. If an H2 database is used, no further configurations are needed. Instead, if PostgreSql or MySQL or some other database is used, in the ```Project Folder/grails-app/conf/BuildConfig.groovy``` file, in the dependencies the proper driver should be added:
eg:
* ```runtime 'org.postgresql:postgresql:9.3-1100-jdbc41'```
* ```runtime 'mysql:mysql-connector-java:5.1.24'```

In the ```Project Folder/grails-app/conf/DataSource.groovy``` the database credentials and location has to be configured.

## Initial Conditions
Once the database has been set, some users can be created programmatically for the first time the system runs. For that, in the ```Project Folder/grails-app/conf/BooStrap.groovy``` file, the users can be created.

An example of how to create users and assign different roles:
```
// Users
def admin = new Scientist (firstName: "John", lastName: "Davids", email: "admin@gmail.com", password:"admin").save(failOnError: true, flush: true)
			def scientist = new Scientist (firstName: "Mike", lastName: "Tara", email: "s@gmail.com", password:"s").save(failOnError: true, flush: true)

// Roles
def externalUser = Role.findOrCreateByAuthority("ROLE_SCIENTIST").save(flush: true)
def adminUser = Role.findOrCreateByAuthority("ROLE_ADMIN").save(flush: true)
def superAdmin = Role.findOrCreateByAuthority("ROLE_SUPER_ADMIN").save(flush: true)

// User Roles
ScientistRole.findOrCreateByScientistAndRole(admin, externalUser).save(flush: true)
ScientistRole.findOrCreateByScientistAndRole(admin, adminUser).save(flush: true)
ScientistRole.findOrCreateByScientistAndRole(scientist, externalUser).save(flush: true)
```

## Running
Once the basic setup has been done, the program is ready to run. For that, the common grails commands shall be executed:

```
grails run-app      --> for running locally
grails war          --> for creating a war file
grails prod run-app --> for running locally but in production environment
```
