For performance monitoring we also use [InfluxDB](https://docs.influxdata.com/) together with the [influxdb-rails gem](https://github.com/influxdata/influxdb-rails). We basically have four dashboards on [obs-measure.opensuse.org](https://obs-measure.opensuse.org) which are described in the following section.

# Dashboards

## Overview dashboard
[This dashboard](https://obs-measure.opensuse.org/d/SgGqrOqmz/performance-overview?orgId=1&refresh=5m) gives you an overview of the general performance of our rails application like slow actions, templates or queries. If you want to have a detailed insight of one action, you need to go to the _Action_ dashboard (see next section).

It is possible to switch between API and WebUI.

![selection_022](assets/performance_overview.png)


## Action dashboard
[This dashboard](https://obs-measure.opensuse.org/d/Gpp3B1Pik/action?orgId=1) gives you a detailed picture of some specific action. It shows how much time an SQL, a rendering template or a backend requests takes. You can select the action on the drop down at the top left of the page. 

![selection_023](assets/action_dashboard.png)

## Latest requests dashboard

On both the _Performance Overview_ and the _Action_ dashboards you can find a table with the latests requests:

![selection_024](https://user-images.githubusercontent.com/3799140/51116046-3cc82500-180a-11e9-8cd1-8be55b68f3c3.png)

When you click on the request ID it will bring you to the request dashboard. This dashboard shows you all the information for this request.

## Response Time
In the _Performance Overview_ dashboard we can choose the interface (API or WebUI). However, this behavior prevents us to configure alerts.

Therefore, we created the _Response Time_ dashboard where we have one panel per kind of interface.
This way we can set up alerts that notify when a request takes too long to respond.

# Implementation
The metrics are stored automatically in InfluxDB with the [influxdb-rails gem](https://github.com/influxdata/influxdb-rails). 

The gem consume the events that [Rails instruments by default](https://guides.rubyonrails.org/active_support_instrumentation.html#rails-framework-hooks) and stores them using the [configuration](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/config/initializers/influxdb_rails.rb) defined in our application.

## Additional Tags

Additionally to the tags and values stored by influxdb-rails, we additionally track this data:

*Tags:*
```ruby
{
  interface: :webui # [:api, :webui, :job, :clock, :backend]
  beta: false # [true, false]
  anonymous: false # [true, false]
}
```

See [the source code](https://github.com/openSUSE/open-build-service/blob/dd6efc24b9802afe1c376f6aceb1198f14fbcaba/src/api/app/controllers/webui/webui_controller.rb#L317) for more details.

## Backend instrumentation
We measure the backend responses with our custom influxdb-rails subscriber. Have a look at [#6552](https://github.com/openSUSE/open-build-service/pull/6552) and [#6441](https://github.com/openSUSE/open-build-service/pull/6441) for details.

Different to the other series, the backend series has splitted the location tag in to ``backend_location`` and ``controller_location``. The ``backend_location`` refers to the method in ``Backend::Api`` and the ``controller_location`` refers to the controller action.

