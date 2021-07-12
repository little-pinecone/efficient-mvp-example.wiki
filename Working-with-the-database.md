# Configuration

The [specification of a docker container for the database](https://keepgrowing.in/tools/set-up-a-postgresql-database-with-docker/) can be found in the `docker-compose-database.yml`.

Default [database configuration](https://keepgrowing.in/java/springboot/add-a-postgresql-database-to-your-spring-boot-project/):
* user: `postgres`
* password: `postgres`
* database name: `efficientmvpexample`

# Migrations

* [Migrations are executed using Flyway](https://keepgrowing.in/java/springboot/add-flyway-migrations-to-your-spring-boot-project/)
  and run automatically on application startup. The migration files can be found in the [backend/src/main/resources/db/migration](https://github.com/little-pinecone/efficient-mvp-example/tree/master/backend/src/main/resources/db/migration) location.

# Initializing the database

In order to populate the database with randomly generated values:

1. Run the application with profile `init`.
2. Perform a `GET` request to the `http://localhost:8080/api/init` endpoint. Application initializes database with fake
   random values and returns the `seed` used for random data generation:

![screenshot of db init](https://github.com/little-pinecone/efficient-mvp-example/blob/master/readme-images/init-db-screenshot.png)

3. You can pass the `seed` as a request parameter, e.g. `http://localhost:8080/api/init?seed=1234` to get the same
   values.
4. Every initialization clears the database and restarts indexes before generating new records.

# Dropping the database

To create the database from scratch run the following commands in the project directory:

```shell
docker container stop efficientmvpexample_app_1 
docker container rm -f efficientmvpexample_postgres_1 
docker volume rm efficientmvpexample_postgres
cd backend/docker
docker-compose -f docker-compose-database.yml up -d
```

When you start the application again, the migrations are applied on an empty database and you can populate it with random data.