This page describes, from a developer point of view, how [searching](https://build.opensuse.org/search) is performed.

## Indexing data

The definition of the indices can be found under the [app/indices/](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/indices) subdirectory.

We have two indices defined, one for projects and one for packages. Both have the same fields (defined with `indexes`) and the same attributes (defined with `has`). This allows us to perform searches with the same conditions, and retrieve results with mixed results (both projects and packages).

The indexing is done offline via [PopulateToSphinxJob](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/jobs/populate_to_sphinx_job.rb), this improves the search service error recovery.

## Searching

### Fields

The text search is performed over the `name`, `title` and `description` fields. By default, only the `name` field is used in the search.

### Attributes

The following attributes are used to perform searches:
* The `attrib_type_ids` Sphinx attribute: contains a list of OBS attribute types that this project/package has.
* The `issue_ids` Sphinx attribute: contains a list of OBS issues related to this project/package.

The rest of the Sphinx attributes (`linked_count`, `activity_index`, `linked_projects?`, `devel_packages?`, `last_package_updated_at`) are only used to provide a weight on the results, to present the results sorted. The weights are defined in the `search` method of the model [FullTextSearch](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/full_text_search.rb).

## Rebuild indices

In case a rebuild of the indices is necesary, this are the steps that should be done:
```
systemctl stop obs-sphinx.service
run_in_api rake ts:rebuild # This takes long
run_in_api rake ts:stop
systemctl start obs-sphinx.service
```
After upgrading to Thinking Sphinx 5.2.0 and setting `real_time_tidy` to true, a rebuild of the indices should not be needed any more to clean up real-time indices.

## Rebuild only one index

It could be useful to only re-index one particular index. This can be done without stopping the obs-sphinx systemd service. For example:
```
run_in_api rails ts:rt:index INDEX_FILTER=project_core INDEX_ONLY=true
```

## References

- [Thinking Sphinx - Indexing](https://freelancing-gods.com/thinking-sphinx/v5/indexing.html)
- [Thinking Sphinx Release 5.2.0](https://github.com/pat/thinking-sphinx/releases/tag/v5.2.0)
