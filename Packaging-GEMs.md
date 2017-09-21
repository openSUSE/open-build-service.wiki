# Introduction

Our deployed OBS instance as well as our OBS releases are based on the [RPM](http://rpm.org/) package format. For that to work we re-package all our GEMs via RPM.

For [build.opensuse.org](https://build.opensuse.org/) and our Unstable release this happens in [OBS:Server:Unstable](https://build.opensuse.org/project/show/OBS:Server:Unstable).

Our OBS releases are packaged in [OBS:Server:2.8:Staging](https://build.opensuse.org/project/show/OBS:Server:2.8:Staging).

# The general setup

All our packaged GEMs are branched from [devel:languages:ruby:extensions](https://build.opensuse.org/project/show/devel:languages:ruby:extensions).

# Installing gem2rpm

In case that you don't have [gem2rpm](https://github.com/fedora-ruby/gem2rpm) installed, you can find an up to date version in [devel:languages:ruby](https://build.opensuse.org/package/show/devel:languages:ruby/rubygem-gem2rpm).

# Patching an existing package

1. Branch the package you want to patch and check it out via [osc](https://github.com/openSUSE/osc).
   ```
     osc branch devel:languages:ruby:extensions rubygem-foo my_private_project
     osc co my_private_project rubygem-foo
   ```

2. Fetch the new gem from [rubygems.org](https://rubygems.org/). If you want to get the newest version, you can run this command:
   ```
     gem2rpm fetch foo
   ```

3. Add the new gem and remove the old one.
   ```
     osc add foo-1.2.3.gem
     osc rm foo-1.2.2.gem
   ```

4. Update the spec file.
   ```
     gem2rpm foo-1.2.3.gem --config gem2rpm.yml > rubygem-foo.spec
   ```

5. Update the changelog. The upstream changelog can usually be found in the gem sources ('Source Code' link in rubygems.org).
   ```
     osc vc
   ```

6. Commit the changes to build.opensuse.org.
   ```
     osc commit
   ```

7. Submit the patched package to devel:languages:ruby:extensions.
   ```
     osc sr
   ```

   This can also be done in the webui by clicking the 'Submit package' link.

# Creating a new package

1. Create a package in your local OBS project. The name should be rubygem-$gem_name.

2. Follow the 'Patching an existing package' guide.

   Before you generate the spec file in step 4, create a gem2rpm.yml file from our [gem2rpm template](https://github.com/openSUSE/open-build-service/wiki/gem2rpm.yml-template).

3. Ensure that the license of the GEM allows us to package and distribute the gem. Also make sure the 
 license and all relevant metadata (eg. project url) appear in the spec file.