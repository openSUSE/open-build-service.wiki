Effective incident management is vital to go back to normal business operation as fast as possible. To be effective it's very important that everybody working in the incident resolution knows their role. The role separation helps in knowing what the role should and should not do in order to avoid confusion and chaos around who's responsible for what.

Here is **who** needs to do **what**, **when** the service is down or there are other major disruptions.

## Role: The Incident Manager (IM)

By default the [Production-Squad](https://trello.com/c/IKZgDuaD/503-production-squad) is the incident manager.

*However*, everybody can declare themselves incident manager, especially if they notice that the Production-Squad is not responding for any reason.

The duties of the Incident Manager are:

- Create an [incident state document](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol/_edit#deliverable-incident-state-document)
- Declare the incident to our team channel (`:warning: We have an incident going on, follow it here: https://etherpad.opensuse.org/p/....`)
- **Fulfill** all the other roles ([Communications](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol/_edit#role-communications) & [OPS](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol/_edit#role-ops)) **OR** delegate roles to anyone in the team
- Declare the incident as resolved

## Role: Communications

The duties of the communications are:

- Continuous update of the incident state document
- Continuous update of stakeholders through [the communication channels](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol/_edit#where-to-communicate-with-people)
- Write the [Post Mortem Report](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol/_edit#deliverable-post-mortem-report)

## Role: Ops

The duties of Ops are:

- Stop the bleeding and restore the service
- Find the root-cause

## Deliverable: Incident State Document

For the time the incident is unresolved, we are updating an Incident State Document ([template](https://github.com/openSUSE/open-build-service/wiki/Incident-State-Template)) on https://etherpad.opensuse.org. We do this to keep people, who are affected by the incident, updated on what is going on.

## Deliverable: Post Mortem Report

After the incident is under control and we have understood what has happened, we are writing a Post Mortem Report ([template](https://github.com/openSUSE/open-build-service/wiki/Post-Mortem-Template)) on our [blog](https://openbuildservice.org/categories/deployments/). We do this to share our learnings with our community of OBS admins, users and contributors.

## FAQ 
### When to Declare an Incident?

It's better to declare an incident early and call it off later, than to spin up an incident response team when everything is messed up by unorganized tinkering.

### When to Close an Incident?

The incident is closed when the involved services are back to normal operation. This does not include those long-term tasks created during the incident response.

### What to do with alerts that are false positive?

Please add a reply to them (in a slack thread) why they are false.

### What to communicate to people?

Having to come up with sentences to use in communication is hard during an incident. Find some templates below, you can find more on the [internet](https://support.atlassian.com/statuspage/docs/incident-template-library/).

#### Service Disruption

    Title: Open Build Service Service Disruption
    We are currently experiencing a service disruption.
    Our team is working to identify the root cause and implement a solution. 
    All build.opensuse.org users may be affected.
    You can follow the current state on our incident document: https://etherpad.opensuse.org/p/KaqRIWahiQOthDdf1OeR
    We will come back to you here once we resolved the incident.

#### General Unresponsiveness

    Title: Open Build Service Page Unresponsiveness
    The site is currently experiencing a higher than normal amount of load, and may be causing pages to be slow or unresponsive.
    **ADD_GENERAL_IMPACT** users may be affected.
    You can follow the current state on our incident document: https://etherpad.opensuse.org/p/KaqRIWahiQOthDdf1OeR
    We will come back to you here once we resolved the incident.

### Where to communicate with people?

Our communication channels include

* Our mailing list opensuse-buildservice@opensuse.org
* IRC (irc://irc.libera.chat/openSUSE-buildservice)
* OBS Status Messages
* Slack (#help-obs & #team-build-solutions)