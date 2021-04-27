This is developer documentation about the different types of "links" that exist in the OBS

## Interconnect Link
The OBS to OBS link. If a `Project` has the attribute `remoteurl` it acts as an read only interface to the OBS API behind this URL.

Example:
```ruby
[1] pry(main)> Project.find_by(name: 'openSUSE.org').remoteurl
=> "https://api.opensuse.org/public"
```
### Remote Projects
Remote projects are projects that are a sub-project of an interconnect link.

##### Pitfalls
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

You can create sub-projects of interconnect links which will turn those into "real" projects.

```ruby
[1] pry(main)> include FactoryBot::Syntax::Methods
[2] pry(main)> create(:project, name: 'openSUSE.org:home:hennevogel')
=> #<Project:0x000055c5ada97c20
 id: 11,
 name: "openSUSE.org:home:hennevogel",
 title: "Infinite Jest",
 description: nil,
 created_at: Tue, 27 Apr 2021 15:39:40 UTC +00:00,
 updated_at: Tue, 27 Apr 2021 15:39:40 UTC +00:00,
 remoteurl: nil,
 remoteproject: nil,
 develproject_id: nil,
 delta: true,
 kind: "standard",
 url: nil,
 required_checks: [],
 staging_workflow_id: nil>
[3] pry(main)> Project.get_by_name('openSUSE.org:home').class.name
=> "String"
[4] pry(main)> Project.get_by_name('openSUSE.org:home:hennevogel').class.name
=> "Project"
[5] pry(main)> Project.get_by_name('openSUSE.org:home:dmarcoux').class.name
=> "String"
```

## Project Links
A project-link is a `Project` that has a `LinkedProject` associated. This association points to the project this `Project` gets its packages from.

### Pitfalls
Instantiating a `Package` will follow project-links by default. That means that the `Package` object you get might have a different `Project` associated with it then the `Project` you used for instantiation.

```ruby
[1] pry(main)> Package.get_by_project_and_name('openSUSE:Factory:Staging:O', 'aaa_base').project.name
=> "openSUSE:Factory:Rings:0-Bootstrap"
```

## Package Links
A package link is a `Package` that has a `PackageKind` with the attribute `kind: 'link'` associated. This association is created as soon as the package has a file called `_link` in it's sources. Package links get their sources from the package they link to.

### Pitfalls
There is no association between the two package objects. The package it links to might not even be an object on our instance (see remote projects). There is `Package.linkinfo` however, this method will tell you the project and name this `Package` gets its sources from.

## Package Branches
Package branches are package links that overload (part) of their sources.

