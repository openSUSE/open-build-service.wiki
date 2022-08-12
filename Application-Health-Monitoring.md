We collect metrics about the usage of OBS, such as logins of users, creation of packages and projects and alike.

An entry point to view those metrics is our [Application Health Overview Dashboard](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?orgId=1) on [https://obs-measure.opensuse.org/](https://obs-measure.opensuse.org/).

You can login with your GitHub account and should get the ``Editor`` role.

Our AHM stack consists of:

## RabbitMQ

Metrics are sent by our application to the openSUSE [RabbitMQ](https://www.rabbitmq.com/) running at [https://rabbit.opensuse.org/](https://rabbit.opensuse.org/).

Some of those metrics are:

* [Login information](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/controllers/webui/webui_controller.rb#L241), ranging from [user creation](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/user.rb#L109) or [user deletion](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/user.rb#L661) to [authentication errors](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/controllers/webui/session_controller.rb#L42) or even [users entering or exiting our public beta program](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/user.rb#L901).
* [Status message acknowledging](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/controllers/webui/status_messages_controller.rb#L45)
* Several [events](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/base.rb#L259), like [package updates](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/update_package.rb#L3), [branching performed](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/branch_command.rb#L4) or [reviews wanted](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/review_wanted.rb#L3).

### How to Send Metrics

```ruby
# Replace $METRIC_NAME$, $METRIC_VALUE$ with the according name/value.
# Tags are useful to filter metrics, add them as needed as seen below with $TAG_{1,2}$ and their respective value.
RabbitmqBus.send_to_bus('metrics', "$METRIC_NAME$,$TAG_1$=$TAG_1_VALUE$,$TAG_2$=$TAG_2_VALUE$ value=$METRIC_VALUE$")
```
You find more information about the [line protocol](https://docs.influxdata.com/influxdb/v1.8/write_protocols/line_protocol_tutorial/) in the Influx documentation.

### Best Practices

Whenever possible, we extract instrumentation code to the [src/api/app/instrumentations](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/instrumentations) directory. This is possible with the use of [concerns](https://api.rubyonrails.org/classes/ActiveSupport/Concern.html) which are then included in the class which they instrument.

In [controllers](https://guides.rubyonrails.org/action_controller_overview.html), rely on [filters](https://guides.rubyonrails.org/action_controller_overview.html#filters) (all filters are listed [here](https://api.rubyonrails.org/classes/AbstractController/Callbacks/ClassMethods.html)). In [ActiveRecord](https://guides.rubyonrails.org/active_record_basics.html) models, rely on callbacks from [ActiveRecord::Callbacks](https://api.rubyonrails.org/classes/ActiveRecord/Callbacks.html). In [ActiveModel](https://guides.rubyonrails.org/active_model_basics.html) models, you can also rely on callbacks, but they are from [ActiveModel::Callbacks](https://api.rubyonrails.org/classes/ActiveModel/Callbacks.html). Using ActiveModel::Callbacks is also possible in other classes by extending the classes with ActiveModel::Callbacks.

Please also mind our general [[Best practices for monitoring]]

## Telegraf

[Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) fetches these metrics using the [amqp_consumer input plugin](https://github.com/openSUSE/open-build-service/blob/master/contrib/telegraf.conf#L101) and reports them to InfluxDB using the [influxdb output plugin](https://github.com/openSUSE/open-build-service/blob/master/contrib/telegraf.conf#L74).

## InfluxDB

[InfluxDB](https://www.influxdata.com/) stores the time series data we collect (data source `InfluxDB-ahm`).

## Grafana

[Grafana](https://grafana.com/) is used to create graphs to visualize the collected data.

## Development Environment Setup

Instructions for setting up the development environment including application health monitoring can be found on [[Site-Reliability#development-environment]]

