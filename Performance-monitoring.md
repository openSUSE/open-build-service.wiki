For performance monitoring we also use [InfluxDB](https://docs.influxdata.com/) together with the [influxdb-rails gem](https://github.com/influxdata/influxdb-rails). We basically have three dashboards on [metrics.opensuse.org](https://metrics.opensuse.org/) which are described in the following section.

# Dashboards

## Overview dashboard
[This dashboard](https://metrics.opensuse.org/d/qjkd7uBmz/rails-metrics?refresh=5m&orgId=1) gives you an overview of the general performance of our rails application like slow actions, templates or queries. If you want to have detailed insights of one action, you need to go to the Action dashboard (see next section).

It is possible to switch between API and WebUI.

![selection_022](https://user-images.githubusercontent.com/3799140/51116043-376ada80-180a-11e9-90b3-8f131318548b.png)


## Action dashboard
[This dashboard](https://metrics.opensuse.org/d/Gpp3B1Pik/action-dashboard?orgId=1) gives you insights of the different actions like how much time the SQL, rendering template or backend request takes. You can select the action and beta variable on the drop down on the top left of the page. 

![selection_023](https://user-images.githubusercontent.com/3799140/51116044-39cd3480-180a-11e9-9ef8-d80647cf157b.png)

## Request dashboard

On both the general and the action dashboard you can find a table with the latests requests:

![selection_024](https://user-images.githubusercontent.com/3799140/51116046-3cc82500-180a-11e9-8cd1-8be55b68f3c3.png)

When you click on the request ID it will bring you to the request dashboard. This dashboard shows you all information of this request.

# Implementation

## Measurements
In InfluxDB a measurement is conceptually similar to a table in a relational database. Currently we have these measurements:

* rails.backend: Backend requests time
* rails.controller: total response time
* rails.db: combined SQL time per request
* rails.exceptions: rack exceptions (currently we don't use it)
* rails.render_collection: render time of a collection
* rails.render_partial: render time of a partial
* rails.render_template: render time of a template
* rails.sql: SQL queries
* rails.view: combined view render time per request

For more details have a look at https://github.com/influxdata/influxdb-rails.

## Additional data

The metrics are stored automatically in InfluxDB with the [influxdb-rails gem](https://github.com/influxdata/influxdb-rails). Additionally to the tags and values stored by influxdb-rails, we additionally track this data:

*Tags:*
```ruby
{
  interface: :webui # [:api, :webui, :job, :clock, :backend]
  beta: false # [true, false]
  anonymous: false # [true, false]
}
```

*Values:*
```ruby
{
  request: '123-abc'
}
```

For details have a look at [06bc7c](https://github.com/openSUSE/open-build-service/pull/6755/commits/06bc7c43a3500e049adceea9c503d213884c1a5f)

## Backend instrumentation
We measure the backend responses with our own influxdb-rails subscriber. Have a look at [#6552](https://github.com/openSUSE/open-build-service/pull/6552) and [#6441](https://github.com/openSUSE/open-build-service/pull/6441) for details.

Different to the other series, the backend series has splitted the location tag in to ``backend_location`` and ``controller_location``. The ``backend_location`` refers to the method in ``Backend::Api`` and the ``controller_location`` refers to the controller action.

## experimental-influxdb-rails gem
The maintainer of the influxdb-gem usually integrate our improvements really quick. However, sometimes we would like to try out our improvements with production data. Therefore @ChrisBr created the [experimental-influxdb-rails gem](https://rubygems.org/gems/experimental-influxdb-rails) based on his fork. As soon as there is 1.0 of influxdb-rails is released, we should switch back to use this gem. 









