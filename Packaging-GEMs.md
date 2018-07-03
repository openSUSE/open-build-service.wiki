# Bots
We have several bots which help us to keep our dependencies up to date.

## Depfu
You will see many pull requests labeled with depfu. Depfu is a hosted service and continuously updates our dependencies one at a time and creates a pull request with all the info you need. The demolition squad is responsible of taking care of these pull requests. More information can be found here: https://depfu.com/

## Factory auto bot
As we distribute OBS as an RPM package, we (currently) also package all Gems as RPM packages (see next section for information about packaging Gems). All packaged Gems are located in the [OBS:Server:Unstable](https://build.opensuse.org/project/show/OBS:Server:Unstable) project and are suffixed with ``rubygem-``. These packages are linked to [devel:languages:ruby:extensions](https://build.opensuse.org/project/show/devel:languages:ruby:extensions). [Coolo](https://github.com/coolo) is running the factory-auto bot which runs every hour and updates the Gem if a newer version is available. The home project of this bot is located here: https://build.opensuse.org/project/show/home:factory-auto:branches:devel:languages:ruby:extensions. This bot also accepts the open submit requests after 24 hours if the build was successfull. Of course you can also manually accept the submit request if needed.

## Depfu commenter
The depfu commenter bot is maintained by Christian and the code is located in the [obs-tools repository](https://github.com/openSUSE/obs-tools/tree/master/depfu). This bot checks every hour the open depfu pull requests and checks if the dependencies are already up to date in OBS and comments finally on this pull request. A typical comment looks like this:
```
Package haml_lint is already up to date in d:l:r:e (0.28.0), update link reference with osc setlinkrev OBS:Server:Unstable rubygem-haml_lint.

There is no submit request for jaro_winkler (1.5.1). If you recently accepted a submit request, the repository is probably not yet published!

Package rubocop is already up to date in d:l:r:e (0.57.1), update link reference with osc setlinkrev OBS:Server:Unstable rubygem-rubocop.

Package unicode-display_width is already up to date in O:S:U (1.4.0).
```

```d:l:r:e``` stands for the devel:languages:ruby:extensions project, ```O:S:U``` stands for OBS:Server:Unstable project. As you can see, there are several cases like nothing to do at all, just updating the link reference or package a gem.

# Packaging
Sometimes it is still necessary to package manually (e.g. when you add a new dependency which is not yet packaged). This section covers how to do it.

## Installing gem2rpm

In case that you don't have [gem2rpm](https://github.com/fedora-ruby/gem2rpm) installed, you can find an up to date version in [devel:languages:ruby](https://build.opensuse.org/package/show/devel:languages:ruby/rubygem-gem2rpm).

## Update an existing package

1. Branch the package you want to update and check it out via [osc](https://github.com/openSUSE/osc) and check it out.
   ```
     osc branch devel:languages:ruby:extensions rubygem-foo
     osc co home:YOU:branches:devel:languages:ruby:extensions/rubygem-foo
   ```

2. Fetch the new gem from [rubygems.org](https://rubygems.org/). If you want to get the newest version, you can run this command:
   ```
     gem2rpm --fetch foo
   ```

3. Add the new gem and remove the old one.
   ```
     rm foo-OLDVERSION.gem
     osc addremove
   ```

4. Update the spec file.
   ```
     gem2rpm foo-1.2.3.gem --config gem2rpm.yml > rubygem-foo.spec
   ```

5. Try a local build to see if it works
   ```
     osc build
   ```

6. Update the changelog. The upstream changelog can usually be found in the gem sources ('Source Code' link in rubygems.org).
   ```
     osc vc
   ```

7. Submit the changes to the server
   ```
     osc commit
   ```

8. Submit the updated package to devel:languages:ruby:extensions.
   ```
     osc submitrequest
   ```

   This can also be done in the webui by clicking the 'Submit package' link.

## Creating a new package

1. Setup a project branch of devel:languages:ruby:extensions.

   Each OBS project has it's own project configuration. To build our package against
   the right project conf, we need to branch from devel:languages:ruby:extensions first.
   This can be done with any existing package.
   ```
     osc branch devel:languages:ruby:extensions rubygem-aasm
   ```

2. Create a new package. The name should be rubygem-$gem_name.
   ```
     cd home:YOU:branches:devel:languages:ruby:extensions
     osc mkpac rubygem-foo
   ```

3. Follow the 'Patching an existing package' guide.

4. Ensure that the license of the GEM allows us to package and distribute the gem. Also make sure the license and all relevant metadata (eg. project url) appear in the spec file.

## Editing the spec file through gem2rpm

When working with gem2rpm, all changes of the spec file should be done via the gem2rpm configuration file. Usually this file is named gem2rpm.yml.

When packaging GEMs it might happen that you need to adjust the spec file, eg. to add missing dependencies or update the license. This short guide will show you how to do this.

1. Make sure there is a gem2rpm configuration file.

   Check the sources of your package. If there isn't a configuration file yet, copy it over:

   ```
     cp /usr/share/doc/packages/ruby$VERSION-rubygem-gem2rpm/gem2rpm.yml .
   ```

2. Enable the section you want to adjust and edit it.

   ```yaml
     :license:
       Apache
   ```

3. Update the spec file.

   ```
     gem2rpm foo-1.2.3.gem --config gem2rpm.yml > rubygem-foo.spec
   ```

## Upstream packaging guide

Further guides and in-depth information about anything around packaging can be found in the [openSUSE WIKI](https://en.opensuse.org/openSUSE:Packaging_Ruby#How_to_package_Ruby_gems_into_rpms).