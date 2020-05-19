This page is collection of tips & tricks about our development environment. For and introduction how to setup the development environment check out our [contribution guide](https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md).

This will not and can not replace [docker and docker-compose documentation](https://docs.docker.com/). You are strongly encouraged get familiar with those tools!

### Services
#### Start/Stop/Restart all services
* `docker-compose up`
* `docker-compose stop`
* `docker-compose restart`

#### Start/Stop/Restart a single service
* `docker-compose up cache`
* `docker-compose stop backend`
* `docker-compose restart db`

#### Check running services
`docker-compose ps`

#### Attach to a running service
`docker-compose exec frontend /bin/bash -l`

#### Running commands in services
You can run any command in running services by calling `docker-compose exec`. This
command needs two parameters, the service you want to use and the command you
want to execute.

For example, to run a single test call

`docker-compose exec frontend rspec spec/mixins/statistics_calculations_spec.rb`

#### Debugging an rspec spec with pry
1. `docker-compose up`
1. Add binding.pry to some spec
1. `docker-compose exec frontend rspec spec/mixins/statistics_calculations_spec.rb`

#### Debugging the rails app with pry
Debugging the running rails application will start the `pry` session in the `rails` output so you need to start the `rails server` on it's own.

1. Add binding.pry to some code path
1. `docker-compose up -d worker backend cache db`
1. `docker-compose run --rm --service-ports frontend bash -c "bundle exec rake ts:start && bundle exec rails s -b 0.0.0.0"
`
1. Access your code path and `pry` will run

#### Run a single rspec feature (using selenium)
To run the features, you will need selenium up and running.
To run a single rspec you can do the following:

```
docker-compose -f docker-compose.yml -f docker-compose.selenium.yml run --service-ports --use-aliases --rm frontend rspec spec/features/my_cool_feature_spec.rb
```

**Do not forget to prepare the database before.**
To do it run in the container the following commands:

```
bundle exec rake dev:bootstrap RAILS_ENV=test
bundle exec rake db:seed RAILS_ENV=test
```

#### Run rspec feature for mobile (small devices)
While working on feature specs, by default the tests are running for desktop (large viewport). If you want to run it for mobile (small viewport), you need to set `CAPYBARA_DRIVER=mobile`.

```
CAPYBARA_DRIVER=mobile rspec spec/feature/beta/something_spec.rb
```

#### Connect via VNC to Capybara's Driver
While working on feature specs, you can follow what is happening live in Capybara's driver.

Steps:
1. Launch our Docker Compose setup for Capybara
```
docker-compose -f docker-compose.yml -f docker-compose.selenium.yml run --service-ports --use-aliases --rm frontend bash -l
```
2. Connect to Capybara's driver with your VNC client at `localhost`. For example, in `TigerVNC viewer`, you type `localhost` in the `VNC Server` field and then press the `Connect` button.
3. *Optional*: Set a breakpoint in your feature specs with Pry: `binding.pry`
4. Run some feature specs, for example: `bundle exec rspec spec/features/something_spec.rb`. You will now start to see in your VNC client that Capybara is running.
5. *Optional*: Debug with the usual Pry (+ byebug) commands, such as: `next`, `continue`, etc...


#### Run the old test suite like we run it in CI with:

This is for the minitest and spider tests.

```
docker-compose -f docker-compose.yml -f docker-compose.minitest.yml run --rm minitest bundle exec rake test
```


#### Run a single test file in the old api test suite
```
docker-compose -f docker-compose.yml -f docker-compose.minitest.yml run --rm minitest bundle exec ruby test/mytest_test.rb
```

#### Run a single test in the old api test suite
```
docker-compose -f docker-compose.yml -f docker-compose.minitest.yml run --rm minitest bundle exec ruby test/mytest_test.rb -n test_method_name
```

#### (Re)create your database
`docker-compose run --rm frontend rake db:drop dev:bootstrap`

#### Create random objects in the database using FactoryBot

If you need some random objects to play around, you can use our factories `(spec/factories/*.rb)` as for example:

```
  0.upto(150) do 
   FactoryBot.create(:project_with_package, name: "OpenSUSE:#{Faker::Alphanumeric.alpha(number: 10)}", package_name: Faker::Alphanumeric.alpha(number: 10)) 
end
```

### Brakeman

We use brakeman to check the Open Build Service Frontend codebase
for security vulnerabilities. From time to time it can happen
that brakeman detects vulnerabilites in circleci, which turn out to be
'False Positives'.
In order to ignore those warnings, they need to be listed in the
brakeman config file located in...
```bash
src/api/config/brakeman.ignore
```
Doing this by hand is a lot of work, so brakeman offers an
interactive way to get it done. Since we don't ship the
brakeman gem with OBS, you need to manually install the gem
in your development environment.
Just add the following line to the Gemfile:
```ruby
gem 'brakeman'
```
and run
```bash
bundle install
```
in the frontend container.

Now it is possible to run brakeman in the 'interactive ignore' mode. Just run brakeman with...
```bash
brakeman -I
```
Choose the default config file as suggested (Input file: |/obs/src/api/config/brakeman.ignore|)
and continue with option number two (Hide previously ignored warnings), to only display new
warnings. Double check if it is really a 'false positive', and ignore it by choosing 'i' when 
brakeman asks you to select an action.
For more details checkout https://brakemanscanner.org/docs/ignoring_false_positives/

### Containers 
#### Remove all containers
1. `docker-compose stop`
1. `docker-compose rm`

#### Remove a single container
1. `docker-compose stop frontend`
1. `docker-compose rm frontend`

### Images
#### Remove all images
`docker image prune`

#### Remove a single image
`docker image rm openbuildservice/frontend-base`

#### Change a static image
If you need to change one of the static images/Dockerfiles you can rebuild your local images with

```
rake docker:maintainer:rebuild
```

To publish the containers to the docker hub (you need access to the [openbuildservice organization](https://hub.docker.com/u/openbuildservice/)).
**Note** that new docker images are automatically built whenever master changes. This happens via the GitHub docker service.

If needed, you can manually publish the built docker files with

```
rake docker:maintainer:publish
```

#### Change the frontend image
If you need to change the *frontend* Dockerfile you can rebuild your local image with

```
docker-compose build frontend
```

in your pull request that changed the Dockerfile let the other developers (@openSUSE/open-build-service) know that they need to rebuild their *frontend* container...

### Rake tasks

There are a couple of rake tasks that you can run in your git checkout. 

#### Run all linters
`rake dev:lint` runs from src/api

#### Run haml-lint
`rake haml_lint` runs from src/api

#### Autocorrect rubocop
`rake dev:lint:rubocop:auto_correct` runs from src/api 

#### Setup testdata for development
Please note that this needs to get executed _inside_ the frontend container.

`rake dev:development_testdata:create`

This will create some projects, a submit request, an interconnect to build.o.o and a maintenance project.

### Reset everything and start from scratch 💣
Sometimes you just have to go back to where you have started....

1. `docker-compose stop`
1. `docker-compose rm`
1. `docker image prune -a`
1. `rake docker:build`
1. `docker-compose up`

### Fake Workers on Monitor Page

If you ever wanted to have a lot of workers on the monitor page, but without building tons of packages, this is how you can achieve this. Props to @vpereira.

1. Replace the [`delta` lines](https://github.com/openSUSE/open-build-service/blob/3d610c1930d212853a3140b4c67d6d3e04269ee3/src/api/app/controllers/webui/monitor_controller.rb#L54-L58) by `delta = rand(1..100)`. This will enable different colors for the progress bars.
2. Download this [file](https://gist.github.com/vpereira/1b1b5df8287bf73b74b296166b8dfbd5) and save it under `src/api/tmp/` and replace this [line](https://github.com/openSUSE/open-build-service/blob/3d610c1930d212853a3140b4c67d6d3e04269ee3/src/api/app/controllers/webui/monitor_controller.rb#L115) by `@workerstatus = Xmlhash.parse(File.read(File.join(Rails.root, 'tmp', 'worker_status.xml')))`. This file is only the output of `WorkerStatus.hidden.to_xml` which we ran in `rails console`.

## Troubleshooting

### Stale Rails server pid file

The frontend fails to start and you see a message like

```
frontend_1  | 09:25:14 web.1     | A server is already running. Check /obs/src/api/tmp/pids/server.pid.
...
openbuildservice_frontend_1 exited with code 1
```

That can happen if a docker instance forcefully get's shut down and thus doesn't clean up properly. To solve this delete the pid file with

```
rm  tmp/pids/server.pid
```

### The bundle is outdated

The frontend fails to start and you see a message like

```
frontend_1  | 10:53:17 web.1     | /usr/lib64/ruby/gems/2.4.0/gems/bundler-1.13.6/lib/bundler/definition.rb:179:in
`rescue in specs': Your bundle is locked to mail (2.7.0), but that version could not be found in any of the sources
listed in your Gemfile. If you haven't changed sources, that means the author of mail (2.7.0) has removed it. You'll 
need to update your bundle to a different version of mail (2.7.0) that hasn't been removed in order to install. 
(Bundler::GemNotFound)
...
openbuildservice_frontend_1 exited with code 1
```

That can happen if you or someone else changed our bundle by updating a gem version or introducing a new gem. You have to `bundle install` again in your frontend container. You can do this simply by 

```
docker-compose up --build
```

### Error in sphinx

The frontend fails to start and you see a message starting sphinx. The indexes must be rebuild. You can do this with:

```
docker-compose run frontend bash

> rake ts:index
```

If while the environment is running you get the following error trying to create objects via console:

```
Traceback (most recent call last):
        2: from (irb):1
        1: from app/mixins/populate_sphinx.rb:5:in `populate_sphinx'
ThinkingSphinx::ConnectionError (Error connecting to Sphinx via the MySQL protocol. Can't connect to MySQL server on '127.0.0.1' (115))
```

Please make sure that you didn't start the frontend with `docker-compose up` but with the following command:

```
docker-compose run --rm --service-ports frontend bash -c "(bundle exec rails sphinx:start_for_development &) && rails s -b 0.0.0.0"
```

### Long Startup Time for RSpec

Running specs in RSpec might take minutes before finally starting. This can be caused by the strategy used by DatabaseCleaner. As the time of writing, we use `truncation`. This strategy can be slow depending on the filesystem you use. Switching the strategy to `deletion` can greatly decrease the time it takes for RSpec to start running specs.

Recommended strategy depending on the filesystem you use:
- `deletion` for `ext4`
- `truncation` for `btrfs`

Your experience might differ, so be sure to give both strategies a try.