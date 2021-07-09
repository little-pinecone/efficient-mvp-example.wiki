This section contains details of setting up a working development environment.

- [Backend](#backend)
  * [Prerequisites](#prerequisites)
  * [Versions and credentials](#versions-and-credentials)
  * [Required dependencies](#required-dependencies)
    + [Database](#database)
  * [Optional dependencies](#optional-dependencies)
    + [Monitoring](#monitoring)
    + [SonarQube](#sonarqube)
  * [Shutting dependencies down](#shutting-dependencies-down)
  * [Summary](#summary)
- [Frontend](#frontend)
  * [Prerequisites](#prerequisites-1)
  * [Running frontend](#running-frontend)

# Backend

## Prerequisites

* JDK 13+
* [Maven](https://maven.apache.org/) (or you can use `mvnw` provided in the project)
* [Docker](https://www.docker.com/)
* [Docker Compose](https://docs.docker.com/compose/)

## Versions and credentials

You'll find all default versions and credentials for dependencies in the [backend/docker/.env](https://github.com/little-pinecone/efficient-mvp-example/blob/master/backend/docker/.env) file.

## Required dependencies

Below you'll find all dependencies that have to be run before starting the application.

### Database

To start the default database:

```shell
cd docker
docker-compose -f docker-compose-database.yml up -d 
```

The database will be available for the backend module under the `jdbc:postgresql://localhost:5432/efficientmvpexample` url.

## Optional dependencies

Below you'll find all dependencies that can be run to facilitate working on the application.

### Monitoring

If you want to test the monitoring services remember to run the application in docker as well:

```shell
cd docker
docker-compose -f docker-compose-database.yml -f docker-compose-app.yml -f docker-compose-monitoring.yml up -d
```

### SonarQube

To start an automatically configured SonarQube instance:

```shell
cd docker
docker-compose -f docker-compose-sonar.yml up -d 
```

This command starts two services: `sonarqube` and `sonarqube_config`. It's important to start them both together the first time. `sonarqube_config` uses the default SonarQube credentials to import custom profiles for code analysis. Since SonarQube requires password change on the first time a user logs in there is no point in running `sonarqube_config` again on the same environment. Running it again when profiles has been already imported is redundant even if you adjust the credentials.

## Shutting dependencies down

To stop all dependencies:

```shell
cd docker
docker-compose -f docker-compose-database.yml -f docker-compose-app.yml -f docker-compose-monitoring.yml down
```

You can add `--volumes` option if you want to remove all named volumes.

## Summary

| database  | sonar        | monitoring  |
| --------- | ------------ | ----------- |
| postgres  | sonarqube    | prometheus  |
|           | sonar config | promtail    |
|           |              | loki        |
|           |              | grafana     |

# Frontend

## Prerequisites

* Node.js - [Angular requires](https://angular.io/guide/setup-local#prerequisites) an [active or maintanance LTS](https://nodejs.org/en/about/releases/) version of Node.js. For the reference, you can check out this [unofficial compatibility matrix](https://gist.github.com/LayZeeDK/c822cc812f75bb07b7c55d07ba2719b3).

You can use [Node Verion Manager](https://github.com/nvm-sh/nvm) to see which version is available on your environment:

```bash
nvm ls
```

## Running frontend

If you want to see how changes you make in the frontend code affects the application you don't need to build it together with the `backend` module every time. Use the following commands:

```shell
cd frontend/src/main/angular
ng serve
```

and visit [http://localhost:4200/](http://localhost:4200/). The application reloads automatically which speeds up your work.

In order to incorporate changes with the project rebuild the whole application from the main project directory with:

```shell
mvn clean install
```

Only then the changes will be visible when the app is being served on [http://localhost:8080/](http://localhost:8080/).