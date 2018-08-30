# Ruby Update

## Package
Find and replace all ``ruby2.5`` (old version) with ``ruby2.6`` (new version) in the ``OBS:Server:Unstable`` project config. The goal is to get all packages successfully building. 

## OBS
Find and replace all ``ruby2.5`` (old version) with ``ruby2.6`` in the obs code and get in working in our CI. It might be necessary to update some gems or fix deprecation warnings. The last ruby update PR can be found here: https://github.com/openSUSE/open-build-service/pull/4464

## Deployment
Try to update the build-test instance. Please note that we build the packages for build-test in build-test!
Some hints:
- Update the ruby version in ```/etc/apache2/conf.d/mod_passenger.conf```
- Update the ruby version in ```/root/.bashrc```
- Kill clockwork (otherwise you have two instances running after the upgrade)
- Update with ```zypper up obs-api obs-common obs-factory-engine```
- Restart delayed job ```rcobsapidelayed restart```
- Update the ``/dist/README.updaters`` file