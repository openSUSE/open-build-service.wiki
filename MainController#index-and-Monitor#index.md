We have charts in both pages, which both come from `StatusHistory`

`StatusHistories` are created every 30 seconds, getting the information from backend `Backend::Api::BuildResults::Worker.status`, as described [here](https://github.com/openSUSE/open-build-service/blob/master/src/api/config/clock.rb#L23). We delete every day data older than 1 year.



After that we downsample the `StatusHistory` using the following rules:

For records older than a month, re-scale the data in 12 hours slots
For records older than 7 days, re-scale the data in 6 hours slots
For records older than 1 day, re-scale the data in 1 hour slots
For records older than 2 hours, re-scale the data in 4 minutes slots
Records newer than 2 hours, stay untouched.

To display the data on `MainController#index`

- We fetch the data from last week
- We resample this data to oversample it and have a smooth chart (dynamically)
- We cache this data for 10 minutes
- We show the chart in https://build.opensuse.org/