* [Workflow triggering](#workflow-triggering)
* [Reporting back final build results](#reporting-back-final-build-results)
* [Workflows](#workflows)
* [Workflow Steps](#workflow-steps)
  + [Branch a Package](#branch-a-package)
  + [Configure Repositories/Architectures for a Project](#configure-repositoriesarchitectures-for-a-project)
  + [Link a Package to a Project](#link-a-package-to-a-project)
  + [Rebuild a Package](#rebuild-a-package)
  + [Set Flags](#set-flags)
  + [Trigger Services](#trigger-services)
* [Filters in Workflows](#filters-in-workflows)
  + [Event Filter](#event-filter)
  + [Branches Filter](#branches-filter)
  + [Architectures Filter](#architectures-filter)
  + [Repositories Filter](#repositories-filter)
* [Workflow Runs](#workflow-runs)

### Workflows
The `.obs/workflows.yml` file can contain multiple workflows with unique names

```yaml
test_build:
  steps:
    - branch_package
        source_project: OBS:Server:Unstable
        source_package: obs-server
        target_project: OBS:Server:Unstable:CI
  filters:
    event: pull_request
rebuild_master:
  steps:
    - rebuild_package
        project: home:Admin
        package: ctris
  filters:
    event: push
    branches:
      only:
        - master
```

### Workflow Steps

#### Branch a Package

Providing the source project `OBS:Server:Unstable`, the source package `obs-server` and the target project `OBS:Server:Unstable:CI` will branch the package `OBS:Server:Unstable/obs-server`:
- to `OBS:Server:Unstable:CI:$MY_SCM_ORG:$MY_SCM_PROJECT:PR-$MY_PR_NUMBER/obs-server` for a pull request webhook event.
- to `OBS:Server:Unstable:CI/obs-server-$MY_COMMIT_SHA_OR_TAG_NAME` for a push webhook event.

Check if the token user is allowed to branch a package in the provided target project.

```yaml
workflow:
  steps:
    - branch_package:
        source_project: OBS:Server:Unstable
        source_package: obs-server
        target_project: OBS:Server:Unstable:CI
```

#### Link a Package to a Project

_Equivalent of `osc linkpac`_

Providing the source project `OBS:Server:Unstable`, the source package `obs-server` and the target project `OBS:Server:Unstable:CI` will link the package `OBS:Server:Unstable/obs-server`:
- to `OBS:Server:Unstable:CI:$MY_SCM_ORG:$MY_SCM_PROJECT:PR-$MY_PR_NUMBER/obs-server` for a pull request webhook event.
- to `OBS:Server:Unstable:CI/obs-server-$MY_COMMIT_SHA_OR_TAG_NAME` for a push webhook event.

Check if the token user is allowed to link a package in this target project.

```yaml
workflow:
  steps:
    - link_package:
        source_project: OBS:Server:Unstable
        source_package: obs-server
        target_project: OBS:Server:Unstable:CI
```

#### Configure Repositories/Architectures for a Project

Providing the project `OBS:Server:Unstable:CI` and multiple repositories with each repository having a name, a target project, a target repository and their architectures will configure the project with the provided repositories and architectures.

Please note that the provided project has to be a project which was a target project from a previous step like `link_package` or `branch_package`. The target project will be:
- `OBS:Server:Unstable:CI:$MY_SCM_ORG:$MY_SCM_PROJECT:PR-$MY_PR_NUMBER` for a pull request webhook event.
- `OBS:Server:Unstable:CI` for a push webhook event.

Check if the token user is allowed to configure repositories/architectures for this project.

```yaml
workflow:
  steps:
    - configure_repositories:
        project: OBS:Server:Unstable:CI
        repositories:
          - name: openSUSE_Tumbleweed
            paths:
              - target_project: openSUSE:Factory
                target_repository: snapshot
              - target_project: openSUSE:Tumbleweed
                target_repository: standard
            architectures:
              - x86_64
              - i586
          - name: openSUSE_Leap_15.2
            paths:
              - target_project: openSUSE:Leap:15.2
                target_repository: standard
            architectures:
              - x86_64
```

#### Rebuild a Package

Providing the project `home:Admin` and the package `ctris` will rebuild the package `home:Admin/ctris`.

This is possible only if the user of the token running the workflow has permissions to rebuild the package.

```yaml
workflow:
  steps:
    - rebuild_package:
        project: home:Admin
        package: ctris
```

#### Set Flags

Providing the type `build`, the status `enable` and the project `home:Admin` will enable **all** builds:
- for the `home:Admin:$MY_SCM_ORG:$MY_SCM_PROJECT:PR-$MY_PR_NUMBER` project when the webhook event is a pull request.
- for the `home:Admin` when the webhook event is a push.

Please note that the provided project has to be a project which was a target project from a previous step like `link_package` or `branch_package`. Same for the package, it has to be branched/linked in a previous step.

The type has to be one of keys from [FlagHelper::TYPES](https://github.com/openSUSE/open-build-service/blob/ca2ac70b6f5668c2248c373f991da73e93a9c8cb/src/api/app/helpers/flag_helper.rb#L6-L15).

The status is either `disable` or `enable`.

Providing multiple flags is supported as noted in the YAML below.

```yaml
workflow:
  steps:
    - set_flags:
        flags:
          - type: build
            status: enable
            project: home:Admin
          - type: publish
            status: disable
            project: home:Admin
```

The package, repository and architecture keys are all optional. When provided, they limit the flag to a certain package, repository or architecture.

So with the YAML provided below and a **pull request event**, builds of the `home:Admin:$MY_SCM_ORG:$MY_SCM_PROJECT:PR-$MY_PR_NUMBER/ctris` package will be disabled for the `openSUSE_Tumbleweed` repository and `x86_64` architecture. For a **push event**, it's exactly the same, except for the package which is `home:Admin/ctris-$MY_COMMIT_SHA_OR_TAG_NAME`.

```yaml
workflow:
  steps:
    - set_flags:
        flags:
          - type: build
            status: disable
            project: home:Admin
            package: ctris
            repository: openSUSE_Tumbleweed
            architecture: x86_64
```

#### Trigger Services

Providing the project `home:Admin` and the package `ctris` will trigger services of the package `home:Admin/ctris`.

This is possible only if the user of the token running the workflow has permissions to trigger services of the package.

```yaml
workflow:
  steps:
    - trigger_services:
        project: home:Admin
        package: ctris
```

### Filters in Workflows

There are two types of filters:
1. _Architectures_ and _Repositories_ filters which affect what we report back to the SCM
2. _Branch_ and _Event_ filters which restrict workflows to run only for **or** ignore certain branches/events

Filters are defined in `.obs/workflows.yml`. Please refer to the subsections for details on each filter.

Here's an example with all filters:
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
        target_project: games
  filters:
    event: pull_request
    branches:
      only:
        - master
        - staging
    architectures:
      ignore:
        - s390x
        - ia64
    repositories:
      only:
        - openSUSE_Tumbleweed
```

#### Event Filter

Run workflow only for a specific GitHub/GitLab event.

For GitHub events, see https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads.

For GitLab events, see https://docs.gitlab.com/ee/user/project/integrations/webhook_events.html.

We use SCM-independent values for events:
- `pull_request` for pull/merge requests events
- `push` for push events related to commits
- `tag_push` for push events related to tags

_Example to run workflow only for a pull/merge request event from GitHub/GitLab:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
        target_project: games
  filters:
    event: pull_request
```

#### Branches Filter

_:warning: We do not support basic regular expression in the first version of branches filter. :warning:_

Matching target branches based on their names and run workflow only for those branches. Basic regular expression is supported with `^` (_starting with_) and `$` (_ending with_).

_Example to run workflow only for the target branch `master`, all target branches starting with `staging` and all target branches ending with `final`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
        target_project: games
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
        target_project: games
  filters:
    branches:
      ignore:
        - master
        - ^staging
        - final$
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.

#### Architectures Filter

Matching architectures based on their names and report back to the SCM only for those architectures.

_Example of a workflow reporting back to the SCM only for architectures `s390x` and `x86_64`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
        target_project: games
  filters:
    architectures:
      only:
        - s390x
        - x86_64
```

_Example of a workflow reporting back to the SCM for all architectures, except `s390x` and `x86_64`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
        target_project: games
  filters:
    architectures:
      ignore:
        - s390x
        - x86_64
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.

#### Repositories Filter

Matching repositories based on their names and report back to the SCM only for those repositories.

_Example of a workflow reporting back to the SCM only for repositories `openSUSE_Tumbleweed` and `CentOS_8`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
        target_project: games
  filters:
    repositories:
      only:
        - openSUSE_Tumbleweed
        - CentOS_8
```

_Example of a workflow reporting back to the SCM for all repositories, except `openSUSE_Tumbleweed`:_
```yaml
workflow:
  steps:
    - branch_package:
        source_project: home:jane_doe
        source_package: ctris
        target_project: games
  filters:
    repositories:
      ignore:
        - openSUSE_Tumbleweed
```

`only` has precedence over `ignore`, so if both are defined, `ignore` is not considered.