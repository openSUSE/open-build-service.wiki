We are using [feature toggles](https://martinfowler.com/bliki/FeatureToggle.html) with the [flipper](https://github.com/jnunemaker/flipper) gem to control availability of the various components.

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

depending how its being used (global Features or user specific features)

### You want to test your feature additionally to the defaults
To test the features, a good example is to look into this [spec](https://github.com/openSUSE/open-build-service/blob/master/src/api/spec/lib/feature_toggle/flipper_spec.rb)

### You want real people to test your feature
**This is still to be discussed!** 

### Your feature is finished and should be toggle-able
**This is still to be discussed!** 


### Your feature is finished and shouldn't be toggle-able
**This is still to be discussed!** 

## RPM package releases
**This is still to be discussed!** 
