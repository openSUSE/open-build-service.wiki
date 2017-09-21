# Introduction

Our deployed OBS instance as well as our OBS releases are based on the [RPM](http://rpm.org/) package format. For that to work we re-package all our GEMs via RPM.

For [build.opensuse.org](https://build.opensuse.org/) and our Unstable release this happens in [OBS:Server:Unstable](https://build.opensuse.org/project/show/OBS:Server:Unstable).

Our OBS releases are packaged in [OBS:Server:2.8:Staging](https://build.opensuse.org/project/show/OBS:Server:2.8:Staging).

# The general setup

All our packaged GEMs are branched from [devel:languages:ruby:extensions](https://build.opensuse.org/project/show/devel:languages:ruby:extensions).

