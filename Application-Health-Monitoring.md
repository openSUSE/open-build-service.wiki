# About

We collect metrics about the usage of OBS, such as logins of users, creation of packages and projects and alike.

The monitoring dashboards are hosted at https://obs-measure.opensuse.org/. You can login with your GitHub account and should get the ``Editor`` role.
The openSUSE RabbitMQ is running at https://rabbit.opensuse.org/.

Two dashboards are particularly important: [The Application Health Overview](#application-health-overview-dashboard) and the [Detailed Errors Dashboard](#detailed-errors-dashboard)

# Application Health Overview Dashboard

[This dashboard](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?orgId=1) gives a general overview about the health status of the application. You could say if the application is up or not by looking at the following panels:

## Number of successful requests per minute

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=27&orgId=1) tracks the application traffic from the application's point of view.

![Number of successful requests per minute](assets/successful_requests_per_minute.png)

:warning: If the number of successful requests gets too low, it means we may have a problem that prevents users from working, it will send an alert when this happens.

## Error rates

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=23&orgId=1) tracks requests with an http status error code.

![Error rates](assets/error_rates.png)

If the number of errors gets too high, it means something is happening. [Our exception tracker](https://github.com/openSUSE/open-build-service/wiki/Site-Reliability#exception-tracking) collects some of them.

## Authentication Failures

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=25&orgId=1) monitor burst of authentication failures within 10 minutes.

![Authentication Failures](assets/authentication_errors.png)

## Request State Change

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=14&orgId=1) tracks request creation and request state changes.

![Request State Change](assets/request_creation_and_state_change.png)

## Projects / min

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=12&orgId=1) tracks projects destroyed and created within a minute.

![Projects per minute](assets/projects_per_minute.png)

## Packages / min

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=29&orgId=1) tracks packages destroyed and created.
 
![Packages per minute](assets/packages_per_minute.png)

## Total projects

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=19&orgId=1) tracks the total amount of projects that were created and destroyed.

![Total projects](assets/total_projects.png)

## Total packages

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=16&orgId=1) tracks the total amount of packages that were created and destroyed.

![Total packages](assets/total_packages.png)

## User Creation

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=8&orgId=1) tracks the total amount of users that were created within an hour.

![User Creation](assets/user_creation.png)

## Beta Users

[This panel](https://obs-measure.opensuse.org/d/cqzJSqWik/application-health-overview?viewPanel=21&orgId=1) tracks the total amount of users who joined and left the beta program.

![Beta Users](assets/beta_users.png)

# Detailed Errors Dashboard

[This dashboard](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?orgId=1&refresh=30s) gives a detailed picture of the errors happening in the application. Each type of error has its own panel.

## Internal server errors

[This panel](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=2&orgId=1&refresh=30s) tracks 500 Server errors, translated as Unhandled Exceptions thrown by the application.

:warning: It will send an alert when there are more than 10 errors per minute during 2 minutes.

Exhaustive details for each exception can be found in [our exception tracker](https://github.com/openSUSE/open-build-service/wiki/Site-Reliability#exception-tracking)

## Other error panels

* [400 (Bad Request)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=3&orgId=1&refresh=30s).
* [401 (Unauthorized)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=4&orgId=1&refresh=30s)
* [403 (Forbidden)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=6&orgId=1&refresh=30s)
* [404 (Not found) / min](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=5&orgId=1&refresh=30s)
* [408 (Request Timeout)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=8&orgId=1&refresh=30s)
* [422 (Unprocessable Entity)](https://obs-measure.opensuse.org/d/UWzXvb4Mz/error-rates?viewPanel=7&orgId=1&refresh=30s)

# Implementation

Our AHM stack consists of:

## RabbitMQ

Metrics we collect are sent to [RabbitMQ](https://www.rabbitmq.com/) to the `metrics` queue.

Some of those metrics are:

* [Login information](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/controllers/webui/webui_controller.rb#L241), ranging from [user creation](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/user.rb#L109) or [user deletion](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/user.rb#L661) to [authentication errors](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/controllers/webui/session_controller.rb#L42) or even [users entering or exiting our public beta program](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/user.rb#L901).
* [Status message acknowledging](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/controllers/webui/status_messages_controller.rb#L45)
* Several [events](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/base.rb#L259), like [package updates](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/update_package.rb#L3), [branching performed](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/branch_command.rb#L4) or [reviews wanted](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/models/event/review_wanted.rb#L3).


## Telegraf

[Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) fetches these metrics using the [amqp_consumer input plugin](https://github.com/openSUSE/open-build-service/blob/master/contrib/telegraf.conf#L101) and reports them to InfluxDB using the [influxdb output plugin](https://github.com/openSUSE/open-build-service/blob/master/contrib/telegraf.conf#L74).

## InfluxDB

[InfluxDB](https://www.influxdata.com/) stores the time series data we collect (database `telegraf`).

## Grafana

[Grafana](https://grafana.com/) is used to create graphs to visualize the collected data.

# Development setup

Instructions for setting up the development environment for AHM can be found in our [docker documentation](https://github.com/openSUSE/open-build-service/wiki/Development-Environment-Overview#ahm-application-health-monitoring)


## Configure Grafana

Go to Grafana frontend, http://localhost:8000, and login (admin/admin).

Add a new data source by adding following data:

> Type: InfluxDB  
> URL: http://influx:8086  
> Database: telegraf  
> User: grafana  
> Password: grafana
