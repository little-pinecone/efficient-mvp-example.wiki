Welcome to the `efficient-mvp-example` wiki!

This project is an example of how you can create an impressive MVP in a short time. Visit [keepgrowing.in](https://keepgrowing.in/?s=efficient-mvp-example) to learn more about tools and techniques used to create this project.

# Getting started

First, [clone](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository) this repository.

Then, build it locally with:
```bash
mvn clean install
```

In order to run the application visit [Setting up a local environment](https://github.com/little-pinecone/efficient-mvp-example/wiki/Setting-up-a-local-environment) to learn how to start all required dependencies. Once the dependencies are working, you can run the app in a command line adding all spring profiles you need (at least `dev` for the default database connection):

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

# Profiles summary

The project can be built with various different profiles to allow for flexible configuration. Below you'll find a short summary of the available profiles.

## Spring profiles

* `dev` - for establishing a default database connection, default credentials, etc.
* `dbschema` - [saves Hibernate DDL schema](https://keepgrowing.in/tools/save-hibernate-ddl-schema-to-a-file/)
  to the `schema.sql` file (added to `.gitignore`)
* `init` - enables [data initialization](https://keepgrowing.in/tools/how-i-enhanced-my-project-by-generating-custom-fake-data-with-dummy4j/)
* `monitoring` - when the applicaiton runs alongside the monitoring services (Grafana, Loki, etc.)
* `angular` - used for client code generation. Applied automatically when the `angular` Maven profile is enabled.

## Maven profiles

* `sonar-cloud` - for code analysis on push to `master`
* `code-coverage` - for including code coverage reports from the `backend` module during a sonar analysis
* `frontend-pre-sonar` - for including code coverage reports from the `frontend` module during a sonar analysis
* `frontend-sonar` - for running only a sonar analysis for the `frontend module`
* `angular` - for [generating client code](https://codesoapbox.dev/generate-client-code-from-spring-boot-using-maven/)

# Built With

* [Spring Boot v2.6+](https://spring.io/projects/spring-boot)
* [Angular v13+](https://angular.io/)
* [Maven](https://maven.apache.org/)
* [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin)
* [Flyway](https://flywaydb.org/)
* [PostgreSQL](https://www.postgresql.org/)
* [Docker Compose](https://docs.docker.com/compose/)
* [springdoc-openapi](https://springdoc.org/)
* [OpenAPI Generator maven plugin](https://mvnrepository.com/artifact/org.openapitools/openapi-generator-maven-plugin)
* [Dummy4j](https://daniel-frak.github.io/dummy4j/)
* [Testcontainers](https://www.testcontainers.org/)
* [Bootstrap v5+](https://getbootstrap.com/)
* [ng-bootstrap](https://ng-bootstrap.github.io/#/home)
