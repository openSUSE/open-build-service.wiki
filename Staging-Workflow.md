# Staging Worfklow:
    
To make sure that everyone is in the same page, lets define a common jargon

As reference, we are going to use https://build.opensuse.org/project/staging_projects/openSUSE:Factory

The process used today is described here https://en.opensuse.org/openSUSE:Factory_development_model#Staging_Projects and https://github.com/openSUSE/openSUSE-release-tools/blob/master/docs/staging.asciidoc

## basic terms:
    
**Staging Workflow** - Is the class which will hold mostly all components related with staging. In the code, its represented by the: https://github.com/openSUSE/open-build-service/blob/staging-workflow/src/api/app/models/staging/workflow.rb

**Staging Workflow's main project** - A Staging Workflow is associated to a project. In our example, it is the openSUSE:Factory. Normally this project will be the target to the bs_requests too.

**Staging Projects** - Every Staging Workflow has one or more staging projects. As soon as you create a Staging Workflow, it will automatically create two staging projects: A and B. They are namespaced as "Staging:A" and "Staging:B". Either if a request is "pushed" to a Staging Project, it's target stills the "main project". 

**Staging backlog (aka incoming, incoming backlog)** - incoming requests get a review by group assigned automatically. All the backlog reviews can be found here: https://build.opensuse.org/group/show/factory-staging

**Staging Manager:**
   * Maintainer of Staging Projects
   * Group member of factory-staging (or the group used by the review by group), related with the "Staging backlog" 

## Request states:

   * **staged**: Requests which are associated to a Staging Project.
   * **ready**: Requests which were once in the backlog, got their reviews accepted (by the many bots). The ready requests have the state new. All ready requests can be found here: https://build.opensuse.org/project/requests/openSUSE:Factory?state=new
   * **review**: Requests with all different kind of reviews. It's different than the backlog (which must have at least the `by_group` review). reference https://github.com/vpereira/open-build-service/blob/master/src/api/app/controllers/webui/obs_factory/distributions_controller.rb#L27-L31
   * **obsolete**: staged requests which are in one of the following states: declined, superseded or revoked
   * **untracked**: requests from backlog - staged requests
   * **deleted**:

**NOTE**: in the actual obs-factory, staged means selected. 

## Staging Projects states:

   * building
   * testing
   * review
   * unacceptable 
   * acceptable
   * failed

## Architecture
![Staging Workflow Architecture](https://paste.opensuse.org/view/raw/24760144)

