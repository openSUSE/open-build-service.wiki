We are going to collect metrics about the usage of OBS, such as logins of users, creation of packages and projects and alike.
Since we are planning to refresh the OBS UI and might change and improve workflows in OBS, we want to be able to track if that has any negative, or positive, effects.

## Architectural overview

Our AHM stack consists of:

#### RabbitMQ

Metrics we collect are sent to [RabbitMQ](https://www.rabbitmq.com/) to the `metrics` queue.

#### Telegraf

[Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) fetches these metrics and reports them to InfluxDB.

#### InfluxDB

[InfluxDB](https://www.influxdata.com/) stores the time series data we collect (database `telegraf`).

#### Grafana

[Grafana](https://grafana.com/) is used to create graphs to visualize the collected data.


## Development setup

Instructions for setting up the development environment for AHM can be found in our [docker documentation](https://github.com/openSUSE/open-build-service/wiki/Development-Environment-Overview#ahm-application-health-monitoring)

#### Prepare and start the container

```bash
rake docker:ahm:prepare
docker-compose -f docker-compose.ahm.yml -f docker-compose.yml up
```

#### Configure Grafana

Go to Grafana frontend, http://localhost:8000, and login (admin/admin).

Add a new data source by adding following data:


> Type: InfluxDB  
> URL: http://influx:8086  
> Database: telegraf  
> User: grafana  
> Password: grafana

## Production setup

The Grafana dashboards are hosted at https://metrics.opensuse.org. You can login with your GitHub account and should get the ``Editor`` role.
The openSUSE RabbitMQ is running at https://rabbit.opensuse.org/.

## Performance monitoring

We also use InfluxDB and the [influxdb-rails gem](https://github.com/influxdata/influxdb-rails) for performance monitoring. The dashboard is located here: https://metrics.opensuse.org/d/qjkd7uBmz/rails-metrics?orgId=1

See [here](https://github.com/influxdata/influxdb-rails#usage) for an overview of the series and tags we track. Additionally we also track the backend responses.

The overview dashboard only gives you an overview about the current performance and slow actions. If you want to monitor a certain action / controller, you need to create a dedicated dashboard for it. On this dashboard you can then track the partial render time, SQL queries and backend queries. An example of such a dedicated dashboard can be found here: https://metrics.opensuse.org/d/Gpp3B1Pik/package-show-dashboard?orgId=1.