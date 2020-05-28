Here is how we ensure that our reference server https://build.opensuse.org functions reliable

## Infrastructure Monitoring
On our servers we make use of [icinga](https://icinga.com/) and many [monitoring-plugins](https://build.opensuse.org/project/show/server:monitoring), that send infrastructure performance and health monitoring data to an [InfluxDB time series database](https://www.influxdata.com/products/influxdb-overview/), which we then visualize on a [Grafana](https://grafana.com/) dashboard. This dashboard is not public.

## Logging
In our Ruby on Rails app we make use of of [lograge](https://rubygems.org/gems/lograge) to log to disk. System logs go to a central logging server via [rsyslog](https://www.rsyslog.com/).

## Application Performance Monitoring
Inside our Ruby on Rails app we make use of [influxdb-rails](https://github.com/influxdata/influxdb-rails), that sends performance data to an [InfluxDB time series database](https://www.influxdata.com/products/influxdb-overview/), which we then visualize on a [Grafana](https://grafana.com/) dashboard, that is reachable at https://obs-measure.opensuse.org

## Application Health Monitoring (Telemetry)
Inside our Ruby on Rails app we make use of [bunny](https://rubygems.org/gems/bunny), that sends telemetry to a [RabbitMQ](https://www.rabbitmq.com/) message broker, where a [telegraf](https://www.influxdata.com/time-series-platform/telegraf/) server agent reads the telemetry, and stores it into a [InfluxDB time series database](https://www.influxdata.com/products/influxdb-overview/), which we then visualize on a [Grafana](https://grafana.com/) dashboard, that is reachable at https://obs-measure.opensuse.org

## Exception Tracking
Inside our Ruby on Rails app we make use of [airbrake](https://rubygems.org/gems/airbrake), that sends application exceptions to an [errbit](https://github.com/errbit/errbit) error catcher service at https://errbit-opensuse.herokuapp.com

## Web Analytics

## Tracing

## Incident Management
