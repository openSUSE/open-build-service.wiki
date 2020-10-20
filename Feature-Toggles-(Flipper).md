We are using [feature toggles](https://martinfowler.com/bliki/FeatureToggle.html) with the [flipper](https://github.com/jnunemaker/flipper) gem to control availability of the various components.

## Toggle Types
We are making use of two different types of toggles in our application

### Release toggles
Release toggles hide in-progress features from our users. They are supposed to go away once we declare a feature to be "stable". Usually they are accompanied by a feature release like a blog post, documentation updates, other marketing or maybe even a full OBS version release!

### OPS toggles
Operations toggles are for finished features that might not be interesting for everybody. For instance distribution specific workflows, features that would use many resources or things like that. Which feature needs to be toggle-able is a case by case decision. The toggles however are managed by the `config/options.yml` files and in our code like

```ruby
unless CONFIG['my_feature'] == :off
...
end
```

## Best Practices

- Keep features behind a toggle as small as possible. Small they are easier to handle and faster to go to rollout.

## Workflow
For us features usually go through different phases (new->beta->rollout->released). There are different things you should do for each of those phases.

The tool we use ([flipper](https://github.com/jnunemaker/flipper)) supports more sophisticated things and is easily extendable, please check the docu to get more information about to use it.

### Your feature is new and currently unusable
Instead of development branches, we make use of feature toggles to hide *in progress* code paths.
You can put the code behind the switch, e.g.

```ruby
Flipper.enabled?(:feature_name) do
 ...
end
```

Features are by default *off* in all environments. You can enable them on your instance by running this in your console.

```ruby
Flipper.enable(:my_feature)
```

### You want to test your feature additionally to the defaults
If you have a specific test for your new feature or you want to run an existing spec also with the feature enabled
simply enable it in a `before` block.

```ruby
describe '#add_globalrole' do
  before do
    Flipper[:my_feature].enable
  end
  
  it 'does something amazing with my feature enabled' do
    ...
  end
end
```

A good example is to look into this [spec](https://github.com/openSUSE/open-build-service/blob/master/src/api/spec/lib/feature_toggle/flipper_spec.rb)

### You want all OBS developers to see/test your feature
Extend the flipper initializer with something like

```ruby
if Rails.env.development?
  Flipper[:my_feature].enable unless Flipper[:my_feature].enabled?
end
```

### You want real people to test your feature
Bigger features should be first offered in [the beta program](https://openbuildservice.org/2018/10/04/the-beta-program/), so as soon as the users join the beta program, they will be able to test your feature and give you feedback before it goes live. For this you need to enable it for the `:beta` group on the production console of your instance

```ruby
Flipper.enable(:my_feature, :beta)
```

### You want to enable your feature, but not for everyone at once.
You might also want to avoid to release your big feature to all your users at once because of the support load or other concerns. For this, we have another group called `:rollout`. So once your feature is ready to roll out, you can move it from `:beta` to `:rollout`

```ruby
Flipper.disable(:my_feature, :beta)
Flipper.enable(:my_feature, :rollout)
```

and then change the `in_rollout` attribute for specific users. Like all the beta users.

```ruby
User.where(in_beta: true).in_batches.update_all(in_rollout: true)
```

### Your feature is finished/rolled out to everybody
Remove the feature toggle from the code.

### List feature toggles

Connect to the database with the `mysql` command, then `use my_database_name` and run the SQL query: `select * from flipper_features`

This will list all feature toggles which can be used in the code.

### List feature gates

Connect to the database with the `mysql` command, then `use my_database_name` and run the SQL query: `select * from flipper_gates`

This will list all feature gates which tells us which features are toggled for which users/groups.

### Feature Toggles Planning


| Feature Name           | Enabled at   | Rolled out at | Description  |
| -------------          | ----------   | -----           | ----- |
| bootstrap              | Dec. 2018    | Jul. 2019       |    Migrate the whole UI to Bootstrap. |
| responsive_ux          | 27/01/2020   |                 | Redesign of the layout, including typography, new navigation structure and redesign of Build Results and Sponsor sections, among others.  |
| notifications_redesign | 10/08/2020   |                 | Introducing notifications page. |
| user_profile_redesign  | 21/10/2020   |                 | User profile page redesign. |

## RPM package releases
We don't do any specific configuration on the RPM package other than the defaults. So no beta or roll-out features are going to be configured in the RPM package.
