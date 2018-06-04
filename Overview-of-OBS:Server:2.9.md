## Introduction

[OBS:Server:2.9](https://build.opensuse.org/project/show/OBS:Server:2.9) is the project that contains our released OBS 2.9 OBS packages (obs-server), as well as our OBS Appliances.

## The general setup

The actual development work happens in [OBS:Server:2.9:Staging](https://build.opensuse.org/project/show/OBS:Server:2.9:Staging). This means that any package you want to add or update should be packaged there. However, changes to the project configuration should be done in [OBS:Server:2.9](https://build.opensuse.org/project/show/OBS:Server:2.9).

Once the development is done and everything is tested we release the package. That's when the packages in OBS:Server:2.9 are getting updated.

```
  osc release OBS:Server:$VERSION:Staging
```

The full release process is documented in our [minor](https://github.com/openSUSE/open-build-service/wiki/OBS-Minor-Release-HOWTO) (updates of 2.9.\<minor-version\>) and [major](https://github.com/openSUSE/open-build-service/wiki/OBS-Major-Release-HOWTO) (updates of 2.\<major-version\>) release guides.

## OBS-Appliance

We are building Appliances of official releases for a couple of platforms. Among the images we build are Hybrid ISOs and images for VMware, docker and LXC. Our appliances are based on openSUSE LEAP 42.3.

All these images are build and configured via KIWI. We have one main [OBS-Appliance](https://build.opensuse.org/package/show/OBS:Server:2.9:Staging/OBS-Appliance) and a couple
of **OBS-Appliance-\*** that are branched from OBS-Appliance.
Each branch has a slightly adjusted configuration to build the different image types.

That way we keep the differences between our OBS Appliances minimal and also ensure that changes are applied to appliances.