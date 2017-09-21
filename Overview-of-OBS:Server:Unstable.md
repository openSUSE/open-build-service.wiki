## Introduction

Our deployed OBS instance as well as our OBS releases are based on the [RPM](http://rpm.org/) package format. For that to work we re-package all our GEMs via RPM.

For [build.opensuse.org](https://build.opensuse.org/) and our Unstable release this happens in [OBS:Server:Unstable](https://build.opensuse.org/project/show/OBS:Server:Unstable).

Our OBS releases are packaged in [OBS:Server:2.8:Staging](https://build.opensuse.org/project/show/OBS:Server:2.8:Staging).

## The general setup

All our packaged GEMs are branched from [devel:languages:ruby:extensions](https://build.opensuse.org/project/show/devel:languages:ruby:extensions).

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