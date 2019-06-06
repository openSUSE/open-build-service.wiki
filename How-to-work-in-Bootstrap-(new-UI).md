We are migrating our old UI technology to use Bootstrap. :tada:
This will be a long process, during which the old UI still needs to work as before.
We want to do this in an organized and clear way, which allows us to remove the old UI easily once the new one is finished.
Because of that, we work in isolated pages for the new UI and have defined the processes in this guide.

# Flags & methods we use during the UI migration

* `switch_to_webui2?` – Returns true for beta users. In test mode this depends on `BOOTSTRAP=1` environment variable.
* `switch_to_webui2` – Added to controllers to render bootstrap views (stored in `src/api/app/views/webui2/`) for beta users (depends on `switch_to_webui2?` to be precise).
* `set_webui2_views` – Prepends a `webui2` prefix to the view path. Used internally by `switch_to_webui2`. Use `set_webui2_views` as `before_action` for controllers that only serve bootstrap views (e.g. like the new staging workflow controllers).
* `skip_if_bootstrap` – Skips tests when `BOOTSTRAP=1` is set as environment variable.
* `is_bootstrap?` - Check if test is currently running for Bootstrap (the `BOOTSTRAP` environment variable is set)
* `ui_namespace` – Helper that returns correct namespace, e.g. used for getting the correct layout for flash messages.
* `# TODO: bento_only` – Comment that we use to mark code, usually methods, that can be dropped once the migration is done.

# How to work in isolated pages

1. Create a new Bootstrap view under `src/api/app/views/webui2/webui/<controller_name>/`. We use the [Haml](http://haml.info/) templating language.
1. Add `switch_to_webui2` in the controller method which will render the new Bootstrap view for you.
If you want to switch after part of the code of the action has run and not to run the rest after the switch then use something like `return if switch_to_webui2`.
For example, take a look at [commit cc743d7](https://github.com/openSUSE/open-build-service/commit/2825cb424465219815b2c8cfd01582c509d36154).
1. If you need extra code in a controller action, which extends/overwrite the one in the old UI, you can define it by:
    1. Define a module `Webui2::<ControllerName>` in `src/api/app/controllers/webui2/<controller_name>.rb`.
    1. Define the method inside the module with the name `webui2_<method_name>`.
    1. Include `Webui2::<ControllerName>` to your controller class.
1. If you need a different behaviour for an existing helper, define a new one prepending `webui2_` to its name and leave the old method untouched.
1. If you need to add CSS, do it in the `src/api/app/assets/stylesheets/webui2/` directory and do not forget to require it from ` src/api/app/assets/stylesheets/webui2/webui2.css.scss`.
Normally you will have one file per component or logic unit.
1. If you need to add JavaScript, do it in the `src/api/app/assets/javascripts/webui2/` directory and do not forget to require it from `src/api/app/assets/javascripts/webui2/application.js`

If you need a concrete example, check one of the already merged PRs, such as: [PR 5713](https://github.com/openSUSE/open-build-service/pull/5713).

## Implementation details

- The breadcrumb items are rendered by the partials `_breadcrumb_items.html.haml` which are found under `src/api/app/views/webui2/webui/<controller_name>/`. These partials are called in the new webui2 layout in [src/api/app/views/layouts/webui2/_breadcrumbs.html.haml](https://github.com/openSUSE/open-build-service/blob/1ab5efd131db0e44cf13b925ec8f745d1289ac1c/src/api/app/views/layouts/webui2/_breadcrumbs.html.haml).
- The `@pagetitle` instance variable has to be set for the page title (duh!). It should be used in the header in the view itself too to be consistent.
- If you want to check in a controller whether the Bootstrap UI is active or not, use `switch_to_webui2?`. This is useful when rendering some partials as we can do something like `namespace = switch_to_webui2? ? 'webui2' : 'webui'` to define the correct namespace and use it for those `render` calls.

## Try your changes

To be able to see your changes in your development environment, your user needs to join the beta program.
To do so, you have to click _Join public beta program_ in the user page:

![Join public beta program](https://openbuildservice.org/images/posts/sprint-report-45/3.png)


# RSpec feature tests for Bootstrap

## How to implement new tests

If the UI is too different and the actual tests don't fit, then you need to create a new feature test only for the Bootstrap version:

1. Skip the old test by adding the `skip_if_boostrap` method call at the beginning of the old spec.
1. Create your new tests inside `src/api/spec/bootstrap/features/webui/<your_tests>_spec.rb`.
To avoid conflicts with the old VCR cassettes, remember that you must not use the same name for the new spec file, prepend it with `Bootstrap_<old_spec_name>`.

## How to run tests

To run the feature tests, you will need Selenium up and running.
To run a single spec in the new UI, you can do the following:

```sh
docker-compose -f docker-compose.yml -f docker-compose.selenium.yml run --service-ports --use-aliases --rm frontend bash -c "export BOOTSTRAP=1; rspec spec/bootstrap/features/webui/my_cool_feature_spec.rb"
```


Do not forget to prepare the database before.
To do it run in the container the following commands:

```
bundle exec rake dev:bootstrap RAILS_ENV=test
bundle exec rake db:seed RAILS_ENV=test
```


# How to work with staging branches in GitHub

Your PR can be merged into master as usual if your changes are somewhat small. This section doesn't apply to you.  Keep reading if this isn't true.

Migrating a full page can lead us to a huge PR, so it's better if multiple developers can migrate just one part of that page in a PR.
If we merge a PR that only changes a small part of a page into master, it can break the functionality for the users.
That's why we are targeting PRs with massive or iterim changes for Bootstrap migration to the [_bootstrap-master_](https://github.com/openSUSE/open-build-service/tree/bootstrap-master) branch. 
After all the parts of one full page are implemented and merged in the [_bootstrap-master_](https://github.com/openSUSE/open-build-service/tree/bootstrap-master) branch we can merge it into _master_ to deliver it to the users.


# The scope of the migration

- Identify bad code patterns in the old UI and refactor them (refactor the code only in the new UI, introduce new helpers, add new partials, etc.).
- Identify good code patterns in the old UI and use them everywhere.
- Record used code patterns and document them in [obs-patterns](https://github.com/openSUSE/obs-patterns).
- Record used design components and document them in [obs-patterns](https://github.com/openSUSE/obs-patterns).
- Redesign worst things we find (icons based on sprite images, use of not responsive tables, etc.).
- Make the new UI elements/layout responsive (use Bootstrap grid system, taking into account the different sizes of screen using the mobile first approach).
- Record FIXMEs about the issues we don't fix while migrating.

# Things to do after the migration

**Note:** This might have to wait until after the next stable release.

* Drop old views (`app/views/webui`) and move `app/views/webui2/*` to `app/views/webui`.
* Remove old assets (`app/assets/{javascripts,stylesheets}/webui`, `app/assets/{images,icons}`).
* Replace all controller actions that are defined by webui2 controllers (`app/controllers/webui2`).
* Remove all webui2 toggles (`switch_to_webui2?` and `switch_to_webui2`).
* Find and remove helpers that are not used anymore (some are already tagged as `# bento_only`).
* Go through all feature tests marked as `skip_if_bootstrap`. Replace them by their equivalent in `spec/bootstrap/features` or implement it (if the test still makes sense for the new UI).
* Remove `no_switch` toggles (e.g. https://github.com/openSUSE/open-build-service/commit/720f0941a0f99238c7e22c622f43a48b892587f6).
* Remove `ui_namespace` method and cleanup rendering (explicit rendering can probably be dropped).
* Remove `is_bootstrap?` from all feature tests.
* Remove all webui mentions in ignore/config files of linters/tools: [haml-lint](https://github.com/openSUSE/open-build-service/blob/master/src/api/.haml-lint.yml), jshint ([0](https://github.com/openSUSE/open-build-service/blob/master/src/api/.jshintignore), [1](https://github.com/openSUSE/open-build-service/blob/master/.jshintignore)), rubocop ([regenerate todo file](https://github.com/openSUSE/open-build-service/blob/master/src/api/.rubocop_todo.yml), and [adapt mentions of webui2 to webui here](https://github.com/openSUSE/open-build-service/blob/d458cf61bf061f348f71017cf08496cc2b55f837/src/api/.rubocop.yml#L31))