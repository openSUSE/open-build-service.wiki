While we were developing the Involved Projects/Packages section in the user's profile page, we had a look at how the search of owners currently works. This is what we found:

* There is an attribute called `OBS:OwnerRootProject`
* There is a class called `Owner` with six attributes:
  * `rootproject`: The name of the project with the attribute
  * `project`
  * `package`
  * `filter`
  * `users`
  * `groups`
* There is a class called `OwnerSearch::Owned`, which has a `for` method that return Owner objects for a specific user. It works this way:
  * I looks at all the Projects with the `OBS:OwnerRootProject` attribute attached
  * For each of those Projects:
    * it collects all the linked to Projects, recursively
    * defines a filter by role:
      * if `OwnerSearch::Owned` has the value `BugownerOnly`, the filter is the role `bugowner`
      * if `OwnerSearch::Owned` has not the value `BugownerOnly`, the filter are the roles `maintainer` and `bugowner`.
  * returns an array of Owner objects, where, for each of the projects with the `OBS:OwnerRootProject` attribute, searches for its descendant linked projects or packages, and this user has "an owner role" (defined by the `OBS:OwnerRootProject` attribute value) in any of them.