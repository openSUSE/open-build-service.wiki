Just a checklist about what we have to do to update the base operating system of https://build.opensuse.org

## OBS:Server:Unstable

- [ ] [Enable the new OS as repository](https://build.opensuse.org/repositories/OBS:Server:Unstable)
- [ ] [Get everything to build](https://build.opensuse.org/project/monitor/OBS:Server:Unstable)

## CI Cycle

- [ ] Update container repo in [OBS:Server:Unstable:Containers](https://build.opensuse.org/project/show/OBS:Server:Unstable:Containers)
- [ ] Update [OBS:Server:Unstable:Containers/base](https://build.opensuse.org/package/show/OBS:Server:Unstable:Containers/base) image
- [ ] Update our [SCM/CI workflow](https://github.com/openSUSE/open-build-service/pull/14719)
- [ ] Disable package test suite in [OBS:Server:Unstable](https://build.opensuse.org/projects/OBS:Server:Unstable/prjconf) project configuration
- [ ] Update [kurren](https://github.com/openSUSE/kurren/pull/139)

## Test Server

- [ ] Update [[Our Testing Server]]

## Deployment

- [ ] Update [obs_deploy](https://github.com/openSUSE/obs_deploy/pull/18)
- [ ] Update [ansible-obs](https://github.com/openSUSE/ansible-obs/pull/83)
- [ ] Update production