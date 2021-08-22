# Compatibility

Right now `openapi-generator` supports Angular 11.0.0. Although the generated code works with Angular 12+ used in this project, it's strongly recommended to update the generator plugin as soon as it starts supporting Angular 12.0.0 (see [Issue #9511](https://github.com/OpenAPITools/openapi-generator/issues/9511)).

# Prerequisites

Code generation relies on:

* security configuration for the `dev` profile;
* database configuration for the `angular` profile.

Therefore, in the `angular` maven profile config we need to make sure that the app will be run with `dev` and `angular` profiles (in this exact order): 

```
<!-- backend/pom.xml -->
…
<profile>
    <id>angular</id>
        <build>
            <plugins>
                …
                <plugin>
                    <groupId>org.springframework.boot</groupId>
                        …
                        <configuration>
                            <profiles>
                                <profile>dev</profile>
                                <profile>angular</profile>
                            </profiles>
…
``` 

# Generation code

To run client code generation using the `openapi-generator-maven-plugin` execute the following command:

```shell
cd backend
mvn clean verify -Pangular -DskipTests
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