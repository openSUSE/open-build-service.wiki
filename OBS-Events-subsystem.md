This is an explanation of the current *Events* sub-system in the OBS.

There are many sub-classes of `Event` like `Event::CommentForProject` or `Event::RequestStatechange`. Event classes basically implement

* the `payload` which is basically a serialized set of attributes they receive and carry around
* the `receivers` which are basically subscribers to this event (users, groups, roles or all)

Events can be created in two ways: 

* the frontend saves an instance of `Event` to the database
* the frontend queries the backend (via its API e.g. /lastnotifications) and saves instances of `Event` to the database

Then there are two types of things that happen for Events

* Email Notifications for all events that have subscribers (other than the originator)
* The OBS backend gets notified (it currently has some notification plugins for rabbitmq and hermes)



