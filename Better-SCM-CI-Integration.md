- [Overview](#overview-)
- [Workflows inside the App](#workflows-inside-the-app)
  * [Workflow triggering](#workflow-triggering)
  * [Reporting back final build results](#reporting-back-final-build-results)
  * [Workflow Steps](#workflow-steps)
    + [Branch a Package](#branch-a-package)
    + [Configure Repositories/Architectures for a Project](#configure-repositoriesarchitectures-for-a-project)
    + [Link a Package to a Project](#link-a-package-to-a-project)
    + [Rebuild a Package](#rebuild-a-package)
  * [Filters in Workflows](#filters-in-workflows)
    + [Event Filter](#event-filter)
    + [Branches Filter](#branches-filter)
    + [Tags Filter](#tags-filter)
    + [Architectures Filter](#architectures-filter)
    + [Repositories Filter](#repositories-filter)
    + [Packages Filter](#packages-filter)
- [Testing In Development Environment](#testing-in-development-environment)

**NOTE**: For now we only support local packages (without multibuild).

## Overview
- Models
   - Token
   - Token::Workflow
   - Token::Rebuild
   - Token::Service
   - Token::Release
   - EventSubscription
   - Event::Base
   - Workflow
   - Workflow::Step
   - Workflow::Step::BranchPackageStep
   - Workflow::Step::ConfigureRepositories
   - Workflow::Step::LinkPackageStep
- Controllers
   - TriggerController
   - TriggerWorkflowController
   - Person::TokenController
- Services
   - TriggerControllerService::TokenExtractor
   - TriggerControllerService::ScmExtractor
   - Workflows::YAMLDownloader
   - Workflows::YAMLToWorkflowsService
   - SCMStatusReporter
- Jobs
   - ReportToScmJob
- Migrations
   - AddTokenIdToEventSubscriptions
   - AddScmTokenToTokens
   - AddPayloadToEventSubscriptions
   - AddPackageToEventsAndEventSubscriptions
- Dist
   - systemd/obs-delayedjob-queue-scm.service (new scm queue for delayed jobs)
- Policies
   - Token::WorkflowPolicy
   - Token::RebuildPolicy
   - Token::ReleasePolicy
   - Token::ServicePolicy
- Documentation
   - API controllers (old and new API documentation)
   - Blog (user documentation)
- Backend
   - Backend::Api::Sources::Package.rebuild
   - Backend::Api::Sources::Package.trigger_service

- Interfaces
   - Endpoints
      - post 'trigger/rebuild' - TriggerController
      - post 'trigger/release' - TriggerController
      - post 'trigger/runservice' - TriggerController
      - post 'trigger/webhook' - TriggerController
      - post 'trigger/workflow' - TriggerWorkflowController
   - Web UI: _Your Profile_ > _Manage Your Tokens_

## Workflows inside the App

### Workflow triggering
1. SCM triggers a webhook pointing to our `trigger/workflow` endpoint (someone opened or updated a PR).
1. Inside `TriggerWorkflowController`:
   - We extract the event, SCM, and payload from the incoming request.
   - Calls `Token::Workflow` model and passes the extracted data from the request.
1. `Token::Workflow`
   - Extract data from the webhook payload using the `TriggerControllerService::ScmExtractor`.
   - Download the `obs/workflows.yml` file from the target branch, not from the Pull request, using the `Workflows::YAMLDownloader`.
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

### Workflow Steps

#### Branch a Package

Providing the source project `OBS:Server:Unstable` and the source package `obs-server` will branch the package `OBS:Server:Unstable/obs-server` to `home:$MY_OBS_USER:OBS:Server:Unstable:PR-$MY_PR_NUMBER/obs-server`.

```yaml
workflow:
  steps:
    - branch_package:
        source_project: OBS:Server:Unstable
        source_package: obs-server
```

#### Link a Package to a Project

_Equivalent of `osc linkpac`_

Providing the source project `home:Admin` and the source package `ctris` will link the package `home:$MY_OBS_USER:home:Admin:PR-$MY_PR_NUMBER/ctris` to `home:Admin/ctris`.

```yaml
workflow:
  steps:
    - link_package:
        source_project: home:Admin
        source_package: ctris
```

#### Configure Repositories/Architectures for a Project

Providing the project `home:Admin` and multiple repositories with each repository having a name, a target project, a target repository and their architectures will configure the project with the provided repositories and architectures.

Please note that the provided project has to be a project which was a source project from a previous step like `link_package` or `branch_package`. From that source project is the destination project created with the name `home:$MY_OBS_USER:$SOURCE_PROJECT_NAME:PR-$MY_PR_NUMBER/$PACKAGE_NAME`.

```yaml
workflow:
  steps:
    - configure_repositories:
        source_project: home:Admin
        repositories:
          - name: openSUSE_Tumbleweed
            target_project: openSUSE:Factory
            target_repository: snapshot
            architectures:
              - x86_64
              - i586
          - name: openSUSE_Leap_15.2
            target_project: openSUSE:Leap:15.2
            target_repository: standard
            architectures:
              - x86_64
```

#### Rebuild a Package

_:warning: This step isn't implemented. :warning:_

Providing the source project `home:Admin` and the source package `ctris` will rebuild the package `home:Admin/ctris`.

This is possible only if the user of the token running the workflow has permissions to rebuild the package.

```yaml
workflow:
  steps:
    - rebuild_package:
        source_project: home:Admin
        source_package: ctris
```

### Filters in Workflows

_:warning: This is not fully implemented yet. Only architectures and repositories filters are implemented. :warning:_

We want to restrict workflows to run:
- only for **or** ignore certain branches/PRs/tags
- only for **or** ignore certain architectures/repositories/packages
- whenever someone pushed **or** created a branch/PR/tag

We name these restrictions `filters` and they are defined in `.obs/workflows.yml`. Please refer to the subsections for details on each filter.

Here's an example with all filters:
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    event: pull_request
    branches:
      only:
        - master
        - staging$
    tags:
      only:
        - ^staging
    architectures:
      ignore:
        - s390x
        - ia64
    repositories:
      only:
        - openSUSE_Tumbleweed
    packages:
      only:
        - ^obs-server
```

#### Event Filter

Run this workflow only for a specific GitHub/GitLab event.

For GitHub events, see https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads.

For GitLab events, see https://docs.gitlab.com/ce/user/project/integrations/webhooks.html#events.

_Example to run workflow only for the `pull_request` GitHub event:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    event: pull_request
```

#### Branches Filter

Matching target branches based on their names. A basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

_Example to run workflow only for the target branch `master`, all target branches starting with `staging` and all target branches ending with `final`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    branches:
      only:
        - master
        - ^staging
        - final$
```

_Example to run workflow for all target branches, except `master`, those starting with `staging` and those ending with `final`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    branches:
      ignore:
        - master
        - ^staging
        - final$
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.

#### Tags Filter

Matching tags based on their names. Basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

_Example to run workflow only for all tags starting with `beta` and those ending with `wip`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    tags:
      only:
        - ^beta
        - wip$
```

_Example to run workflow for all tags, except those starting with `beta` and those ending with `final`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    tags:
      ignore:
        - ^beta
        - final$
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.

#### Architectures Filter

Matching architectures based on their names.

_Example to run workflow only for architectures `s390x` and `x86_64`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    architectures:
      only:
        - s390x
        - x86_64
```

_Example to run workflow for all architectures, except `s390x` and `x86_64`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    architectures:
      ignore:
        - s390x
        - x86_64
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.

#### Repositories Filter

Matching repositories based on their names.

_Example to run workflow only for repositories `openSUSE_Tumbleweed` `CentOS_8`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    repositories:
      only:
        - openSUSE_Tumbleweed
        - CentOS_8
```

_Example to run workflow for all repositories, except `openSUSE_Tumbleweed`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    repositories:
      ignore:
        - openSUSE_Tumbleweed
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.

#### Packages Filter

Matching packages based on their names. Basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

_Example to run workflow only for package `obs-server` and packages starting with `ruby`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    packages:
      only:
        - obs-server
        - ^ruby
```

_Example to run workflow for all packages, except those starting with `alpha` and those ending with `beta`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    packages:
      ignore:
        - ^alpha
        - beta$
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.

## Testing In Development Environment

Most of the functionality can be tested by faking the payload sent by an SCM event. You can simply run a `curl` command against a local endpoint.

1. [Create a personal access token on GitHub](https://github.com/settings/tokens/new) with the `public_repo` scope.
2. [Create a workflow token on OBS](http://localhost:3000/my/tokens/new) with the `scm_token` containing the token created on GitHub.
3. Replicate the project/package/repositories/architectures we have setup in our [OBS workflow](https://github.com/openSUSE/open-build-service/blob/master/.obs/workflows.yml).  
4. Take the payload of a recent delivery from one of the [OBS webhooks](https://github.com/openSUSE/open-build-service/settings/hooks/) and save it in a file like `payload.json`.
5. In `src/api/app/services/trigger_controller_service/token_extractor.rb`, change the `valid_signature?` method to return `true`. This is to circumvent the authentication, unless you want to test that.
6. Send a POST request with `curl`. Change the ALL CAPS to the according values. See the example below:

```
curl -X POST 'http://localhost:3000/trigger/workflow?id=YOUR_WORKFLOW_TOKEN_ID' --data @payload.json --header 'X-GitHub-Event: SCM_EVENT_YOU_WANT' --header 'Content-Type: application/json' --header 'X-Hub-Signature-256: sha256=something'
```

### With ngrok

In case it is extremely needed to connect your local application with a real SCM, use `ngrok` as we describe here:

_**Warning:** always log out your VPN before starting using ngrok._

- Create an account in https://ngrok.com and follow [the instructions](https://ngrok.com/docs), which are basically:
  - Download ngrok.zip and unzip it
  - Add the `authtoken` with `./ngrok authtoken <authtoken>`
- Run `ngrok http 3000` to set the tunnel.
- A UI will be displayed in your terminal with the public URL of your tunnel, copy it.
- Add the host of the public URL to `config/environments/development.rb`. Example:
  `config.hosts << "2406-79-153-113-247.ngrok.io"`
- Restart the local server.
- Both `localhost:3000` and the public URL should be accessible from your browser.
- Follow [this guide](https://openbuildservice.org/2021/05/31/scm-integration/) to integrate your locally-running application with GitHub, keeping this in mind:
  - Create the OBS workflow token locally
  - The "Payload URL" field in GitHub webhook should look like: `https://2406-79-153-113-247.ngrok.io/trigger/workflow?id=0`
- Open a new PR towards the GitHub repository where you configured the webhook, so you will see that the new subproject has been created in the application running locally.