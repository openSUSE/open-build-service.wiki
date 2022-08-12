We collect metrics about the performance of our Ruby on Rails app, such as throughput, latency or error rates of the various components we use in this app.

An entry point to view those metrics is our [Application Performance Overview Dashboard](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?orgId=1&refresh=5m) on [https://obs-measure.opensuse.org/](https://obs-measure.opensuse.org/).

You can login with your GitHub account and should get the Editor role.

Our APM stack consists of:

## InfluxDB and influxdb-rails gem

The metrics are stored into InfluxDB with the [influxdb-rails gem](https://github.com/influxdata/influxdb-rails). The data source is `InfluxDB-Rails`.

The gem consume the events that [Rails instruments by default](https://guides.rubyonrails.org/active_support_instrumentation.html#rails-framework-hooks) and stores them directly to InfluxDB using the [configuration](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/config/initializers/influxdb_rails.rb) defined in our application.

### How to Send Metrics

```ruby
# Replace $METRIC_NAME$ and $METRIC_VALUE$ with the according name/value.
# Tags are useful to filter metrics, add them as needed in the hash for `tags`.
InfluxDB::Rails.instrument('$METRIC_NAME$', tags: { a: 1, foo: 'bar' }, values: { value: $METRIC_VALUE$ })
```

### Best Practices

Whenever possible, we extract instrumentation code to the [src/api/app/instrumentations](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/instrumentations) directory. This is possible with the use of [concerns](https://api.rubyonrails.org/classes/ActiveSupport/Concern.html) which are then included in the class which they instrument.

In [controllers](https://guides.rubyonrails.org/action_controller_overview.html), rely on [filters](https://guides.rubyonrails.org/action_controller_overview.html#filters) (all filters are listed [here](https://api.rubyonrails.org/classes/AbstractController/Callbacks/ClassMethods.html)). In [ActiveRecord](https://guides.rubyonrails.org/active_record_basics.html) models, rely on callbacks from [ActiveRecord::Callbacks](https://api.rubyonrails.org/classes/ActiveRecord/Callbacks.html). In [ActiveModel](https://guides.rubyonrails.org/active_model_basics.html) models, you can also rely on callbacks, but they are from [ActiveModel::Callbacks](https://api.rubyonrails.org/classes/ActiveModel/Callbacks.html). Using ActiveModel::Callbacks is also possible in other classes by extending the classes with ActiveModel::Callbacks.

Please also mind our general [[Best practices for monitoring]]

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