This page is a detailed description of our development environment. For a general introduction check out our [contribution guide](https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md).

## Containers
There are 5 service (base, backend, worker, memcached, mariadb) and one dynamic container (frontend) in our development environment.

The [service containers](https://hub.docker.com/u/openbuildservice/) change seldom, only if there are new software or configuration requirements for the service (e.g. you change the Dockerfile).

The frontend container for the Ruby on Rails app often writes files to the git checkout, so it depends on running with a user with the same ID as your own user. That's the reason it has to be build by you. If there are new software or configuration requirements (e.g. you change the Dockerfile) you have to let the other developers know. Changes to the Gemfiles are picked up automatically. 

## Tips & Tricks
A collection of ways you can achieve what you want to do with our development environment.

### Stop all containers

### Start a single container

### Attach to a running container

### Run a single test

### Debugging with pry

### Change our static containers
