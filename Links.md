This is developer documentation about the different types of "links" that exist in the OBS

## Interconnect Link
The OBS to OBS link. If a `Project` has the attribute `remoteurl` it acts as an read only interface to the OBS API behind this URL.

Example:
```ruby
[1] pry(main)> Project.find_by(name: 'openSUSE.org').remoteurl
=> "https://api.opensuse.org/public"
```
## Remote Projects
Remote projects are projects that are a sub-project of an interconnect link.

### Pitfalls
If you try to instantiate a `Project` from an interconnect you will get a string and not an object.

```ruby
[1] pry(main)> Project.get_by_name('home:Admin').class.name
=> "Project"
[2] pry(main)> Project.get_by_name('openSUSE.org:home:hennevogel').class.name
Found local project openSUSE.org for home:hennevogel with remoteurl https://api.opensuse.org/public
=> "String"
```

Remote projects are not checked for existence:

```ruby
[1] pry(main)> Project.get_by_name('openSUSE.org:I:dont:exist')
Found local project openSUSE.org for I:dont:exist with remoteurl https://api.opensuse.org/public
=> "openSUSE.org:I:dont:exist"
```

## Package Links


## Package Branches
## Project Links
