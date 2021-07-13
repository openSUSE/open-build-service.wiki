:construction: This is a work in progress :construction:

## Problem

A partial with questionable code quality. It is perhaps complex, huge and/or quite similar to another partial. It's unclear what data it needs since it doesn't have a clear interface. On top of this, it is probably barely tested and even if it is, it's only through slow integration tests of pages in which it is used.

## Solution

Replace the partial by a view component located under [src/api/app/components](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/components). View components are _plain old Ruby objects (PORO)_. It makes them reusable, easy to test through unit tests, encapsulated and they have a clear interface defined by their `initialize` method. Replacing pretty much any partial by a view component is beneficial, unless a partial is really, really simple. The question then arises: Why is it even a partial?

## Details
 
### Parent Class - ApplicationComponent

TODO: All view components must inherit from `ApplicationComponent` since it is setting up

### Specs

Specs of view components are located under [src/api/app/spec/components](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/spec/components).

### How to Preview View Components in Your Browser

TODO: Previews of view components are located under [src/api/app/spec/components/previews](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/spec/components/previews).

### How to Use Helpers in View Components

To use [helpers](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/helpers) in view components, use the `helpers` proxy. So if you have a helper method named `user_icon`, use it inside a view component with `helpers.user_icon`.

### Authorization inside View Components with Pundit

TODO: Explain `policy_user` method from `ApplicationComponent` and why some view components need to have this instance variable in their `initialize` method

## Links

- Official documentation: https://viewcomponent.org/