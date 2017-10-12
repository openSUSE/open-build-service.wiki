This page is a detailed description of our development environment. For a general introduction check out our [contribution guide](https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md).

## Containers (docker)
There is one distro container everything else is built upon (`base`), 3 daemon containers (`backend`, `memcached`, `mariadb`), one *cache* container (`frontend-base`) and one dynamic container (`frontend`) in our development environment.

The [distro and daemon containers](https://hub.docker.com/u/openbuildservice/) change seldom, only if there are new software or configuration requirements for the service. e.g. if we change the Dockerfile to install new rpms, change a configuration file etc.

The `frontend` container for the Ruby on Rails app often writes files to the git checkout, so it depends on running with a user with the same ID as your own user. That's the reason it has to be build by you. If there are new software or configuration requirements (e.g. you change the Dockerfile) you have to let the other developers know to rebuild their container (best to do in the pull-request you change the Dockerfile with). Changes to the gem bundle are picked up automatically!

The `frontend-base` container is providing the ruby installation for the rails app and serves as a kind of *cache* for the gem bundle. Every time the gem bundle changes it get's rebuilt and pushed to the docker hub (by travis-ci) so the next build of the `frontend` container has already all the gem installed. 

## Services (docker-compose)
Available services in our development environment are:
  - db
  - cache
  - backend
  - worker
  - frontend

Where it makes sense they expose their service also to your host machine so you can inspect the services with the standard tools. For instances you can connect to the *db* service via the standard SQL tools on *localhost:3306*. 

The services also have their dependencies defined so they will bring up everything they need (for instance the worker will start a backend, if it isn't running).

## Tips & Tricks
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
0. `docker-compose up`
1. Add binding.pry to some spec
2. `docker-compose exec frontend rspec spec/mixins/statistics_calculations_spec.rb`

#### Debugging the rails app with pry
Debugging the running rails application will start the `pry` session in the `rails` output so you need to start the `rails server` on it's own.

0. Add binding.pry to some code path
1. `docker-compose up -d worker backend cache db`
2. `docker-compose run --rm --service-ports frontend rails server`
3. Access your code path and pry will run

#### (Re)create your database
`docker-compose run --rm frontend rake db:drop dev:bootstrap`

### Containers 
#### Remove all containers
0. `docker-compose stop`
1. `docker-compose rm`

#### Remove a single container
0. `docker-compose stop frontend`
1. `docker-compose rm frontend`

### Images
#### Remove all images
`docker image prune`

#### Remove a single image
`docker image rm openbuildservice/frontend-base`

#### Change a static image
If you need to change one of the static images/Dockerfiles you can rebuild your local images with

```
rake docker:maintainer:rebuild
```

**after**(!!!) your pull request with the changes is merged please run

```
rake docker:maintainer:publish
```

to publish the containers to the docker hub (you need access to the [openbuildservice organization](https://hub.docker.com/u/openbuildservice/)).

#### Change the frontend image
If you need to change the *frontend* Dockerfile you can rebuild your local image with

```
docker-compose build frontend
```

in your pull request that changed the Dockerfile let the other developers (@openSUSE/open-build-service) know that they need to rebuild their *frontend* container...

### Rake tasks
There are a couple of rake tasks that you can run from the root of your git checkout. They are mainly
used for our [CI cycle](https://travis-ci.org/openSUSE/open-build-service/builds) but of course you can run them also on your machine. 

#### Run the frontend test suite (only rspec so far)
`rake docker:test:frontend`

#### Run the backend test suite
`rake docker:test:backend`

#### Lint the code-base
`rake docker:test:lint`

### Reset everything and start from scratch 💣
Sometimes you just have to go back to where you have started....

1. `docker-compose stop`
2. `docker-compose rm`
3. `docker image prune -a`
4. `docker-compose run --rm frontend rake dev:bootstrap`
5. `docker-compose up`

## Troubleshooting

### Problem

The fronend fails to start and you see a message like

```
frontend_1  | 09:25:14 web.1     | A server is already running. Check /obs/src/api/tmp/pids/server.pid.
...
openbuildservice_frontend_1 exited with code 1
```

### Solution

It can happen that a docker instance get's shut down to quick and thus doesn't clean up properly. 
To solve this delete the pid file of a previous docker run.

```
rm  tmp/pids/server.pid
```
