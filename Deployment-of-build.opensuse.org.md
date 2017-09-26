## Announcing deployments
If you are going to deploy please tell your team mates about it so they know what's going on and have the chance to say something about it. At least 15 minutes before you deploy inform the [opensuse-buildservice-dev@opensuse.org](mailto:opensuse-buildservice-dev@opensuse.org) (FIXME: this list doesn't exist yet). When the deployment is done, tell the list again.

## Disabling OBS integration in GitHub

OBS packages are build whenever a PR get's merged to master. This might delay publishing of built packages.

To prevent this, disable the OBS integration in GitHub:

1. Go to settings of the OBS GitHub project

2. Select the 'Integration & services' tab and click on 'Edit' in the OBS column

3. Uncheck the 'Activate' checkbox and 'Update services'

4. Once the deployment is done activate the checkbox again ;-)

## Merging Pull Requests With Migrations

Pull Requests which introduce migrations (which are expected to raise a downtime) are required to get merged on Wednesday morning (Those pull requests are labeled as `Merge on Wednesday`) to make sure the migrations can be run in the maintenance window.

The creator of the pull request is responsible to merge those changes.

## Running the deployment

1. Check get the commit id of the currently deployed code
   ```
     osc api /about
   ```

2. Get the commit id of the currently available (published) packages

   NOTE: If new packages don't get published due to running builds, you might want to disable the GitHub / OBS integration.

3. Inspect the code (diff) migrations and other changes that require attention

4. Verify that newly built packages are available on the OBS instance by checking the versions:
   ```
     zypper se --details obs-api
   ```

### When there is no migration

1. Check that all Pull Requests with label 'monkey-patched'. These are changes that already got applied to OBS. Either merge them and wait for new packages or manually apply the changes after deployment.

2. Update the packages
   ```
     zypper up obs-api obs-common obs-factory-engine
   ```

3. Check the state of OBS. Especially the areas that have been touched by code you just deployed.

   If you notice that the CSS is broken, verify that there are no additional files in api/public/assets/
   that don't belong to our packages. Especially the sprockets manifest (.sprockets-manifest-*) should
   be unique.

   To find out which manifest file belongs to our packages run
   ```
     rpm -qf api/public/assets/.sprockets-manifest*
   ```

4. Apply monkey patches if there are any and modify the Monkey Patch section of /etc/motd accordingly.

### When there are migrations

1. Check if the migrations require a server downtime. If not, continue with the 'no migration' checklist.

2. Wait for our maintenance window

     Thursday, 8am to 10am CET / CEST

3. Check that all Pull Requests with label 'monkey-patched'. These are changes that already got applied to OBS. Either merge them and wait for new packages or manually apply the changes after deployment.

4. Put apache into maintenance mode in `/etc/sysconfig/apache2`
   ```
     APACHE_SERVER_FLAGS="STATUS MAINTENANCE"
   ```

5. Restart apache
   ```
     rcapache2 restart
   ```

6. Update the packages
   ```
     zypper up obs-api obs-common obs-factory-engine
   ```

7. Migrate the database
   ```
     run_in_api rails.ruby2.4 db:migrate
   ```

8. Put apache out of maintenance mode in `/etc/sysconfig/apache2`
   ```
     APACHE_SERVER_FLAGS="STATUS"
   ```

9. Restart apache and delayed jobs
   ```
     rcapache2 restart
   ```

10. Start the search daemon again (it was stopped by the obs-api package Issue#3338)
    ```
      run_in_api rake ts:start
    ```

11. Check the state of OBS. Especially the areas that have been touched by code you just deployed.

   If you notice that the CSS is broken, verify that there are no additional files in api/public/assets/
   that don't belong to our packages. Especially the sprockets manifest (.sprockets-manifest-*) should
   be unique.

   To find out which manifest file belongs to our packages run
   ```
     rpm -qf api/public/assets/.sprockets-manifest*
   ```

12. Apply monkey patches if there are any and modify the Monkey Patch section of /etc/motd accordingly.