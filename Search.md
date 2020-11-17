This page describes, from a developer point of view, how [searching](https://build.opensuse.org/search) is performed.

## Indexing data

The definition of the indices can be found under the [app/indices/](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/indices) subdirectory.

We have two indices defined, one for projects and one for packages. Both have the same fields (defined with `indexes`) and the same attributes (defined with `has`). This allows us to perform searches with the same conditions, and retrieve results with mixed results (both projects and packages).

## Performing a search in the UI

## References

- [Thinking Sphinx - Indexing](https://freelancing-gods.com/thinking-sphinx/v5/indexing.html)