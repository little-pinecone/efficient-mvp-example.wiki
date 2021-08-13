If you want to see how changes you make in the frontend code affects the application you don't need to build it together with the `backend` module every time. First, run the Spring Boot app with the `dev` profile. Then start the Angular app with the following commands:

```shell
cd frontend/src/main/angular
ng serve
```

and visit [http://localhost:4200/](http://localhost:4200/). The application reloads automatically which speeds up your work.

In order to incorporate changes with the project rebuild the whole application from the main project directory with:

```shell
mvn clean install
```
