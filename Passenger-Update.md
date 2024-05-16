If Passenger is updated in [OBS:Server:Unstable](https://build.opensuse.org/package/show/OBS:Server:Unstable/rubygem-passenger), 
we need to update it in the reference server during the *maintenance window*.

Steps:

* Log into the reference server
* `zypper ref`
* Put apache in [maintenance mode](https://github.com/openSUSE/open-build-service/wiki/build.opensuse.org#apache)
* Update passenger-related packages: `ypper up`
* Deploy as usual (with ansible-obs)
* Re-apply monkey-patched changes, if any.
* Remove apache [maintenance mode](https://github.com/openSUSE/open-build-service/wiki/build.opensuse.org#apache)
* Restart services:
  * `systemctl restart obs-api-support.target`
  * https://github.com/openSUSE/open-build-service/wiki/build.opensuse.org#local-services