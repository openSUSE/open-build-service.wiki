If you need to profile component, we suggest to use https://github.com/MiniProfiler/rack-mini-profiler

To avoid to change the development permanently, you can do it on demand.

Start your frontend container as:

```docker-compose run --rm --service-ports frontend bash -c "bundle exec rake ts:start && bash"```

Edit your Gemfile and add the following lines:

```
 gem 'rack-mini-profiler'
 gem 'flamegraph'
 gem 'stackprof'
 gem 'memory_profiler'

```

Then run ´bundle install` and start the server with `rails s -b 0.0.0.0`

