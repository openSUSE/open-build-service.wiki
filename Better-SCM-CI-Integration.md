**NOTE**: For now we only support local packages (without multibuild).

## Overview:
- Models
   - Token
   - Token::Workflow
   - Token::Rebuild
   - Token::Service
   - Token::Release
   - EventSubscription
   - Event::Base
   - Workflow
   - Workflow::Step::BranchPackageStep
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

## Workflows inside the App

### Workflow triggering
1. SCM triggers a webhook pointing to our `trigger/workflow` endpoint (someone opened a PR or pushed to branch).
1. Inside `TriggerWorkflowController`:
   - We extract the event, SCM, and payload from the incoming request.
   - Calls `Token::Workflow` model and passes the extracted data from the request.
1. `Token::Workflow`
   - Extract data from the webhook payload using the `TriggerControllerService::ScmExtractor`.
   - Download the `obs/workflows.yml` file using the `Workflows::YAMLDownloader`.
   - Call the `Workflows::YAMLToWorkflowsService` which returns a collection of `Workflow` objects for each workflow defined in the configuration file.
   - From each `Workflow` object we get the corresponding steps (`Workflow::Step::BranchPackageStep` for now) and execute them.
   - An `Event::Subscription` is created for the token (storing the token ID in the `event_subscriptions.token_id` column) and in that `Event::Subscription`, we store the required information to be able to report back to the SCM (repository owner, etc... see below in Reporting Back to SCM).
   - Report back to SCM the "pending" state using `SCMStatusReporter` service.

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

### Filters in Workflows

_:warning: This is not implemented yet. We are still planning this feature. :warning:_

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
    pull_requests:
      only:
        - release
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

Matching branches based on their names. Basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

_Example to run workflow only for the branch `master`, all branches starting with `staging` and all branches ending with `final`:_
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

_Example to run workflow for all branches, except `master`, those starting with `staging` and those ending with `final`:_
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

#### Pull Requests Filter

Matching pull/merge requests based on the name of the target branch, in which changes will be merged. Basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

_Example to run workflow only for pull/merge requests targeting the branch `release`, those targeting branches starting with `docu` and those targeting branches ending with `wip`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    pull_requests:
      only:
        - release
        - ^docu
        - wip$
```

_Example to run workflow for all pull/merge requests, except those targeting the branch `release`, those targeting branches starting with `docu` and those targeting branches ending with `wip`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
  filters:
    pull_requests:
      ignore:
        - release
        - ^docu
        - wip$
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

Matching architectures based on their names. Basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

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

Matching repositories based on their names. Basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

_Example to run workflow only for repository `openSUSE_Tumbleweed` and repositories starting with `CentOS`:_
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
        - ^CentOS
```

_Example to run workflow for all repositories, except `openSUSE_Tumbleweed` and those ending with `beta`:_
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
        - beta$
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