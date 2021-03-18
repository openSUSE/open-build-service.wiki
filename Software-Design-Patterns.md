This is an overview of the [software design patterns](https://en.wikipedia.org/wiki/Software_design_pattern) we make use of in the Ruby on Rails part of our code base.

## Service Objects
In the quest of reduce the complexity and size of controllers and models, we introduced long time ago services objects, which reside in `app/services`. 

References:
- https://github.com/infinum/rails-handbook/blob/master/Design%20Patterns/Service%20objects.md

## Query Objects
The idea is to extract complex SQL queries or scopes to it's own PORO class located under `app/queries`. Where we can better manage and test, removing some code which the implementation isn't so relevant to the models or controllers.

References:
- https://www.martinfowler.com/eaaCatalog/queryObject.html
- https://mkdev.me/en/posts/how-to-use-query-objects-to-refactor-rails-sql-queries
- https://github.com/infinum/rails-handbook/blob/master/Design%20Patterns/Query%20Objects.md

## Decorators
...

## Presenters
The idea is to extract logic from views. It can be seem as a helper, but better structured in testable ruby classes.

References:
- https://www.rubyguides.com/2019/09/rails-patterns-presenter-service/
- http://blog.jayfields.com/2007/03/rails-presenter-pattern.html