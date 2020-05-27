Here is how we ensure that our reference server build.opensuse.org functions reliable

## Infrastructure Monitoring 

## Logging

## Application Performance Monitoring
Inside our Ruby on Rails app we make use of [influxdb-rails](https://github.com/influxdata/influxdb-rails), that sends performance data to an [InfluxDB time series database](https://www.influxdata.com/products/influxdb-overview/), which we then visualize on a [Grafana](https://grafana.com/) dashboard, that is reachable at https://obs-measure.opensuse.org

## Application Health Monitoring (Telemetry)
Inside our Ruby on Rails app we make use of [bunny](https://rubygems.org/gems/bunny), that sends telemetry to a [RabbitMQ](https://www.rabbitmq.com/) message broker, where a [telegraf](https://www.influxdata.com/time-series-platform/telegraf/) server agent reads the telemetry, and stores it into a [InfluxDB time series database](https://www.influxdata.com/products/influxdb-overview/), which we then visualize on a [Grafana](https://grafana.com/) dashboard, that is reachable at https://obs-measure.opensuse.org

## Exception Tracking

## Web Analytics

## Tracing
