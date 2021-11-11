We have different CI pipelines, each one with different propose.  They are: 

* [CircleCI](#circleci)
* [Github Actions](#github-actions)
* [OpenQA](#openqa)
* [Build Service](#build-service)

Let's explain what is involved in each Pipeline: 

## CircleCI

The Circleci configuration is separated in two files: [`.circleci/config.yml`](https://github.com/openSUSE/open-build-service/blob/master/.circleci/config.yml) and [`.circleci/conditional_config.yml`](https://github.com/openSUSE/open-build-service/blob/master/.circleci/conditional_config.yml).  

To avoid wasting resources, we are using circle-ci's [dynamic configuration](https://circleci.com/blog/building-cicd-pipelines-using-dynamic-config/) feature to executing specific workflows or jobs based on [which files are modified](https://circleci.com/docs/2.0/configuration-cookbook/?section=examples-and-guides#execute-specific-workflows-or-steps-based-on-which-files-are-modified). In the `config.yml` we set some variables based on which files changed. These variables are used then in the `conditional_config.yml` as conditional to start jobs and workflows. 

Images used by CircleCI: 

We try to eat our own dog food as much as we can. Therefore, we use OBS to build images with the software necessary to run OBS in production. The images can be found [here](https://build.opensuse.org/package/show/OBS:Server:Unstable:Containers/). We have images for frontend testing, backend testing and for our own development environment.  

## Github Actions

Since Github introduced the github actions, we started to move some part of the automation that we had too there. The configuration can be found in the directory [`.github/workflows`](https://github.com/openSUSE/open-build-service/tree/master/.github/workflows). For now, we have two Github Actions workflow: The Pull Request labeler, used to label a PR accordingly and Brakeman, a static analysis security vulnerability scanner for Ruby on Rails applications 

## OpenQA

OpenQA is used to test a bootable media, go through the install process and test if the UI is up and running. We don't use the bootable ISO in production, but we provide it as installer for our customers. Therefore, we test it too. The specs for that can be found [`dist/t`]( https://github.com/openSUSE/open-build-service/tree/master/dist/t)

## Build Service

While building our package [`obs-server`](https://build.opensuse.org/package/show/OBS:Server:Unstable/obs-server), we run some tests and migrate the db, to make sure that nothing broke.  