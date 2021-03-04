## Deployment of build.opensuse.org using ansible-obs

**IMPORTANT:** THIS DOCUMENT IS IN THE PROCESS OF BEING VALIDATED AND REVIEWED, ALL STEPS
DESCRIBED SHOULD BE TREATED WITH CAUTION

[ansible_obs](https://github.com/openSUSE/ansible-obs) is a collection of Ansible playbooks
and scripts, that allow us to run the steps described 
[here](https://github.com/openSUSE/open-build-service/wiki/Deployment-of-build.opensuse.org)
in an automated and consistent way. In addition it checks the GitHub API if the
deployment is currently locked and notifies us in Rocket Chat.

### Prerequisite

Before using `ansible-obs` to deploy OBS on our reference instance, we need to make sure
that it is setup properly.
First you need to set the correct SSH host name in the `inventory/production.yml`.
The SSH host name needs to match with the one that points to the reference instance
in your SSH config usually found in `~/.ssh/config`

Besides that you also need to set the correct credentials and information's regarding
the GitHub Deployments and Rocket Chat Webhooks as described 
[here](https://github.com/openSUSE/ansible-obs/wiki/Configuration#set-up-credentials-for-github-and-rocketchat).

### Running the deployment

There a three different scenarios when deploying our reference instance. For each scenario
`ansible-obs` provides a playbook that executes the necessary steps.

#### Deployment without DB migrations

Most of the time we deploy only code changes that don't introduce any changes on the DB schema or
require to stop the Apache Server for other reasons. For those case we can run the following playbook:

```
ansible-playbook -i inventory/production.yml deploy_without_migration.yml -vv
```

Ansible will abort the operation in case the package contains and db/data migrations. If that is the case 
check the chapters below.


#### Deployment with DB migrations (disruptive)

In many cases db migrations require to stop all interactions of the application
with the database while they are getting executed. Therefore causing a downtime of build.opensuse.org.

**Note:** DB migrations with downtime should run in the 
maintenance window **Thursday 8AM - 10AM CET/CEST**


```
ansible-playbook -i inventory/production.yml deploy_with_migration.yml -vv
```

#### Deployment with DB migrations (non-disruptive)

Some db/data migrations are non-disruptive and therefore don't cause a downtime on build.opensuse.org.
The corresponding Ansible playbook will skip the step of putting the Apache server into maintenance mode.
You need to check upfront if the db/data migration is a non-disruptive one, Ansible is not able to
distinct between those two cases.

```
ansible-playbook -i inventory/production.yml deploy_with_migration_without_downtime.yml -vv
```