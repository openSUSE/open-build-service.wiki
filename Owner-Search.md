# Owner Search

The _Owner Search_ is returning owners of a given project/package. Owners are users/groups with the maintainers or bugowners roles in the given project/package. There are 5 `OwnerSearch` classes with `OwnerSearch::Base` being the parent of the 4 other children classes. They have different behaviors depending on the hash key-value pairs passed to their initializer. The key-value pairs with possible effects are `devel`, `attribute`, `limit`, `project` and `filter`. Other key-value pairs are ignored. See below how each class works.

## OwnerSearch::Assignee

Passing `devel` with a value of `'0'` or `'false'` to the initializer will not consider devel packages when searching for owners.

## OwnerSearch::Container

Passing `devel` with any value to the initializer doesn't have any effect on this class.

## OwnerSearch::Missing

Passing `devel` with any value to the initializer doesn't have any effect on this class.

## OwnerSearch::Owned 

Passing `devel` with any value to the initializer doesn't have any effect on this class.