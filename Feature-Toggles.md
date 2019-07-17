We are using [feature toggles](https://martinfowler.com/bliki/FeatureToggle.html) with the [flipper](https://github.com/jnunemaker/flipper) gem to control availability of the various components.

## Toggle Types
We are making use of two different types of toggles in our application

### Release toggles
Release toggles hide in-progress features from our users. They are supposed to go away once we declare a feature to be "stable". Usually they are accompanied by a feature release like a blog post, documentation updates, other marketing or maybe even a full OBS version release!

### OPS toggles
Operations toggles are for finished features that might not be interesting for everybody. For instance distribution specific workflows, features that would use many resources or things like that. Which feature needs to be toggle-able is a case by case decision. This toggles however are managed by the `config/options.yml` and aren't covered in this document. 

## Workflow
Features usually go through different phases (new->beta->released). There are different things you should do for each of those phases.

### Your feature is new and currently unusable
Instead of development branches we make use of feature toggles to hide *in progress* code paths.


and then put the code behind the switch, e.g.


```ruby
Flipper.enabled?(:feature_name) do
 ...
end
```

or 

```ruby

Flipper.enabled?(feature, user)

```
depending how its being used (globally enabled or user related features). Those checks could be done in the controller or views depending on the feature being tested. 

Please check the [flipper documentation](https://github.com/jnunemaker/flipper) and the [following initializer](https://github.com/openSUSE/open-build-service/blob/master/src/api/config/initializers/flipper.rb) to get more information about how to use it and how we are using it.


### You want to test your feature additionally to the defaults
To test the features, a good example is to look into this [spec](https://github.com/openSUSE/open-build-service/blob/master/src/api/spec/lib/feature_toggle/flipper_spec.rb)

### You want real people to test your feature
Normally a feature will be first offered in the beta program, so as soon as the users join the beta program, they will be able to test your feature and give you feedback before the feature roll-out. Note that in this period (beta phase), the feature is toggleable (which means, the users can join and leave the beta program whenever they want) 

### Your feature is finished and shouldn't be toggle-able
After this point of time, the feature will be in the roll-out phase. In this phase all users are going to be migrated to the roll-out group and the feature won't be toggleable anymore.


## RPM package releases
We don't do any specific configuration on the RPM package other than the defaults. So no beta or roll-out features are going to be configured in the RPM package.
