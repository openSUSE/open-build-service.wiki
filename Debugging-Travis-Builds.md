Sometimes your travis-ci build fails and your local test suite run succeeds. As travis-ci doesn't really keep build artifacts (logs etc) and not all tests types provide a backtrace it's hard to debug. In this case you can enable exception tracking for the test environment, here is how

1. Go to your forks travis-ci settings (https://travis-ci.org/USERNAME/open-build-service/settings) and enable builds for branches
2. Configure exception tracking by setting the following environment variables

|name|value|
|:---|:---:|
|ERRBIT_API_KEY|Your errbit/airbrake api key|
|ERRBIT_HOST|Your errbit/airbrake host|
|ERRBIT_PROJECT_ID|Your errbit/airbrake project id|

If you have access to the reference server errbit you can use values of the `OBS Frontend Test` app.