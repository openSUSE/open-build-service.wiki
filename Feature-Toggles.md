We are using [feature toggles](https://martinfowler.com/bliki/FeatureToggle.html) with the [flipper](https://github.com/jnunemaker/flipper) gem to control availability of the various components. The application reads `config/features.yml` on boot and decides based on that whether or not to show the features. See the [gems documentation](https://github.com/jnunemaker/flipper/blob/master/README.md) for more details.

## Toggle Types
We are making use of two different types of toggles in our application

### Release toggles
Release toggles hide in-progress features from our users. They are supposed to go away once we declare a feature to be "stable". Usually they are accompanied by a feature release like a blog post, documentation updates, other marketing or maybe even a full OBS version release!

### OPS toggles
Operations toggles are for finished features that might not be interesting for everybody. For instance distribution specific workflows, features that would use many resources or things like that. Which feature needs to be toggle-able is a case by case decision.

## Workflow
Features usually go through different phases (new->beta->released). There are different things you should do for each of those phases.

### Your feature is new and currently unusable
Instead of development branches we make use of feature toggles to hide *in progress* code paths.

1. we **disable** the feature for the production/beta/test environment in `config/features.yml`
2. we **enable** the feature switch for development environment in `config/features.yml`

and then put the code behind the switch, e.g.

```ruby
Feature.with(:feature_name) do
  # code
end
```

### You want to test your feature additionally to the defaults
**This is still to be discussed!** The first idea we had is to run the test suite once with production and once with test environment in `config/features.yml`.

### You want real people to test your feature
Enable the feature switch for the beta environment in `config/features.yml` to expose it to our [beta users](https://openbuildservice.org/2018/10/04/the-beta-program/).

### Your feature is finished and should be toggle-able
If your feature is **not** interesting for the majority of instances we disable it in [the defaults](https://github.com/openSUSE/open-build-service/blob/master/src/api/lib/feature_switch/obs_repository.rb) and for the production environment in `config/features.yml` (the OPS toggle).

### Your feature is finished and shouldn't be toggle-able
Move it your code out of the `Feature.with(:feature_name)` block and remove all feature configuration about it from `config/features.yml`.

## RPM package releases
The file `config/features.yml` is marked as [`config(noreplace`)](https://docs.fedoraproject.org/en-US/Fedora_Draft_Documentation/0.1/html/RPM_Guide/ch09s05s03.html) in our package so OBS admins can decide for themselves what features they want to expose to their users. Because we never touch this file from the package we have [the general defaults](https://github.com/openSUSE/open-build-service/blob/master/src/api/lib/feature_switch/obs_repository.rb) to enable things by default even if they don't have a key in the `feature.yml` file. 