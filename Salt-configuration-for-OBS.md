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

Follow the [configuration guide](https://docs.saltstack.com/en/latest/ref/configuration/index.html#configuring-salt) to set up the salt minion(s) and master.