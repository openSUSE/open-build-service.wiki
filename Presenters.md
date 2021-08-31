:warning: **Presenters are retired in favor of [view components](https://github.com/openSUSE/open-build-service/wiki/View-Components)** :warning:

_Presenters and view components are really similar, but the template code (Haml) is testable in view components and not in presenters. View components are also tightly coupled to their template code unlike presenters which are often using a partial. This makes view components easier to maintain. If presenters don't need any template code, they should be helpers._

_Having design patterns which are too similar is confusing. This is why retiring presenters in favor of view components is beneficial. This wiki page will be deleted once all presenters have been migrated._

---

## Problem

A view has a lot of logic, making its code harder to understand.

## Solution

Extract logic from the view to a presenter located under [src/api/app/presenters](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/presenters). It's similar to a helper, but it tends to be larger. It's easy to test since it's a _plain old Ruby object (PORO)_.

## Details

Links:
- https://www.rubyguides.com/2019/09/rails-patterns-presenter-service/
- http://blog.jayfields.com/2007/03/rails-presenter-pattern.html