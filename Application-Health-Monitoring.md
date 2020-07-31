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

The Grafana dashboards are hosted at https://obs-measure.opensuse.org/. You can login with your GitHub account and should get the ``Editor`` role.
The openSUSE RabbitMQ is running at https://rabbit.opensuse.org/.

### Health Dashboards

#### Overview

[This dashboard](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?orgId=1) gives a general overview about the health status of the application. You could say if the application is up or not by looking at the following panels:

* [Number of successful requests per minute](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=27&orgId=1). 
  :warning: It will send an alert when the traffic is too low.
* [Error rates](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=23&orgId=1) tracks requests with an http status error code.
* [Authentication Failures](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=25&orgId=1) monitor burst of authentication failures within 10 minutes.
* [Request State Change](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=14&orgId=1) tracks request creation and request state changes.
* [Projects / min](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=12&orgId=1) tracks projects destroyed and created within a minute.
* [Packages / min](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=29&orgId=1) tracks packages destroyed and created.
* [Total project](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=19&orgId=1) tracks the total amount of projects that were created and destroyed.
* [Total package](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=16&orgId=1) tracks the total amount of packages that were created and destroyed.
* [User Creation](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=8&orgId=1) tracks the total amount of users that were created within an hour.
* [Beta Users](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=21&orgId=1) tracks the total amount of users who joined and left the beta program.

#### Detailed error panels

[This dashboard](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?orgId=1&refresh=30s) gives a detailed picture of the errors happening in the application. Each type of error has its own panel:

* [500 (Internal server error)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=2&orgId=1&refresh=30s): :warning: It will send an alert when there are more than 10 errors per minute during 2 minutes.
* [400 (Bad Request)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=3&orgId=1&refresh=30s)
* [401 (Unauthorized)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=4&orgId=1&refresh=30s)
* [403 (Forbidden)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=6&orgId=1&refresh=30s)
* [404 (Not found) / min](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=5&orgId=1&refresh=30s)
* [408 (Request Timeout)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=8&orgId=1&refresh=30s)
* [422 (Unprocessable Entity)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=7&orgId=1&refresh=30s)

### Performance Dashboards

This panel has a selector to choose which interface show data from: webui or api. 

Then the first four panels show:

* [Response time](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=10&orgId=1&refresh=5m): Mean of requests response time for the selected interface.
* [SQL Time](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=12&orgId=1&refresh=5m): Mean of queries perform time for the selected interface.
* [View Time](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=14&orgId=1&refresh=5m): Mean of views rendering time for the selected interface.
* [Total requests](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=16&orgId=1&refresh=5m): Total amount of requests performed for the selected interface.

Below that:

* [Response time](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=6&orgId=1&refresh=5m): Track controller response time of any kind of action/request performed in the selected interface. Giving three values per response: max, min and mean.
* [Database](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=2&orgId=1&refresh=5m): Track database response time of any kind of request performed in the selected interface. Giving three values per response: max, min and mean.
* [View](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=4&orgId=1&refresh=5m): Track views rendering time of any kind of view rendered in the selected interface. Giving three values per response: max, min and mean.
* [Requests](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=33&orgId=1&refresh=5m): List of the 20 most time-consuming requests. Displays controller and action names, as well as the associated Request ID and its maximum response time.
* [Actions](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?editPanel=18&orgId=1&refresh=5m):  List of all controllers' actions with their corresponding response time (mean, median, and max) and the number of times they were called.
* [SQL](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=29&orgId=1&refresh=5m):  List of all performed SQL queries with their corresponding response time (mean, median, and max) and the number of times they were called.
* [Templates](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=27&orgId=1&refresh=5m): List of all rendered templates/views with their corresponding response time (mean, median, and max) and the number of times they were called.
* [Backend](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?viewPanel=31&orgId=1&refresh=5m): List of all the backend calls with their corresponding response time (mean, median, and max) and the number of times they were called.
