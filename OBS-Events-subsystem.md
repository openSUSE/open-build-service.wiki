This is an explanation of the current *Events* sub-system in the OBS.

## API Events
There are many sub-classes of `Event` like `Event::CommentForProject` or `Event::RequestStatechange`. Event classes basically implement

* the `payload` which is basically a serialized set of attributes they receive and carry around
* the `receivers` which are basically subscribers to this event (users, groups, roles or all)


