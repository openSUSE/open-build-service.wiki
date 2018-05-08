

## Installation

#### Master

```bash
  zypper install salt-master
  systemctl start salt-master.service
```


#### Minion

```bash
  zypper install salt-minion
  systemctl start salt-minion.service
```

More details can be found in the official [installation guide](https://docs.saltstack.com/en/latest/topics/installation/suse.html)

## Configuration

Refer to the [configuration guide](https://docs.saltstack.com/en/latest/ref/configuration/index.html#configuring-salt) for more information about generaly setting up salt minion(s) and master.


#### Master

Add OBS related states to `/etc/salt/master`:

```yaml
base:
  G@role:frontend
    - frontend_package
```

#### Minion

Define the frontend role by adding following line to `/etc/salt/minion`:

```yaml
grains:

  roles:
    - frontend
```

State files:

Create the `top.sls` file in `/srv/salt`:

```yaml
base:
  '*':
    - update_obs_api
```

Create the frontend state file in `/srv/salt/update_obs_api.sls`:

```yaml
frontend_packages:
  pkg.latest:
    - pkgs:
      - obs-api
      - obs-factory-engine
  service.running:
    - name: obsapidelayed
```

## Applying salt states

```bash
salt 'obs-frontend' state.apply
```