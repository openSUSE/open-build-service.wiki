We manage our ruby GEM bundle with some services. Those differ a little between master and released versions.

## Master Branch
You will see many pull requests labeled with depfu against our master branch. [Depfu](https://depfu.com/) is a hosted service and continuously updates our dependencies one at a time via pull requests with all the info you need.          

To ship gems in our bundle to our users we make use of the [bundle_gems](https://github.com/openSUSE/obs-service-bundle_gems) OBS service that is running in the [OBS:Server:Unstable/obs-server](https://build.opensuse.org/package/show/OBS:Server:Unstable/obs-server) package. There is no manual interaction needed.

## Releases Branches (2.8, 2.9 etc.)
Similar to the depfu pull-reqeuets you will sometimes see pull-requests with the label dependencies and security from another bot called [Dependabot](https://dependabot.com/). We use this hosted service to continuously do security updates for our dependencies in the released versions.

In releases `<= 2.10` we distribute the OBS gems as individual RPM packages. You can learn more about this setup
in on the [[Packaging-GEMs]] page.
