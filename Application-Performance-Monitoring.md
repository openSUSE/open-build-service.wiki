We collect metrics about the performance of our Ruby on Rails app, such as throughput, latency or error rates of the various components we use in this app.

An entry point to view those metrics is our [Application Performance Overview Dashboard](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?orgId=1&refresh=5m) on [https://obs-measure.opensuse.org/](https://obs-measure.opensuse.org/).

You can login with your GitHub account and should get the Editor role.

Our APM stack consists of:

## InfluxDB and influxdb-rails gem

The metrics are stored into InfluxDB with the [influxdb-rails gem](https://github.com/influxdata/influxdb-rails). The data source is `InfluxDB-Rails`.

The gem consume the events that [Rails instruments by default](https://guides.rubyonrails.org/active_support_instrumentation.html#rails-framework-hooks) and stores them directly to InfluxDB using the [configuration](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/config/initializers/influxdb_rails.rb) defined in our application.

## Additional Tags

Additionally to the tags and values stored by influxdb-rails we also track this data for every measurement:

*Tags:*
```ruby
{
  interface: :webui # [:api, :webui, :job, :clock, :backend]
  beta: false # [true, false]
  anonymous: false # [true, false]
}
```

## OBS Backend instrumentation

We also measure the OBS backend responses with our [custom influxdb-rails subscriber](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/lib/backend/instrumentation.rb).



