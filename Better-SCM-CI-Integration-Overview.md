- [Workflows inside the App](#workflows-inside-the-app)
  * [Workflow triggering](#workflow-triggering)
  * [Reporting back final build results](#reporting-back-final-build-results)
- [Workflows Runs](#workflow-runs)
- [Workflows](https://github.com/openSUSE/open-build-service/wiki/Better-SCM-CI-Integration-Workflows)
- [Testing](https://github.com/openSUSE/open-build-service/wiki/Better-SCM-CI-Integration-Testing)
- [Monitoring](https://github.com/openSUSE/open-build-service/wiki/Better-SCM-CI-Integration-Monitoring)

**NOTE**: For now we only support local packages.

SCM CI Integration helps you to collaborate between OBS and the source code management (SCM) systems like GitHub or GitLab. It helps to handle your package sources with those systems. This section describes the integration between SCMs and OBS.

## Workflows inside the App

### Workflow triggering
1. SCM triggers a webhook pointing to our `trigger/workflow` endpoint (someone opened or updated a PR).
1. Inside `TriggerWorkflowController`:
   - We extract the event, SCM, and payload from the incoming request.
   - Calls `Token::Workflow` model and passes the extracted data from the request.
1. `Token::Workflow`
   - Extract data from the webhook payload using the `TriggerControllerService::ScmExtractor`.
   - Download the `.obs/workflows.yml` file from the target branch, not from the Pull request, using the `Workflows::YAMLDownloader`.
   - Call the `Workflows::YAMLToWorkflowsService` which returns a collection of `Workflow` objects for each workflow defined in the configuration file.
   - From each `Workflow` object we get the corresponding steps (`Workflow::Step::BranchPackageStep`, `Workflow::Step::LinkPackageStep` and `Workflow::Step::ConfigureRepositoriesStep` for now) and execute them.
   - An `Event::Subscription` is created for the token (storing the token ID in the `event_subscriptions.token_id` column) and in that `Event::Subscription`, we store the required information to be able to report back to the SCM (repository owner, etc... see below in Reporting Back to SCM).
   - Report back to SCM the "pending" state using `SCMStatusReporter` service.

**NOTE:** To make the service run on a linked package (`link_package` step) we had to make it a "project service" by adding a package named `_project` into the target project. The package contains a `_service` file with a correct definition of a service. 

### Reporting back final build results

1. Whenever a build finishes in the Backend, a new `Event::BuildFail` or `Event::BuildSuccess` is created and a new `ReportToScmJob` is queued in `scm` queue.
Follow [this link](https://github.com/openSUSE/open-build-service/wiki/Events) for a better understanding of the Events system.
   - `ReportToScmJob` inherits from `CreateJob`. 
   - `CreateJob` is only for jobs dealing with events, since its `perform` method expects an `event_id`. 
   - For the jobs to be created, event classes like `Event::BuildFail` and `Event::BuildSuccess` need to have the following code: `create_jobs :report_to_scm_job`. This will then be picked up in the `after_create :perform_create_jobs` callback in the `Event::Base` model. 
   - If the provided symbol in the `create_jobs` method is a valid job inheriting from `CreateJob`, then the corresponding job will be queued. 
   - The `scm` queue service is defined in `systemd/obs-delayedjob-queue-scm.service`
1. The `ReportToScmJob` calls `SCMStatusReporter` service and sets the status on the corresponding commit.
   - We pass the `event_id` to the `ReportToScmJob`. Using the `event_id` we are fetching the event object, we search for the event subscriptions that match the given event object (`eventtype` and package), loop over them and call `SCMStatusReporter` for each one.

### Workflow Runs

Whenever a workflow token is triggered by an incoming webhook, a workflow run is created to track what is happening, thus helping users understand how their workflow behaves. In addition to the headers and payload of the incoming webhook, workflow runs store the response we send back to the SCM and to which URL it is sent. Finally, the status is saved, so users know if the workflow run succeeded or potentially failed due to an error.
