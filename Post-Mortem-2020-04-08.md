Deployment on April 8th, 2020

After today's deployment an issue was reported. We want to give you some insight into what happened.

**Date**: 2020-02-27
**Authors**: 

## Summary

## Impact

## Root Causes

## Trigger

## Resolution

## Detection

## Action Items


## Lessons Learned
### What went well
### What went wrong
### Where we got lucky

## Timeline (times in UTC)
api:~ # grep obs-api /var/log/zypp/history |tail -n 20
- **11:11** We deployed a change set to production, everything went well
- **11:49** A user notified us that submission to his project did not open automatic reviews anymore. And that the projects user page did not show any involved users anymore. The API layer however still reported the correct users
- **11:54** We asked the user to open an issues
- **11:57** The [issue](https://github.com/openSUSE/open-build-service/issues/9353) was created
- **11:58** We made this a P2 priority and started to investigate
- **12:14** Other users started to report that their involvement in Project/Packages did not show up in the UI anymore
- **12:22** We made this a P1 priority and the whole team interrupted their ongoing planing meeting and started to investigate together
- **12:22** to **13:00** We started out with looking why the UI was not showing check marks the users view and tried to gather the data in the same way the view did. On the rails console this worked light it ought to. We checked the logs for deprecation warning because the change set included a update of the Rails framework, but there where none. We then started to look into the associations between user/group and project. In the end we concentrated on the [`Project.for_user`](https://github.com/openSUSE/open-build-service/blob/a0761b4a0dd4c3ef3cd5c30328bb2ecfdf7461ae/src/api/app/models/project.rb#L111) scope that should return all projects that the user has a maintainer role in, but it did not. One developer noticed that the method `Role.hashed` returns `Role` objects which we where comparing to a `id` integer field. After changing the comparison to integer to integer this scope started working again. We went on to prepare a pull-request with changing this everywhere in our code base.
- **13:00** We informed users that we found the root cause and that we were working on a fix
- **13:09** One developer suggested to restart our caching daemon because the `Role.hashed` method reads from this.
- **13:11** After restarting memcache daemon everything went back to normal.



                                                                                                                                                                                                                              