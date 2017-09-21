When you add or update a GEM in the the Gemfile/Gemfile.lock you also have to add/update the package in the [OBS:Server:Unstable](https://build.opensuse.org/project/show/OBS:Server:Unstable) project on the reference server. 
Here is a short description how to do that.

1. Add or update the ruby gem in [devel:languages:ruby:extensions](https://build.opensuse.org/project/show/devel:languages:ruby:extensions)
2. Create a branches:OBS:Server:Unstable subproject in your home
3. Copy the Project Config from OBS:Server:Unstable to your branch
4. Add project repository to the Meta, e.g.

   ```
   <path project="home:cbruckmayer:branches:OBS:Server:Unstable" repository="openSUSE_42.1"/>
   ```
5. Branch obs-server, OBS-Appliance from OBS:Server:Unstable, e.g.

  ```
  osc branch OBS:Server:Unstable obs-server home:cbruckmayer:branches:OBS:Server:Unstable
  ```
6. Adapt the _service file in obs-server

  ```
  <param name="url">{YOUR GITHUB OBS FORK}</param>
  <param name="revision">{YOUR GITHUB BRANCH}</param>
  ```
7. Branch the gem package from devel:languages:ruby:extensions to your branches:OBS:Server:Unstable e.g.

  ```
  osc branch devel:languages:ruby:extensions rubygem-railties-4_2 home:cbruckmayer:branches:OBS:Server:Unstable
  ```
8. Set the revision link to the to package version, e.g.
  
  ```
  osc setlinkrev home:cbruckmayer:branches:OBS:Server:Unstable rubygem-railties-4_2 -r 84412fe8e2937e9e8ed0916ef5e02fb3
  ```
9. Wait till obs-server package succeeded to build
10. Wait till OBS-Appliance-qcow2 package succeeded and test the image e.g. in Virtual Box

If everything works as expected, you can set the version in OBS:Server:Unstable (like in step 7)
