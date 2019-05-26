Notes from the meeting with the OBS Community at the openSUSE Conference 2019:

* Integrate https://release-monitoring.org/ to make maintaining lots of packages easier
  - Notifications for outdated packages
  - Suggestion: Integrate better with https://software.opensuse.org/
* Diff generation slow
  - Issue with truncated diffs
  - Proposal: Don't load tarball diff by default. Provide a button for fetching it asynchronously.
* Bootstrap UI has too much whitespace 
* Requests: focus on accept request, not review
* Dedicated review page with next/previous review button / shortcut
* Elements, like icons, hard to distinguish for buildresults
  - Proposal: Add more color on buildresult color
* Read only API access
* Allow installation of different themes (per instance) without patching the code
* Allow switching of themes (at user level)
* Bootstrap navigation: no subproject links
* Customer problems with OBS instances. Bug is fixed in master, but not in stable release.
  - Solution: Release more often