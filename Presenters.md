## Problem

A view has a lot of logic, making its code harder to understand.

## Solution

Extract logic from the view to a presenter located under [src/api/app/presenters](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/presenters). It's similar to a helper, but it tends to be larger. It's easy to test since it's a _plain old Ruby object (PORO)_.

## Details

Links:
- https://www.rubyguides.com/2019/09/rails-patterns-presenter-service/
- http://blog.jayfields.com/2007/03/rails-presenter-pattern.html