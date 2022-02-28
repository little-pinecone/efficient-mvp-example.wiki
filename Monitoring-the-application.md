# Prerequisites

Monitoring dependencies will work properly when you start the services in docker containers with the following command:

```shell
cd docker
docker-compose -f docker-compose-database.yml -f docker-compose-app.yml -f docker-compose-monitoring.yml up -d
```

That means that **you can't monitor the app that is not ran in a dockerized environment (e.g. from your IDE)**.

The **default credentials** are specified in the [.env file](https://github.com/little-pinecone/efficient-mvp-example/blob/master/backend/docker/.env).

# Actuator

* Actuator endpoints: [http://localhost:8080/actuator](http://localhost:8080/actuator)

![actuator screenshot](https://github.com/little-pinecone/efficient-mvp-example/blob/master/readme-images/actuator-screenshot.png)

# Prometheus

* Prometheus targets: [http://localhost:9090/targets](http://localhost:9090/targets)

![prometheus screenshot](https://github.com/little-pinecone/efficient-mvp-example/blob/master/readme-images/prometheus-screenshot.png)

# Grafana

* Grafana dashboards: [http://localhost:3000/dashboards](http://localhost:3000/dashboards), the JVM(Micrometer) dashboard should be available by default.
* Grafana datasources: [http://localhost:3000/datasources](http://localhost:3000/datasources), the Prometheus datasource should be available by default.

![grafana dashboard screenshot](https://github.com/little-pinecone/efficient-mvp-example/blob/master/readme-images/grafana-screenshot.png)

# Logs

Application logs are available through Grafana Explore: [http://localhost:3000/explore](http://localhost:3000/explore?orgId=1&left=%5B%22now-1h%22,%22now%22,%22Loki%22,%7B%7D%5D), the [Loki](https://grafana.com/oss/loki/) datasource should be available by default.
Example queries:
 
* without any filters: `{job="app"}`  
* search by process: `{job="app"}|="[http-nio-8080-exec-1]"`
* count errors from the last 5 minutes: `count_over_time({job="app"} |= "ERROR" [5m])`
* search by time`{job="app"} |~ "2021-05-28 13:07"`

![loki screenshot](https://github.com/little-pinecone/efficient-mvp-example/blob/master/readme-images/loki-screenshot.png)