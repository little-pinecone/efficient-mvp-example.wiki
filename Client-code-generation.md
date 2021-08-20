# Prerequisites

First, start the database (as for the `dev` profile).

# Generation code

To run client code generation using the `openapi-generator-maven-plugin` execute the following command:

```shell
cd backend
mvn clean verify -Pangular -Dspring.profiles.active=dev -DskipTests
```

The application will be started so that the API specification can be obtained from the open api endpoint. 
Therefore, the maven configuration for the `angular` profile starts the application with the profile `dev` and requires a connection to the db.

The generated code is available in the `frontend/src/main/angular/src/backend` directory:

![screenshot of the generated client code for backend](https://github.com/little-pinecone/efficient-mvp-example/blob/master/readme-images/generated-backend-code.png)

Don't edit files in this directory manually.

# Troubleshooting

When code generation exits with an error code, the next attempt can fail because the "port is already taken" (even if you fixed the original cause).

Search for the process id that took the port with:

 ```shell
lsof -t -i :port_number
```

Kill the process with:

```shell
sudo kill -9 process_number
```