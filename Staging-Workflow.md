# Overall state of staging projects

## What makes a project acceptable?

The overall_state method defines the overall state of a staging project.
This method defines whether a staging project can be merged or not.

The following conditions should be met to make a staging project acceptable:

* if it is not empty
* if there are no untracked requests or obsolete requests (requests in state  'declined', 'superseded' or 'revoked')
* if there are no unfinished builds for any StagedRequest of a StagingProject
* if there are no open reviews for any StagedRequest of a StagingProject
* if there are no open StatusChecks for any Repositories of a StagingProject


## How to merge the project?

Merging a staging project means to accept all requests that are staged for this project. Once the requests have been accepted, they are unstaged from the project.

```ruby
@staging_project.staged_requests.each do |staged_request|
   staged_request.request.reviews.accept # the by project review
   staged_request.request.accept....
   staged_request.destroy # Remove the relationship
end
```