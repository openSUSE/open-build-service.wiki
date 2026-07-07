## Problem

You have a complex set of operations that need to be executed in a sequence synchronously or asynchronously.

## Solution

Concentrate the core logic of a request operation into a service class which resides under [src/api/app/services](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/services).

## Details

Services can easily become a code smell if not handled properly. If you find yourself with a service that has too many methods and/or becomes generally unreadable and hard to understand, you might have to find a [bounded context](https://blog.carbonfive.com/bring-clarity-to-your-monolith-with-bounded-contexts/) or use one of the design patterns mentioned in that article.

## Implementation

- Each service should do only one thing.
- Name a service after what they do: if a service creates event subscriptions, then `EventSubscriptionCreator` would be a good name.
- The main entry point for a service is the `call` method, with no parameters. All parameters should come via the constructor.
- Use result object pattern via resonad gem to get errors from the object without the need for raising exceptions.

Links:
- http://brewhouse.io/blog/2014/04/30/gourmet-service-objects.html
- https://blog.appsignal.com/2020/06/17/using-service-objects-in-ruby-on-rails.html
- https://www.rubypigeon.com/posts/result-objects-errors-without-exceptions/