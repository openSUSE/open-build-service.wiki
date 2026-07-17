Of course we make use of the OBS reference server https://build.opensuse.org to ship OBS binaries to our users. Eat your own :dog2: :hankey: :exclamation: :smile: 

For this we have our own top level project OBS:Server and some projects below it and of course (RPM) packages, (KIWI) appliances and (Docker) container images.

## Unstable
[OBS:Server:Unstable](https://build.opensuse.org/project/show/OBS:Server:Unstable) contains OBS binary packages of our master branch and all dependencies needed to build/run those. Packages from O:S:U we deploy in production.

## $VERSION

[OBS:Server:$VERSION](https://build.opensuse.org/project/show/OBS:Server:2.10) (2.10 at this time) contains binary packages of our release branch and all dependencies needed to build/run those. This is the repository our users have enabled on their operating system. 

### $VERSION:Staging

As you can imagine we don't want our users to **immediately** get all changes we do to our packages delivered to their systems. We want this to be timed and tested releases. That is why packaging for released versions happens in a sub-project called [OBS:Server:$VERSION:Staging](https://build.opensuse.org/project/show/OBS:Server:2.10:Staging). Any package you want to add or update should be packaged there. 

The full release process is documented in our [minor](https://github.com/openSUSE/open-build-service/wiki/OBS-Minor-Release-HOWTO) (updates of 2.10.\<minor-version\>) and [major](https://github.com/openSUSE/open-build-service/wiki/OBS-Major-Release-HOWTO) (updates of 2.\<major-version\>) release guides.