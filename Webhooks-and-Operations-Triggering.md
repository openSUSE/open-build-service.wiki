There are some endpoints ready to be triggered from "outside" the OBS without sending the user credentials.

- post 'trigger/rebuild'
- post 'trigger/release'
- post 'trigger/runservice'
- post 'trigger/webhook'
- post 'trigger/workflow'

The users who want to trigger these actions should pass a token that represents themselves and the permissions
they have on the involved package.

## Tokens

Any OBS user can create a token and use it to trigger the actions/operations. Run `osc token --help` to learn how to create one.

There aren't generic tokens, all of them are limited to a specific operation: `rebuild`, `release` or `runservice` (the default operation). 

A token could also be limited to a specific package, like this:

```
osc token --create --operation rebuild home:Admin hello_world

=> <entry id="1" string="FKY3eb715yqspcqM2sQcc3yc" kind="rebuild" project="home:Admin" package="hello_world"/>
```

You can not use the token in the example to trigger an operation other than `rebuild`. Something similar happens with the package `home:Admin/hello_world`, unless you "force" to use another package when triggering the action.

Technically speaking, we have three models: `Token::Rebuild`, `Token::Release` and `Token::Service`. All of them inherit (via Single-Table Inheritance, STI) from `Token` model.


## Triggering Authentication

When users or source-control management (SCM) systems trigger an action, they should pass a valid token previously created in OBS.
Otherwise, the corresponding user won't be authenticated and the action won't run.

At the moment, OBS expects to receive the triggering request from a SCM (GitLab, GitHub, Pagure) or from `osc`.

When the origin is GitLab or `osc`, the token is passed in the HTTP header `HTTP_X_GITLAB_TOKEN` or `HTTP_AUTHORIZATION`, respectively.

When dealing with webhooks in the GitHub's way, OBS can receive a HTTP header like `HTTP_X_HUB_SIGNATURE`
which doesn't include a token but a hash signature.
The signature was calculated by GitHub using our token and each request payload. We have to do an equivalent calculation in our server
to ensure the signature corresponds to the right token.

This is implemented in `TriggerControllerService::TokenExtractor`.

## Triggering

With the correct configuration, some events happening on the SCM's side could end up in some of the mentioned endpoints.

Another way to trigger the actions/operations is using `osc` like this:

```
osc token --trigger FKY3eb715yqspcqM2sQcc3yc --operation rebuild home:Admin hello_world
```

### Rebuild

As its name suggests, triggering a `rebuild` requests OBS to rebuild the corresponding package if the token's user has permission for that.

Which package? The one set in the creation of the token, or failing that, the package set as a parameter in the request.
Which repository and architecture? All the repositories and architectures available for the package's project. However, in the request parameters, 
we can set a specific repository and architecture to rebuild.

The rebuild operation not only affects the specified project and package but all the linked ones.

Check `Token::Rebuild` model.

### Release

Through the `trigger/release` endpoint, OBS releases sources and binaries according to release target specification.

Inside the meta configuration of some projects, we can see how the so-called release targets are specified:

```
<project name="OBS:Server:2.10:Staging">
  ...
  <repository name="openSUSE_15.2">
    <releasetarget project="OBS:Server:2.10" repository="openSUSE_15.2" trigger="manual"/>
    <path project="openSUSE:Leap:15.2:Update" repository="standard"/>
    <arch>x86_64</arch>
  </repository>
  ...
```

So to speak, by triggering a `release` we prevent OBS from re-building the same sources in the target to obtain the identical binaries.
Once they are built and published for the given project, they can simply be copied to the targets that have the `trigger="manual"` attribute.

Check `Token::Release` model.

### Runservice

Both `trigger/runservice` and `trigger/webhooks` endpoints will run the services defined in the file `_service`
that can be found among the package's files.

Read about [Source Services](https://openbuildservice.org/help/manuals/obs-user-guide/cha.obs.source_service.html) in the documentation.

Check `Token::Service` model.

### Workflow

With the `trigger/workflow` endpoint, the users can configure some steps they want OBS to follow as soon as certain event happens in the SCM system.

In the root directory of GitHub's or GitLab's repository, the user should create a directory `.obs` which contains the configuration file `workflows.yml`.

The content of the file should look like this:

```
workflow1:
  steps:
    - branch_package:
        source_project: home:Iggy
        source_package: ctris
        destination_project_prefix: home:Iggy:PR- 
        destination_package: ctris
```

For now, OBS only accepts one workflow with a single step: `branch_package`.

The step `branch_package` indicates to OBS that the user wants to branch the project/package given by `source_project` and `source_package` fields.

The resulting branched project/package will be named after the fields `destination_project_prefix` and `destination_package`.
For example, the branched project name could look like `home:Iggy:PR-1234` where `1234` is added by OBS after the prefix and corresponds to the pull/merge request number.

Check `Token:: Workflow` model and `TriggerWorkflowController`.