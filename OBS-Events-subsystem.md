This is an explanation of the current *Events* sub-system in the OBS.

In the frontend there are many sub-classes of `Event` like `Event::CommentForProject` or `Event::RequestStatechange`. Event classes basically implement:

* the `payload` which is basically a serialized set of attributes that you can query
* the `subscribers` which are the `User` receiving this event (users, groups, roles or all)

All of these different `Event` can be created in two ways: 

* the frontend saves an instance of `Event` to the database
* the frontend queries the backend (via its API e.g. /lastnotifications) and saves instances of `Event` to the database (happens every 17 seconds by a clockwork job)

Then there are a couple of things that happen for Events after they are saved to the database.

* Emails get sent for all `Event`s that have subscribers through the `SendEventEmails` delayed job. This is for `User` notifications via email.
* `Notification::RssFeedItem` get created through the `SendEventEmails` delayed job. This is for `User` notifications via RSS.
* The OBS backend gets notified (via it's API e.g. /notify_plugins) through the ``Event::NotifyBackends`` delayed job. The backend currently has some notification plugins for rabbitmq and hermes that need to be fed.
* `ProjectLogEntry`s get created for all `Event::Package` and `Event::Project` `Event`s through the `ProjectLogRotate` delayed job that is triggered by clockwork every 10 minutes. They are used to assemble an [RSS feed](https://build.opensuse.org/project/latest_commits/home:hennevogel) per project. 
* `Event`s where all the things above are done, get destroyed by the `CleanupEvents` delayed job.

## Jobs

| Job                              | queue              | triggered by            | schedule frequency |
|:---                              |:---:               |:---:                    | :---:              |
| CleanupEvents                    | default            | clockworkd              | once per day       |
| CleanupNotifications             | default            | clockworkd              |every hour          |
| ConfigurationWriteToBackendJob   | default            | Configuration           | after_save         |
| ConsistencyCheckJob              | default            | clockworkd              | once per week      |
| EventNotifyBackendJob            | default            | clockworkd              | every 30 seconds   |
| IssueTrackerFetchIssuesJob       | issuetracking      | Issue                   | after_create       |
| IssueTrackerUpdateIssuesJob      | issuetracking      | clockword               | every hour         |
| IssueTrackerWriteToBackendJob    | default            | IssueTracker            | after_save         |
| [[UpdatePackageMetaJob|The-BackendPackage-Cache]]             | default            | IssueTracker            | after_save         |
| [[PackageUpdateIfDirtyJob|The-BackendPackage-Cache]]          | default            | Package.sources_changed | manually |
| ProjectCreateAutoCleanupRequests | default            | clockword               | once per day       |
| ProjectLogRotateJob              | project_log_rotate | clockword               | every 10 minutes |
| SendEventEmailsJob               | mailers            | clockword               | every 30 seconds |
| StatusHistoryRescalerJob         | quick              | clockword               | every 49 minutes |
| [[UpdateBackendInfosJob|The-BackendPackage-Cache]]               | default            | Event::Package classes  | after_create |
| [[UpdatePackagesIfDirtyJob|The-BackendPackage-Cache]]         | default(prio:10)   | clockworkd              | once per day |
| UpdateReleasedBinaries           | releasetracking    | Event::Packtrack        | after_create |

In July 2017 we have conducted an [[architecture review|Event-Subsystem-Architecture-Review]] for all of this. 