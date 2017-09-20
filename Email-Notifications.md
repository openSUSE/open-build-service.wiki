Details about the email notifications the OBS sends

| Event                            | Possible Receivers |
|:---                              |:---                |
| Event::RequestCreate             | source_maintainer, target_maintainer |
| Event::RequestStatechange        | source_maintainer, target_maintainer, creator, reviewer |
| Event::CommentForProject         | maintainer |
| Event::CommentForPackage         | maintainer |
| Event::CommentForRequest         | source_maintainer, target_maintainer, creator, reviewer |
| Event::ReviewWanted              | reviewer |
| Event::Package::ServiceFail      | maintainer, bugowner |
| Event::BuildFail                 | maintainer, bugowner, reader |
