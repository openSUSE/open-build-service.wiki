We are going to collect metrics about the usage of OBS, such as logins of users, creation of packages and projects and alike.
Since we are planning to refresh the OBS UI and might change and improve workflows in OBS, we want to be able to track if that has any negative, or positive, effects.

## Architectural overview

Our AHM stack consists of:

#### RabbitMQ

Metrics we collect are sent to RabbitMQ to the `metrics` queue.

#### Telegraf

Telegraf fetches these metrics and reports them to InfluxDB.

#### InfluxDB

InfluxDB stores the time series data we collect.

#### Grafana

Grafana is used to create graphs to visualize the collected data.


## Development setup

Instructions for setting up the development environment for AHM can be found in our [docker documentation](https://github.com/openSUSE/open-build-service/wiki/Development-Environment#ahm)

## Production setup

The production setup is hosted at https://metrics.opensuse.org.