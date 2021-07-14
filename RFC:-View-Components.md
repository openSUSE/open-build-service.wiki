Approved by:
@danidoni

## Problem

A partial with questionable code quality. It is perhaps complex, huge and/or quite similar to another partial. It's unclear what data it needs since it doesn't have a clear interface. On top of this, it is probably barely tested and even if it is, it's only through slow integration tests of pages in which it is used.

## Solution

Replace the partial by a view component located under [src/api/app/components](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/components). View components are _plain old Ruby objects (PORO)_. It makes them reusable, easy to test through unit tests, encapsulated and they have a clear interface defined by their `initialize` method. Replacing pretty much any partial by a view component is beneficial, unless a partial is really, really simple. The question then arises: ~Why is it even a partial if it's super simple~ because maybe it's simple, but used in different areas and you want to avoid repetition? (VP)

## Details
 
### Conventions

- All view components must inherit from `ApplicationComponent`. This parent class has methods to prevent potential errors in common scenarios when using view components.
- View component names end with `Component`.
- Name view components after what they render, not what they accept. (_Example: `AvatarComponent` instead of `UserComponent` if the view component is rendering the avatar of a user._)

### Specs

Specs of view components are located under [src/api/app/spec/components](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/spec/components). They are typical unit tests with a few extra methods and [Capybara](https://github.com/teamcapybara/capybara) matchers like `have_text`, `have_css` (and much more) are available.

Specs can be split in two common scenarios:
1. A single expectation

As you can see in the code below, the view component is rendered with `render_inline(...).to_html()`. We use the `have_text` matcher from [Capybara](https://github.com/teamcapybara/capybara) to verify the result of the rendering.

```ruby
require 'rails_helper'

RSpec.describe ExampleComponent, type: :component do
  context 'for anonymous user' do
    it do
      expect(render_inline(described_class.new(title: 'Everything is fine')).to_html).to have_text('Everything is fine')
    end
  end
end
```

2. Multiple expectations

The view component is rendered with `render_inline(...).to_html` once in a `before` block to avoid wasting time by rendering it multiple times. Verifying the result of the rendering is done with `rendered_component` and using the `have_text` matcher from [Capybara](https://github.com/teamcapybara/capybara). This view component is dealing with authorization, so testing how it renders based on the current user is definitely important. This is easily done by setting `User.session = create(:admin_user)` in a `before` block as you can see below.

```ruby
require 'rails_helper'

RSpec.describe ExampleComponent, type: :component do
  context 'for admin user' do
    before do
      User.session = create(:admin_user)
      render_inline(described_class.new(title: 'Everything is fine for an admin')).to_html
    end

    it do
      expect(rendered_component).to have_text('Everything is fine for an admin')
    end

    it do
      expect(rendered_component).to have_text('Delete this example?')
    end
  end
end
```


### How to Preview View Components in Your Browser

Previews of view components are located under [src/api/app/spec/components/previews](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/spec/components/previews). They are visible at https://$HOST:$PORT/rails/view_components/$COMPONENT_NAME/$METHOD_NAME.

### How to Use Helpers in View Components

To use [helpers](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/helpers) in view components, use the `helpers` proxy. So if you have a helper method named `user_icon`, use it inside a view component with `helpers.user_icon`.

### Authorization inside View Components with Pundit

To authorize users inside view components or their [Haml](https://haml.info/) template, use the `policy` method provided by `ApplicationComponent`. It is exactly the same as the `policy` method you already know from [Pundit](https://github.com/varvet/pundit). Beside the argument provided to the `policy` method, nothing should change when migrating authorization code from a partial to a view component.

For example, to check if the current user can create the package `my_package`, do `policy(my_package).create?`.

## Links

- Official documentation: https://viewcomponent.org/