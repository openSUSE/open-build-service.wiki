A collection of tips & tricks for our [rspec test suite](https://github.com/openSUSE/open-build-service/tree/master/src/api/spec).

## Mock a remote package link

Mock that a [`Package` is on a remote project-link](https://github.com/openSUSE/open-build-service/wiki/Links#instantiating-returns-nil) instead of re-creating the `Project` setup for this situation.

```ruby
before do
 allow(Package).to receive(:get_by_project_and_name).and_return(nil)
end
```

