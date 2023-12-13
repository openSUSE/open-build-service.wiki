Content moderation feature aims to help the Admins with moderating the content in OBS. It does that by introducing a workflow that allows user to create reports and introducing moderators that help the admins in making decisions.

![Workflow Diagram](https://github.com/openSUSE/open-build-service/assets/114928900/5ad700e0-7215-49e6-93c7-347175739ad7)

## Workflow elements

### [Report](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/model/report.rb)
Represents a user's report of the content.
Contains the following information:
* Reporter
* Reportable (the reported object)
* Reason
* Category
* Decision if it exists

It triggers notification for the Moderators if they exist, otherwise Admins

### [Decision](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/model/decision.rb)
Represents moderation decision taken by the Moderators, favour or cleared kinds.
Contains the following information:
* Creator
* Reason
* Kind

It triggers notification for the Creator and the Offender if the kind is favour.

### [Appeal](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/model/appeal.rb)
Represents the Offender's appeal if they need a place to clarify why the decision was wrong.
Contains the following information:
* Creator
* Reason
* Decision

It triggers notification for the Moderators if they exist, otherwise Admins