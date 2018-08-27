# OBS Search

## Troubleshooting

### No results for search

Sometimes, we search in OBS for a package/project name and we don't obtain any results, but we know the package/project exist (we know the direct link to it).

Both projects and packages are indexed for searchs. There is a rake task that creates the indexes periodically. 
However, sometimes the task doesn't run. To check this and re-run,please follow the steps:

* Go to production server via SSH.
* Run `rake ts:index`
* You might have the following output

`WARNING: The following indexing guard files exist:  /srv/www/obs/api/sb/sphink/production/ts---all.tmp
These files indicate indexing is already happening. If that is not the case, these files should be deleted to ensure all indices can be processed`

* As we can read in the output, the task is not going to run again if the guard file is there. Maybe the process didn't finish the last time it run or there was a deployment at the same time and it got stuck.
* Then check if that guard file is too old.
`ls -lah /srv/www/obs/api/sb/sphink/production/ts---all.tmp`
* If the file is new (less than a few hours), please wait, maybe the `ts:index` task is running now. **Stop reading here** and check again in a few hours or tomorrow.
* If the file is old, remove it.
* Run `rake ts:index` again. It will take a few minutes.
* Check in OBS WebUI if search works now.





