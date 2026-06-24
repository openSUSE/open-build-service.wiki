- [Using next_rails... or How to Stay Sane While Upgrading Rails to the Next Major/Minor Version](#using-next_rails-or-how-to-stay-sane-while-upgrading-rails-to-the-next-majorminor-version)
- [Choosing a bundle](#choosing-a-bundle )
- [Choosing gems to install](#choosing-gems-to-install)
- [Choosing code to run](#choosing-code-to-run)
- [Choosing CI Jobs to run](#choosing-ci-jobs-to-run)
- [How to Keep Gemfile.next.lock Up-to-Date](#how-to-keep-gemfilenextlock-up-to-date)

## Using next_rails... or How to Stay Sane While Upgrading Rails to the Next Major/Minor Version

With the help of [next_rails](https://github.com/fastruby/next_rails), a toolkit to upgrade Rails application, we can easily upgrade Rails to the next major/minor version. In Rails version upgrades, issues are often arising due to upstream changes like the removal of deprecated features. Instead of addressing issues in a single GIANT pull request, all of the below allows us to do so in multiple small pull requests until the Rails upgrade is in a usable state without affecting the current Rails version. It makes the whole upgrade process easier to review and more approachable.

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

If your PR comes from a branch that starts with the string `next_rails-` then our CI will run... 

- next_rails-linters: `rubocop`, `haml_lint`, `database_consistency` etc.
- next_rails-rspec: all `rspec` spec
- next_rails-minitest: all `minitest` tests

with the bundle for the next Ruby on Rails version.

Those CI jobs are **NOT** required to be green to get merged.

## How to Keep Gemfile.next.lock Up-to-Date

The version of Rails and other gems tracked in `Gemfile.next.lock` have to be updated from time to time to follow the dependency updates happening on the default `Gemfile.lock`. This is how you can achieve this:

1. Overwrite `Gemfile.next.lock` with a copy of `Gemfile.lock`:
```
cp src/api/Gemfile.lock src/api/Gemfile.next.lock
```
2. Inside your development environment, update the Rails version:
```
next bundle update rails
```
3. Cache the new gems from `Gemfile.next.lock`:

_This is needed for the CI since we use `bundler install --local`._
```
next bundle cache
```
4. Commit and push the changes to an upstream branch with the `next_rails-` prefix, then submit a pull request.