Document *all* the architectural/interface/workflow decisions we have taken the last 4 weeks. 

- architecture
  - The proposed association between Event::Base and Package has to take into account the [project/package links in OBS](https://github.com/openSUSE/open-build-service/wiki/Links)
- interfaces
  - one or many controllers?
- workflows inside the app

### Brainstorm:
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

# Workflows inside the App

1. A webhook is triggered (opening a PR or pushing to a branch)
1. A post to 'trigger/workflow' happens 
1. TriggerWorkflowController
   - Extract event, SCM, and payload from the incoming request.
   - calls `Token::Workflow` model and passes the extracted data from the request
1. `Token::Workflow`
   - Extract data from the webhook payload using the `TriggerControllerService::ScmExtractor`
   - Download the `obs/workflows.yml` file using the `Workflows::YAMLDownloader`
   - Call the `Workflows::YAMLToWorkflowsService` which returns a collection of `Workflow` objects for each workflow defined in the configuration file
   - From each `Workflow` object we get the corresponding steps (`Workflow::Step::BranchPackageStep` for now) and execute them
   - An Event::Subscription is created for the token (storing the token ID in the event_subscriptions.token_id column) and in that Event::Subscription, we store the required information to be able to report back to the SCM (repository owner, etc... see below in Reporting Back to SCM)
   - Report back to SCM the "pending" state using `SCMStatusReporter` service

1. Whenever a build finishes in the Backend, a new `Event::BuildFail` or `Event::BuildSuccess` is created and a new `ReportToScmJob` is queued in `scm` queue.
Follow [this link](https://github.com/openSUSE/open-build-service/wiki/Events) for a better understanding of the Events system.
   - `ReportToScmJob` inherits from `CreateJob`.`CreateJob` is only for jobs dealing with events, since its `perform` method expects an `event_id`. For the jobs to be created, event classes like `Event::BuildFail` and `Event::BuildSuccess` need to have the following code: `create_jobs :report_to_scm_job`. This will then be picked up in the `after_create :perform_create_jobs` callback in the `Event::Base` model. If the provided symbol in the `create_jobs` method is a valid job inheriting from `CreateJob`, then the corresponding job will be queued. 
   - The `scm` queue service is defined in `systemd/obs-delayedjob-queue-scm.service`
1. The `ReportToScmJob` calls `SCMStatusReporter` service and sets the status on the corresponding commit.
  - We pass the `event_id` to the `ReportToScmJob`. Using the `event_id` we are fetching the event object. We search for the event subscriptions that match the given event object (`eventtype` and package).


