## Who Is Responsible?

In general, the DemoBug Squad is responsible to resolve the causes of an alert reported by our monitoring suite. 
But it's up to us all to act on incoming alerts. Should you realize an alert might be critical and the DemoBug Squad
hasn't yet communicated its awareness, take care of it and communicate it to the team. 
As soon as the Demobug Squad is available again, a handover of the duty should occur.

## How and What to Communicate?

The most important thing is that it is always transparent who is currently
accountable/taking care of an alert and the current state.
If you start taking care of an alert, communicate this through the chat in a way that is
visible and clear. The same should happen as soon as the alert is resolved or a handover to
someone else occurred.
In case the alert affects a component of OBS that is out of our area of responsibility, 
be so kind and let the responsible people/team know.

## What to Do?

First, figure out the meaning and consequences of the alert. Is it a real incident? Follow the [incident management protocol](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol).
See also [when to declare an incident](https://github.com/openSUSE/open-build-service/wiki/Incident-Management-Protocol#when-to-declare-an-incident).
Every now and then, alerts turn out to be false positive or simply too sensitive. Figure out what is wrong with the configuration of the alert and try to adjust it. If this can't be done right away, create a backlog item for it. Depending on how sensitive/important the alert is, disable it temporarily if it creates too much noise.