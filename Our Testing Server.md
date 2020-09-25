## Automatic upgrade of the OBS packages

Our testing server automatically picks up new versions of OBS.

There is a script running periodically on `/usr/local/sbin/run_update.sh` that automatically pulls the packages from the reference server and installs it.