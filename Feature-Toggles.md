We are using [feature toggles](https://martinfowler.com/bliki/FeatureToggle.html) with the `feature` gem to control availability of the various components we are currently working on. The application reads `config/features.yml` on boot and decides based on that whether or not to show the features. See the [gems documentation](https://github.com/mgsnova/feature) for more details.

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

### Your feature is finished and should be shipped in the next release
Depending on if your feature is interesting for the majority of instances we enable/disable it in [the defaults](https://github.com/openSUSE/open-build-service/blob/master/src/api/lib/feature_switch/obs_repository.rb) and for the production environment in `config/features.yml`. **Please note**: Not all features need to be toggle-able, this is a case by case decision.

## RPM package releases
The file `config/features.yml` is marked as [`config(noreplace`)](https://docs.fedoraproject.org/en-US/Fedora_Draft_Documentation/0.1/html/RPM_Guide/ch09s05s03.html) in our package so OBS admins can decide for themselves what features they want to expose to their users. Because we never touch this file from the package we have [the general defaults](https://github.com/openSUSE/open-build-service/blob/master/src/api/lib/feature_switch/obs_repository.rb) to enable things by default even if they don't have a key in the `feature.yml` file. 