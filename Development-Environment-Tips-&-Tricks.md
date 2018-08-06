A collection of ways you can achieve what you want to do with our development environment. This will not and can not replace [docker and docker-compose documentation](https://docs.docker.com/). You are strongly encouraged get familiar with those tools!

### Services
#### Start/Stop/Restart all services
* `docker-compose up`
* `docker-compose stop`
* `docker-compose restart`

#### Start/Stop/Restart a single service
* `docker-compose up cache`
* `docker-compose stop backend`
* `docker-compose restart db`

#### Check running services
`docker-compose ps`

#### Attach to a running service
`docker-compose exec frontend /bin/bash -l`

#### Running commands in services
You can run any command in running services by calling `docker-compose exec`. This
command needs two parameters, the service you want to use and the command you
want to execute.

For example, to run a single test call

`docker-compose exec frontend rspec spec/mixins/statistics_calculations_spec.rb`

#### Debugging an rspec spec with pry
1. `docker-compose up`
1. Add binding.pry to some spec
1. `docker-compose exec frontend rspec spec/mixins/statistics_calculations_spec.rb`

#### Debugging the rails app with pry
Debugging the running rails application will start the `pry` session in the `rails` output so you need to start the `rails server` on it's own.

1. Add binding.pry to some code path
1. `docker-compose up -d worker backend cache db`
1. `docker-compose run --rm --service-ports frontend rails server`
1. Access your code path and pry will run

#### Run a single rspec feature (using selenium)
To run the features, you will need selenium up and running.
To run a single rspec you can do the following:

```
docker-compose -f docker-compose.yml -f docker-compose.selenium.yml run --service-ports --use-aliases --rm frontend rspec spec/features/my_cool_feature_spec.rb
```

#### Run a single test file in the old api test suite

**Note: Is that still valid?**

To run a single test, best option currently is to edit ``contric/start_minitest`` file and change the command ``bundle exec rake test:api`` to ``bundle exec rake test:api TEST=path/to/test.rb``.

#### run the full test suite like we run it in CI with:

```
docker-compose -f docker-compose.yml -f docker-compose.minitest.yml run --rm minitest bundle exec rake test
```

#### (Re)create your database
`docker-compose run --rm frontend rake db:drop dev:bootstrap`

### Containers 
#### Remove all containers
1. `docker-compose stop`
1. `docker-compose rm`

#### Remove a single container
1. `docker-compose stop frontend`
1. `docker-compose rm frontend`

### Images
#### Remove all images
`docker image prune`

#### Remove a single image
`docker image rm openbuildservice/frontend-base`

#### Change a static image
If you need to change one of the static images/Dockerfiles you can rebuild your local images with

** Note: Is it still valid? **

```
rake docker:maintainer:rebuild
```

To publish the containers to the docker hub (you need access to the [openbuildservice organization](https://hub.docker.com/u/openbuildservice/)).
**Note** that new docker images are automatically built whenever master changes. This happens via the GitHub docker service.

If needed, you can manually publish the built docker files with

** Note: Is it still valid? **

```
rake docker:maintainer:publish
```

#### Change the frontend image
If you need to change the *frontend* Dockerfile you can rebuild your local image with

```
docker-compose build frontend
```

in your pull request that changed the Dockerfile let the other developers (@openSUSE/open-build-service) know that they need to rebuild their *frontend* container...

### Rake tasks

** Note: Is it still valid? **

There are a couple of rake tasks that you can run from the root of your git checkout. They are mainly
used for our [CI cycle](https://travis-ci.org/openSUSE/open-build-service/builds) but of course you can run them also on your machine. 

#### Run the frontend test suite (only rspec so far)
`rake docker:test:rspec`

#### Run the backend test suite
`rake docker:test:backend`

#### Lint the code-base
`rake docker:test:lint`

#### Run the api test suite, all tests
`rake docker:test:minitest`

#### Setup testdata for development
Please note that this needs to get executed _inside_ the frontend container.

`rake dev:development_testdata:create`

This will create some projects, a submit request, an interconnect to build.o.o and a maintenance project.

### Reset everything and start from scratch 💣
Sometimes you just have to go back to where you have started....

1. `docker-compose stop`
1. `docker-compose rm`
1. `docker image prune -a`
1. `rake docker:build`
1. `docker-compose up`

## Troubleshooting

### Stale Rails server pid file

The frontend fails to start and you see a message like

```
frontend_1  | 09:25:14 web.1     | A server is already running. Check /obs/src/api/tmp/pids/server.pid.
...
openbuildservice_frontend_1 exited with code 1
```

That can happen if a docker instance forcefully get's shut down and thus doesn't clean up properly. To solve this delete the pid file with

```
rm  tmp/pids/server.pid
```

### The bundle is outdated
The frontend fails to start and you see a message like

```
frontend_1  | 10:53:17 web.1     | /usr/lib64/ruby/gems/2.4.0/gems/bundler-1.13.6/lib/bundler/definition.rb:179:in
`rescue in specs': Your bundle is locked to mail (2.7.0), but that version could not be found in any of the sources
listed in your Gemfile. If you haven't changed sources, that means the author of mail (2.7.0) has removed it. You'll 
need to update your bundle to a different version of mail (2.7.0) that hasn't been removed in order to install. 
(Bundler::GemNotFound)
...
openbuildservice_frontend_1 exited with code 1
```

That can happen if you or someone else changed our bundle by updating a gem version or introducing a new gem. You have to `bundle install` again in your frontend container. You can do this simply by 

```
docker-compose up --build
```