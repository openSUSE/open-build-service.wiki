## Introduction

[OBS:Server:Unstable](https://build.opensuse.org/project/show/OBS:Server:Unstable) is the project where we package everything that is needed to build our OBS packages, obs-server, as well as our OBS Appliances.

All this is based on [RPM](http://rpm.org/) package format.
That means that any GEM we need (**development and production env**) in our app has to be packaged here as RPM.

## The general setup

All our packaged GEMs are branched from [devel:languages:ruby:extensions](https://build.opensuse.org/project/show/devel:languages:ruby:extensions).

## Travis (ubuntu package builds)

There are a few packages we need for (travis)[https://travis-ci.org/openSUSE/open-build-service], our CI.
That's why there are some packages built for ubuntu.

## Depfu

[Depfu](https://depfu.com/) is an application that continuously checks for
new GEM releases for the GEMs we use in OBS. Whenever it finds a new GEM
version it creates a Pull Request for it.

We then have to:

* Verify the new GEM doesn't cause any regressions in OBS, eg. look through the
  changelog for the new GEM version.

* Update our OBS:Server:Unstable project so that it provides the new GEM version.

* Merge the depfu PR.

## Branching new GEMs

  To branch an existing GEM from a devel:languages:ruby:extensions run.
  ```
    osc branch devel:languages:ruby:extensions $package OBS:Server:Unstable
  ```

  Afterwards you need to lock the package revision to avoid automatic updates
  caused by package changes in the linked package.

  ```
    osc setlinkrev OBS:Server:Unstable $package
  ```

## Updating GEMs in our projects

    There are two possible scenarios:

* The new package version is available in devel:languages:ruby:extensions.

  In that case you just have to update the locked package revision.
  ```
    osc setlinkrev OBS:Server:Unstable $package
  ```

* The new package version is not available in devel:languages:ruby:extensions.

  You will need to package the gem yourself. Please refer to [our packaging guide](https://github.com/openSUSE/open-build-service/wiki/Packaging-GEMs) to do so.