Information about the reoccurring jobs we run

| Job                              | queue              | triggered by            | schedule frequency |
|:---                              |:---:               |:---:                    | :---:              |
| CleanupEvents                    | default            | clockworkd              | once per day       |
| CleanupNotifications             | default            | clockworkd              | every hour         |
| ConfigurationWriteToBackendJob   | default            | `Configuration`         | after_save         |
| ConsistencyCheckJob              | default            | clockworkd              | once per week      |
| EventNotifyBackendJob            | default            | clockworkd              | every 30 seconds   |
| IssueTrackerFetchIssuesJob       | issuetracking      | `Issue`                 | after_create       |
| IssueTrackerUpdateIssuesJob      | issuetracking      | clockword               | every hour         |
| IssueTrackerWriteToBackendJob    | default            | `IssueTracker`          | after_save         |
| [UpdatePackageMetaJob](../The-BackendPackage-Cache)             | default            | `IssueTracker`            | after_save         |
| [PackageUpdateIfDirtyJob](../The-BackendPackage-Cache)          | default            | `Package.sources_changed` | manually |
| ProjectCreateAutoCleanupRequests | default            | clockword               | once per day       |
| ProjectLogRotateJob              | project_log_rotate | clockword               | every 10 minutes |
| [SendEventEmailsJob](../Email-Notifications)               | mailers            | clockword               | every 30 seconds |
| StatusHistoryRescalerJob         | quick              | clockword               | every 49 minutes |
| [UpdateBackendInfosJob](../The-BackendPackage-Cache)               | default            | `Event::Package` classes  | after_create |
| [UpdatePackagesIfDirtyJob](../The-BackendPackage-Cache)         | default(prio:10)   | clockworkd              | once per day |
| UpdateReleasedBinaries           | releasetracking    | `Event::Packtrack`        | after_create |
| FullTextIndexJob          | quick    | clockwork        | every hour |