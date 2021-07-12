This section describes how to run a [SonarQube analysis locally](https://keepgrowing.in/tools/boost-project-quality-with-sonarqube-local-code-analysis/). The [analysis will include the frontend](https://keepgrowing.in/angular/how-to-add-an-angular-module-built-with-maven-to-a-sonarqube-analysis/) module.

# Prerequisites

* Read the [Setting up a local environment: SonarQube](https://github.com/little-pinecone/efficient-mvp-example/wiki/Setting-up-a-local-environment#sonarqube) chapter to set dependencies properly.

* If the `sonarqube` service is configured, but not running start it with:

```bash
docker container start efficientmvpexample_sonarqube_1
```

* You'll need Chrome installed on your machine for running a frontend analysis with code coverage.

# Credentials

Default credentials:

* user: `admin`
* password: `admin`

You'll have to **change the password on first log in**. Visit the SonarQube instance that is running on your local machine: [http://localhost:9000](http://localhost:9000) and set up a new password. Use this new password when running every subsequent analysis.

## Full analysis

You can run analysis for the **whole project** (both backend and frontend):

```shell
mvn clean verify sonar:sonar -Pfrontend-pre-sonar -Pcode-coverage -Dsonar.login=your_username -Dsonar.password=your_password
```

Or use the shell script: `./run-sonar.sh -a`

## Backend analysis

You can run analysis for the **backend** module:

```shell
cd backend
mvn clean verify sonar:sonar -Pcode-coverage -Dsonar.login=your_username -Dsonar.password=your_password
```

## Frontend analysis

You can run analysis for the **frontend** module:

```shell
cd frontend
mvn sonar:sonar -Pfrontend-pre-sonar -Dsonar.login=your_username -Dsonar.password=your_password
```

Or use the shell script which you can find in the closing paragraphs of the [How to add an Angular module built with Maven to a SonarQube analysis](https://keepgrowing.in/angular/how-to-add-an-angular-module-built-with-maven-to-a-sonarqube-analysis/) post.

## Verifying results

Visit the [Projects](http://localhost:9000/projects) page and choose the right project. Depending of which modules were analysed you can see one, two, or three projects:

![screenshot of sonar projects](https://github.com/little-pinecone/efficient-mvp-example/blob/master/readme-images/sonar-projects-screenshot.png)
