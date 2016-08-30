This project is a Maven + Spring Boot application. It contains several important configuration files:
* README.md - the content of this file one can see entering the repository page on GitHub
* pom.xml - holds Maven configuration, in particular all the dependencies
* Dockerfile - contains descriptive docker commands to build an image of this application
* docker-compose.yml - holds a configuration to run containers for both images (database and application) together
* resources/api/swagger.yaml - contains a definition/description of the api of the application
* resources/config/application.yml - holds a configuration of the application to run in production
* resources/config/application-dev.yml - contains a configuration of the application to run locally
* PazuzuAppLauncher.java - this class contains the _main_ function of the application
* FeaturesResource.java, FileResource.java, TagResource.java - REST entry points of the service's API