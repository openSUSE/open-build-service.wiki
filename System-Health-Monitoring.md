# About

We collect metrics about the various software on which OBS relies.

[Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) fetches metrics for each software through an [input plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea#input-plugins), then reports those metrics to an [influxDB](https://www.influxdata.com/products/influxdb-overview/) database via the [influxDB output plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea/plugins/outputs/influxdb). We then display those metrics in our [Grafana instance](https://obs-measure.opensuse.org/).

You can login with your GitHub account and should get the ``Editor`` role.

# Implementation

Our system health monitoring consists of the following software:

- **RabbitMQ**: [Grafana dashboard](https://obs-measure.opensuse.org/d/kbJma3Wik) from metrics fetched by the [RabbitMQ input plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea/plugins/inputs/rabbitmq) for Telegraf.
- **Passenger**: [Grafana dashboard](https://obs-measure.opensuse.org/d/H_EK_qvGk) from metrics fetched by the [Passenger input plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea/plugins/inputs/passenger) for Telegraf.
- **Backend**: [Grafana dashboard](https://obs-measure.opensuse.org/d/SnwBikdMz)
- **Postfix**: [Grafana dashboard](https://obs-measure.opensuse.org/d/SKLo7evMk) from metrics fetched by the [Procstat input plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea/plugins/inputs/procstat) for Telegraf.
- **Memcached**: [Grafana dashboard](https://obs-measure.opensuse.org/d/DEfql3DGz) from metrics fetched by the [Memcached input plugin](https://github.com/influxdata/telegraf/tree/06b85201c40c63ac0562e8cabfc4b6b06d835cea/plugins/inputs/memcached) for Telegraf.

Telegraf is runnning on the production host. Its global configuration is `/etc/telegraf/telegraf.conf` and the configuration files of its input plugins are under `/etc/telegraf/telegraf.d/`. We also have the same setup on the host `obs-test`... to test things!!!

Please also mind our general [[Best practices for monitoring]]