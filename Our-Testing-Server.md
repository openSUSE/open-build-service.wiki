We have a test/staging server that continuously deploys: https://build-test.opensuse.org

Every time code is merged on `master` in the open-build-service git repository, rpm packages are built in https://build-test.opensuse.org/project/show/OBS:Server:Unstable on the test instance. Every time packages finished building and are published there is a publisher hook called that runs the script `/usr/local/sbin/update_root.sh` which does the deployment.

## Stop the automatic deployment

In case you don't want the continuous deployment to mess with your testing you can disable it with

`echo "Henne is testing something..." > /tmp/stop_deploy.txt`

and enable it again by removing the file

`rm /tmp/stop_deploy.txt`

## Deploy a PR instead

To deploy the PR with the number 12345

1. Wait until our OBS workflow has finished building packages in [home:bs-team:openSUSE:open-build-service:PR-12345](https://build.opensuse.org/project/show/home:bs-team:openSUSE:open-build-service:PR-12345)
2. Deploy the PR with the number 12345 `/usr/local/sbin/update_root.sh -p 12345` 
3. test what you want to test
4. Once you are done, remove the PR with the number 12345 by running `/usr/local/sbin/update_root.sh -d 12345`

## Publisher hook

This is defined in `/usr/lib/obs/server/BSConfig.pm` with the following code:

```perl
our $publishedhook = {
  'OBS:Server:Unstable/15.4' => '/usr/local/sbin/run_update.sh',
};
```

which then runs `/usr/local/sbin/update_root.sh -u` with sudo

Publisher logs are at

`/srv/obs/log/publisher.log`

and

`journalctl -u obspublisher`

## Troubleshooting

After experimenting with different gem versions, like rack ones, in build-test.o.o you might end up with a mismatch between the versions between bundler and the system. Specially if you ran `zypper up rubygem-passenger` and the rack dependency was installed in the highest version.

The application will set maintenance mode and Passenger log will show something like this:

```
Could not spawn process for application /srv/www/obs/api: The application encountered the following error: You have already activated rack 3.2.6, but your Gemfile requires rack 2.2.23. Prepending `bundle exec` to your command may solve this. (Gem::LoadError)
```
These are the steps you need to follow:

- Removing the changes related to a [specific PR](https://github.com/openSUSE/open-build-service/wiki/Our-Testing-Server/_edit#deploy-a-pr-instead)
- Set the right vendor again
```
sudo zypper lr # OBS:Server:Unstable or OSU will be in the list
sudo zypper in --from OBS:Server:Unstable --oldpackage ruby3.4-rubygem-rack ruby3.4-rubygem-rackup
sudo systemctl restart apache2
```

If this is not enough

- Check if there is more than one version of the same gem installed in the system:

```
zypper se -s ruby3.4-rubygem-rack
```
- Remove the highest version, which will be the one chosen by the system by default:

```
sudo zypper rm "ruby3.4-rubygem-rack==3.2.6"
sudo zypper rm "ruby3.4-rubygem-rackup==3.2.6"
```