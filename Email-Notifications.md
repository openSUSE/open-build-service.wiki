Details about the email notifications the OBS sends

## Overview

| Event                            | Possible Receivers                                      | Default Receivers¹ |
|:---                              |:---                                                     |:---                |
| Event::RequestCreate             | source_maintainer, target_maintainer                    | target_maintainer  |
| Event::RequestStatechange        | source_maintainer, target_maintainer, creator, reviewer | creator, target_maintainer |
| Event::CommentForProject         | maintainer, commenter                                   | maintainer, commenter |
| Event::CommentForPackage         | maintainer, commenter                                   | maintainer, commenter |
| Event::CommentForRequest         | source_maintainer, target_maintainer, creator, reviewer, commenter | reviewer, commenter, creator  |
| Event::ReviewWanted              | reviewer                                                | reviewer |
| Event::Package::ServiceFail      | maintainer, bugowner                                    ||
| Event::BuildFail                 | maintainer, bugowner, reader                            ||

### Subscriptions
There can be the following subscriptions (ordered by priority)

1. Default Receivers¹
2. Possible Receivers²
3. `User`s can create `EventSubscription`s specific to them via the UI

* ¹: This is not defined in the code base but determined by `EventSubscription`s that are not specific to a `User` or `Group` created by the OBS Admin. Values here are taken from the reference server...
* ²: There is theoretically also the possibility for `EventSubscription`s related to `Group`s. However there is no interface for this and no data on the reference server...
