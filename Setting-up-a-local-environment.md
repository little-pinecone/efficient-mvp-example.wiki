This section contains details of setting up a working development environment.

# Backend

## Prerequisites

* JDK 13+
* [Maven](https://maven.apache.org/) (or you can use `mvnw` provided in the project)
* [Docker](https://www.docker.com/)
* [Docker Compose](https://docs.docker.com/compose/)

## Required dependencies

Below you'll find all dependencies that have to be run before starting the application.

### Database

## Optional dependencies

Below you'll find all dependencies that can be run to facilitate working on the application.

### Monitoring

### SonarQube

## Summary

| database  | sonarqube    | monitoring  | staging                        |
| --------- | ------------ | ----------- | ------------------------------ |
| postgres  | sonarqube    | prometheus  | app                            |
|           | sonar config | promtail    | everything from **database**   |
|           |              | loki        | everything from **monitoring** |
|           |              | grafana     |                                |