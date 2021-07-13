:construction: This is a work in progress :construction:

## Problem

A partial with questionable code quality. It is perhaps complex, huge and/or quite similar to another partial. It's unclear what data it needs since it doesn't have a clear interface. On top of this, it is probably barely tested and even if it is, it's only through slow integration tests of pages in which it is used.

## Solution

Replace the partial by a view component located under [src/api/app/components](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/components). View components are _plain old Ruby objects (PORO)_. It makes them reusable, easy to test through unit tests, encapsulated and they have a clear interface defined by their `initialize` method. Replacing pretty much any partial by a view component is beneficial, unless a partial is really, really simple. The question then arises: Why is it even a partial?

## Details
 
### Conventions

- All view components must inherit from `ApplicationComponent`. This parent class has commonly used methods to prevent potential errors when using view components.
- View component names end with `Component`.
- Name view components for what they render, not what they accept. (`AvatarComponent` instead of `UserComponent`)

### Specs

Specs of view components are located under [src/api/app/spec/components](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/spec/components).

### How to Preview View Components in Your Browser

Previews of view components are located under [src/api/app/spec/components/previews](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/spec/components/previews). They are visible at https://$HOST:$PORT/rails/view_components/$COMPONENT_NAME/$METHOD_NAME.

### How to Use Helpers in View Components

To use [helpers](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/helpers) in view components, use the `helpers` proxy. So if you have a helper method named `user_icon`, use it inside a view component with `helpers.user_icon`.

### Authorization inside View Components with Pundit

To authorize users in view components, use the `policy` method provided by `ApplicationComponent`. Inside the view component or its HAML template, authorization is as simple as doing `policy(my_package).create?`. In this example, it checks if the current user can create the package `my_package`.

## Links

- Official documentation: https://viewcomponent.org/