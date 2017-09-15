This page is a detailed description of our development environment. For a general introduction check out our [contribution guide](https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md).

## Containers (docker)
There is one base container (base), 4 daemon containers (backend, worker, memcached, mariadb) and one dynamic container (frontend) in our development environment.

The [base and daemon containers](https://hub.docker.com/u/openbuildservice/) change seldom, only if there are new software or configuration requirements for the service (e.g. you change the Dockerfile).

The frontend container for the Ruby on Rails app often writes files to the git checkout, so it depends on running with a user with the same ID as your own user. That's the reason it has to be build by you. If there are new software or configuration requirements (e.g. you change the Dockerfile) you have to let the other developers know to rebuild their container (best to do in the pull-request you change the Dockerfile with). Changes to the Gemfiles are picked up automatically. 

## Services (docker-compose)
There are 5 services (db, cache, backend, worker, frontend) in our development environment which start the respective part of the OBS and are based on the containers.

Where it makes sense they expose their service also to your host machine so you can inspect the services with the standard tools. For instances you can connect to the *db* service via the standard SQL tools on *localhost:3306*. 

The services also have their dependencies defined so they will bring up everything they need (for instance the worker will start a backend if it isn't running).

## Tips & Tricks
A collection of ways you can achieve what you want to do with our development environment. This will not and can not replace [docker and docker-compose documentation](https://docs.docker.com/). You are strongly encouraged get familiar with those tools!

### Stop containers
* Stop all containers: `docker-compose stop`
* Stop a single container: `docker-compose stop backend`

### Start containers
* Start all containers: `docker-compose up`
* Start a single container: `docker-compose up cache`

### Check running containers
`docker-compose ps`

### Attach to a running container

### Run a single test

### Debugging with pry

### Change our static containers
