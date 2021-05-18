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

1. post 'trigger/workflow'
1. TriggerWorkflowController
   - Extract event, SCM, and payload from the incomming request.






    SCM sends a webhook to OBS with a Token::Workflow
    OBS reads the webhook payload
    OBS downloads the configuration file stored on SCM (be aware of potential issues, like what if the file is 512MB ??)
    OBS processes the configuration file (keep security in mind, what if the configuration file was changed in a fork? Is this even allowed?)
    OBS runs the workflow(s) based on the token user's permissions (so trying to do something which isn't allowed for the token's user will fail)
    An Event::Subscription is created for the token (storing the token ID in the event_subscriptions.token_id column) and in that Event::Subscription, we store the required information to be able to report back to the SCM (repository owner, etc... see below in Reporting Back to SCM)

