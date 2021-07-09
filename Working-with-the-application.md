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