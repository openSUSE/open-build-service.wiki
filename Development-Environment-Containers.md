- [Introduction](#introduction)
- [Containers Used in the Development Environment](#containers-used-in-the-development-environment)
- [Containers Used in the Continuous Integration Platform](#containers-used-in-the-continuous-integration-platform)

## Introduction

How to describe something where, as the chicken or the egg, you don't remember wich one came first? :innocent: 

OBS is currently configured for creating docker containers, that are used for:
- setting up the development environment, and
- running the test suite in the CI platform.

This document describes, how the container images involved in both purposes are created.

## Containers Used in the Development Environment

The OBS development environment uses sets of docker containers, defined in a couple of docker-compose files. For example, the main docker-compose file ([docker-compose.yml](https://github.com/openSUSE/open-build-service/blob/master/docker-compose.yml)) orchestrates these services: db, cache, backend, worker, and frontend. Each of these services relies in one docker container.

The base images used by these docker containers are created by OBS inside this [OBS project](https://build.opensuse.org/project/show/OBS:Server:Unstable:container:Leap151). In this project, each of its packages is configured with a `Dockerfile` file, so they build one docker image. And, when the build of the docker image is successful, OBS also publishes the images to the [openSUSE registry](https://registry.opensuse.org/).

### Why are there different sets of container images?

It is convinient. Using sets of containers allows to only provide a certain functionality in a container, to reuse that container, and do it with the minimum amount of software dependencies.

For example, some OBS package is the only one in a set that has a dependency on the `mariadb` package in its docker definition: OBS will build only that docker image when the package `mariadb` is updated.

### When is it a new build triggered?

As we saw in the previous section, OBS packages with `Dockerfile` files automatically trigger a build each time a dependent package is updated.

This helps most of the times, for most of the OBS packages that create the docker images. But the case of the `frontend-base` OBS package is special. In this case we need to build a new docker image each time there is a change in the default branch for the [OBS GitHub project](https://github.com/openSUSE/open-build-service/tree/master). To accomplish that, we make use of the [obs_scm](https://github.com/openSUSE/obs-service-tar_scm#obs_scm) service, and GitHub webhooks. This is already described in the [OBS User Guide](https://openbuildservice.org/help/manuals/obs-user-guide/cha.obs.source_service.html).

## Containers Used in the Continuous Integration Platform

OBS continous integration testing is performed using CircleCI. This is defined in the [.circleci/config.yml](https://github.com/openSUSE/open-build-service/blob/master/.circleci/config.yml) file.

To not change the `image` tags used in this configuration file, a level of indirection is added: the OBS project [OBS:Server:Unstable:container:CI](https://build.opensuse.org/project/show/OBS:Server:Unstable:container:CI) was created, with packages that are package links to the packages used in the development environment.