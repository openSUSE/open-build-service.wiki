- [Using next_rails... or How to Stay Sane While Upgrading Rails to the Next Major/Minor Version](#using-next_rails-or-how-to-stay-sane-while-upgrading-rails-to-the-next-majorminor-version)
- [Choosing a bundle](#choosing-a-bundle )
- [Choosing gems to install](#choosing-gems-to-install)
- [Choosing code to run](#choosing-code-to-run)
- [Choosing CI Jobs to run](#choosing-ci-jobs-to-run)
- [How to get to a usable new Rails version](#how-to-get-to-a-usable-new-rails-version)

## Using next_rails... or How to Stay Sane While Upgrading Rails to the Next Major/Minor Version

With the help of [next_rails](https://github.com/fastruby/next_rails), a toolkit to upgrade Rails application, we can easily upgrade Rails to the next major/minor version. In Rails version upgrades, issues often arise due to removal of deprecated Rails features and similar. Instead of addressing issues in a single GIANT pull request, all of the below allow us to do so in multiple small pull requests until the Rails upgrade is in a usable state without affecting the current Rails version. It makes the whole upgrade upgrade easier to review and more approachable.

## Choosing a bundle 

`next_rails` allows us to boot our app against two dependency bundles. Our current bundle (`Gemfile` + `Gemfile.lock`) and a bundle for the *next* Ruby on Rails version (`Gemfile.next` + `Gemfile.next.lock`). If you prefix any `bundler` command with `next` then it's using the bundle for the next Ruby on Rails version. Like...

- `next bundle install`
- `next bundle exec rails c`

## Choosing gems to install

Inside our `Gemfile` you can use the `next?` method to distinguish between bundles. Like `Gemfile` contains by default this:

```ruby
if next?
  gem 'rails', '~> 8.0.0'
else
  gem 'rails', '~> ~> 7.2.0'
end
```

If we are using the bundle for the next Ruby on Rails version we install the `rails` GEM with the version 8.0.0 (or similar), if we are using our normal bundle it's using the version 7.2.0 (or similar).

This way you can add different gems to one bundle without affecting the other.

## Choosing code to run

We have a module ([`RailsVersion`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/lib/rails_version.rb) that you use to guard code to run only with the current Rails version. Like

```ruby
if RailsVersion.is_7_2?
  # code for Rails 7.2
else
  # Rails 8.x code that would break with Rails 7.2
end
```

This way you can add different code for each bundle without affecting the other.

## Choosing CI jobs to run

By default our CI does not run jobs with the next Ruby on Rails version.

If your PR comes from a **upstream** branch that starts with the string `next_rails-` then our CI will run... 

- next_rails-linters: `rubocop`, `haml_lint`, `database_consistency` etc.
- next_rails-rspec: all `rspec` spec
- next_rails-minitest: all `minitest` tests

with the bundle for the next Ruby on Rails version.

Those CI jobs are **NOT** required to be green to get merged.

## How to get to a usable new Rails version

### Updating the bundle

Usually you start with getting the bundle for the next Rails version updated. 

1. Create a branch: `git checkout -b next_rails-bundle-update`
1. Start the dev-env: `docker compose run --rm frontend /bin/bash -l`
1. Install `next_rails`: `sudo gem install --no-format-executable next_rails`
1. Make sure to [choose the right gems to install](#choosing-gems-to-install)
1. Install the bundle: `next bundle install`
1. Commit changes: `git add -A; git commit -av -m 'Updated Gemfile.next.lock'`
1. Push branch upstream: `git push upstream next_rails-bundle-update`
1. Create the PR and get it merged (example [#19867](https://github.com/openSUSE/open-build-service/pull/19867))

That PR will most likely already show you a bunch of failing `next_rails...` CI jobs, that's fine as they are not required to be green.

### Make `next_rails...` CI jobs turn green without breaking the usual CI jobs.

1. Create another branch: `git checkout -b next_rails-fix-rubocop`
1. Start the dev-env: `docker compose run --rm frontend /bin/bash -l`
1. Install `next_rails`: `sudo gem install --no-format-executable next_rails`
1. Fix the CI error using the methods above
1. Push branch upstream: `git push upstream next_rails-fix-rubocop`
1. Create the PR and get it merged

Repeat until the `next_rails...` CI jobs turn green.

### Make the new Rails version the default

Once those `next_rails...` jobs are green you can make the new bundle the default in `Gemfile`

```ruby
if next?
  gem 'rails', '~> 9.0.0'
else
  gem 'rails', '~> ~> 8.0.0'
  gem 'foo'
  gem 'bar'
end
```

Drop all code guarded by `RailsVersion.is_7_2?` and change [`RailsVersion`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/lib/rails_version.rb) to point to the current version. Submit this as PR, get it merged and we are on the new Rails version by default.
