# Something is Wrong in Production

## Where do I begin?

### Is build.opensuse.org unreachable? In Maintenance Mode maybe?

If so, declare an incident and announce it on the right channels.
Follow the instructions on the [**Incident Management Protocol**](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol).
Informing is the priority number one, focusing on solving the problem goes next.

Then move into the machine and check the Passenger log.

```
$ ssh obs
$ less /var/log/apache2/passenger_log
```

You can also check the uptime to discover how long the system has been running since the last reboot.

```
$ ssh obs
$ uptime
```

### Is build.opensuse.org running but there is a service degradation?

Try to understand the alert received in Slack from Grafana. Is it a Backend Performance issue? Did Passenger reached the maximum amount of instances it can handle? There can be many causes, the alert and panel gives you a clue.
Keep in mind the **dates in Grafana are displayed in UTC**.

*WARNING:* Don't get confused by the alerts on Slack from Grafana about `Datasource Error`. They don't represent issues in build.o.o but on the monitoring side. (Influxdb / Grafana).

Grafana led you to the cause, now it's time to use the [Poor Men Analitics](https://github.com/openSUSE/open-build-service/wiki/build.opensuse.org#poor-mans-analytics-with-awk) to find the requests performed on the application right before the issue. With them try to answer these questions:

- Are there many requests coming from the same user or host in a short period of time?
- Are there many request to the same controller?
- Are there requests that took too long? Check the duration value in the log entry.

### The users complained that they cannot do their work? Are there errors on Errbit?

The errors on Errbit can lead you to specific bugs. Follow the backtrace on Errbit to understand what's wrong.

Double-check what changes where included in the latest deployment. GitHub gives you the last commit SHA included on each deployment: https://github.com/openSUSE/open-build-service/deployments

## Common Issues, Actions and Possible Solutions

### Service disruption for gems versions conflict

*PROBLEM:*

Build.o.o is on Maintenance Mode due to incompatibility between Ruby gems versions (Gemfile VS system).
Passenger first loads system Ruby gems (e.g., webrick). Then OBS attempts to load a different version of the same gem
from its bundle. However, as Ruby prohibits loading two versions in one process, it causes an application startup failure.

*POSSIBLE SOLUTION:*

- revert to the previous version and pin the version in Gemfile
- update the gem version in the system i.e. `zypper in ruby3.4-rubygem-webrick-1.9.2`

### Backend performance issue

*PROBLEM:*

There are alerts on Slack from Grafana about `Backend performance`. Due to heavy requests, DoS or similar.

*ACTIONS:*

Use the [Poor Men Analitics](https://github.com/openSUSE/open-build-service/wiki/build.opensuse.org#poor-mans-analytics-with-awk) to study the requests.

The production logs files contain both frontend and backend log entries. You can find them on api/log/production.log (the current one) or compressed like api/log/production.log-20251128.xz.

*POSSIBLE SOLUTION:*

- Talk to buildops to block IPs
- Talk to other OBS users in case they have some heavy automated task.

### Sphinx is not running

*PROBLEM:*

Sphinx has been killed.

*ACTIONS:*

You can see the Sphinx log entries for the last 24 hours with:

```
journalctl -u obs-sphinx.service --since "1 day ago"
```

The entry will look like

```
obs-sphinx.service: Killing process 10720 (n/a) with signal SIGKILL
```

*POSSIBLE SOLUTION:*

```
systemctl restart obs-sphinx.service
```

### Passenger instances

*PROBLEM:*

Too many Passenger instances

*ACTIONS:*

- `passenger-status --show server|grep path` as to be executed live while happening, not on logs
- `passenger-status -v --show=xml`
- `rcapache restart` on api helped to get it all back working
- `systemctl reload apache2` kills connections
- `passenger-status -v --show=xml` returns a detailed snapshot of the current state of all application processes managed by Passenger on the server, formatted as XML.
- We have tried out modifying Passenger configuration variables in /etc/apache2/vhosts.d/api.conf following this [reference](https://www.phusionpassenger.com/library/config/apache/reference/). The changes on the configuration inside /etc/apache2 is tracked by git. Go into the directory and type `git log` to learn what have changed. The following list contains the variables we have customized, the default value and the current value.

- `PassengerMaxPoolSize`. Default: 6. Currencly: 200. It might help to not overload the backend. It's a core configuration value it is read only on starting the app. Also tested 70 and 180.
- `PassengerMaxRequestQueueSize`. Default: 100. Currently: 300. Is the parameter that should change the value of `wait_list_size`.
- `PassengerMinInstances`. Default: 1. Currently: 30.
- `PassengerShowVersionInHeader`. Default: on. Currently: off.
- `PassengerPreStart`. Currently: http://api.opensuse.org.
- `PassengerMaxPoolSize`. Default: 6. Currently: 200.
- `PassengerMaxRequests`. Default: 0. Currently: 3000. After serving that many requests, the application process will be shut down and Passenger will restart it. Useful if the application is leaking memory.

Example command we can use to find out the values:

```
passenger-status | grep pool
=> Max pool size : 200
```

**NOTE**: restarting is necessary. https://www.phusionpassenger.com/library/admin/apache/restart_app.html#why-restarts-are-necessary

### Bunny::ChannelAlreadyClosed error

*PROBLEM:*

Errbit tracks errors related to Bunny like:

> cannot use a closed channel! Channel id: 1, closed due to a server-reported channel error: PRECONDITION_FAILED - inequivalent arg 'durable' for exchange 'pubsub' in vhost '/': received 'false' but current is 'true'

*ACTIONS:*

```
systemctl restart obs-api-support.target
touch tmp/restart.txt

```

### Monitoring: "No data" or gaps in monitoring

*PROBLEM:*

The monitoring panels in https://obs-measurement.opensuse.org show "No data" or there are gaps in the charts.

*EXPLANATION:*

That means the monitoring tools stopped recording data. Either they crashed or the services were restarted.

*ACTIONS:*

Log into errbit2 using your credentials and look for the docker compose logs

```
docker-compose logs influxdb|grep 2026-05-20T11:15|grep -v "Executing query"|less
```

Look for lines like this one:

```
influxdb_1  | ts=2026-05-20T11:15:31.679717Z lvl=info msg="Signal received, initializing clean shutdown..." log_id=12hLhck0000
```

Also:

```
grep '2026-05-20 11:' /var/log/zypp/history
```

And look for lines from docker, when upgrading it restarts the services and thus, the containers.

```
2026-05-20 11:15:22|command|root@errbit2|'zypper' '--non-interactive' 'patch' '--skip-interactive' '--with-optional'|
...
2026-05-20 11:15:24|install|docker-buildx|0.29.0-150000.247.1|x86_64||SLE-Module-Basesystem-Update|b995103b13f7361b2e8e9b4b67978754550d6f93b1852adcdbdb52285c0ba26e|
# 2026-05-20 11:15:41 docker-28.5.1_ce-150000.247.1.x86_64.rpm installed ok
2026-05-20 11:15:41|install|docker|28.5.1_ce-150000.247.1|x86_64||SLE-Module-Basesystem-Update|b56ef55acbffa62ba4fa63747cf399751b8d8e5316d115bfbdd4cfd43d88ad3b|
```
