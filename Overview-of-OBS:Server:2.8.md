## Introduction

[OBS:Server:2.8](https://build.opensuse.org/project/show/OBS:Server:2.8) is the project that contains our released OBS 2.8 OBS packages (obs-server), as well as our OBS Appliances.

## The general setup

The actual development work happens in [OBS:Server:2.8:Staging](https://build.opensuse.org/project/show/OBS:Server:2.8:Staging). This means that any package you want to add or update should be packaged there. However, changes to the project configuration should be done in [OBS:Server:2.8](https://build.opensuse.org/project/show/OBS:Server:2.8).

Once the development is done and everything is tested we release the package. That's when the packages in OBS:Server:2.8 are getting updated.

```
  osc release OBS:Server:$VERSION:Staging
```

The full release process is documented in our [minor](https://github.com/openSUSE/open-build-service/wiki/OBS-Minor-Release-HOWTO) (updates of 2.8.\<minor-version\>) and [major](https://github.com/openSUSE/open-build-service/wiki/OBS-Major-Release-HOWTO) (updates of 2.\<major-version\>) release guides.