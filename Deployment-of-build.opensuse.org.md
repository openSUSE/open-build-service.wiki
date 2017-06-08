# Disabling OBS integration in GitHub

OBS packages are build whenever a PR get's merged to master. This might delay publishing of built packages.

To prevent this, disable the OBS integration in GitHub:

1. Go to settings of the OBS GitHub project

2. Select the 'Integration & services' tab and click on 'Edit' in the OBS column

3. Uncheck the 'Activate' checkbox and 'Update services'

4. Once the deployment is done activate the checkbox again;-)


# Running the deployment

NOTE: Some steps of the deployment are only needed when the code you are about to deploy contains database migrations. Such steps are marked as [migration only] and can be skipped otherwise.

1. [migration only] Put apache into maintenance mode in `/etc/sysconfig/apache2`
```
APACHE_SERVER_FLAGS="STATUS MAINTENANCE"
```
2. [migration only] Restart apache
```
rcapache2 restart
```
3. Update the packages
```
zypper up obs-api obs-common obs-factory-engine
```
4. [migration only] Migrate the database
```
run_in_api rails.ruby2.4 db:migrate
```
5. [migration only] Put apache out of maintenance mode in `/etc/sysconfig/apache2`
```
APACHE_SERVER_FLAGS="STATUS"
```
6. [migration only] Restart apache and delayed jobs
```
rcobsapidelayed restart
rcapache2 restart
```
7. Tell errbit that we have deployed
```
run_in_api rake hoptoad:deploy TO=production USER=$YOU
```
8. Check the state of OBS. Especially the areas that have been touched by code you just deployed