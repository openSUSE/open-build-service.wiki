# About

We collect metrics about the various software on which OBS relies.

[Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) fetches metrics for each software through an [input plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea#input-plugins), then reports those metrics to an [influxDB](https://www.influxdata.com/products/influxdb-overview/) database via the [influxDB output plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea/plugins/outputs/influxdb). We then display those metrics in our [Grafana instance](https://obs-measure.opensuse.org/).

You can login with your GitHub account and should get the ``Editor`` role.

# Implementation

Our system health monitoring consists of the following software:

- **RabbitMQ**
- **Passenger**
- **Backend**
- **Postfix**
- **Memcached**