Concentrate the core logic of a request operation into a separate class which resides under [src/api/app/services](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/services).

#### Problem
You have a complex set of operations that need to be executed in a sequence synchronously or asynchronously.

#### Solution
Read more [here](http://brewhouse.io/blog/2014/04/30/gourmet-service-objects.html).
_Note_: Services can easily become a code smell if not handled properly. If you find yourself with a service that has too many methods and/or becomes generally unreadable and hard to understand, you might have to find a [bounded context](https://blog.carbonfive.com/bring-clarity-to-your-monolith-with-bounded-contexts/) or use one of the design patterns mentioned in this chapter.