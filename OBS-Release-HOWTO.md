# How do we release?

### On github

1. Commit the changes to the git version branch
1. Add a new ReleaseNotes-$VERSION file in the root of the git version branch
1. git tag -a $VERSION
1. git push upstream $VERSION --tags

### On the OBS project OBS:Server:$VERSION

1. Disable publishing for the whole project

### Inside the OBS package OBS:Server:$VERSION/obs-server

1. Change the versionformat inside the _service file to $VERSION
1. `osc service disabledrun`
1. delete the old tarball
1. `osc vc obs-server.changes` and paste the ReleaseNotes-$VERSION file
1. `osc addremove`
1. `osc ci`
1. Watch the package obs-server to succeed for all distributions

### Inside the OBS package OBS:Server:$VERSION/OBS-Appliance

1. Set the version tag inside the OBS-Appliance.kiwi file to $VERSION

### Test!!!

1. `osc co OBS-Appliance-vmdk`
    * (If you use VirtualBox, use vdi format from OBS 2.7 on!)
1. `osc getbinaries images`
1. Start the .vmdk / .vdi file in Virtual box
    * Test that apache & buildservice starts automatically
    * Test your changes work and have not introduced any regression
        * e.g. create an Interconnect to openSUSE.org, 
        * Create `Admin:home` project, 
        * Branch from Interconnect openSUSE.org: openSUSE:Tools/build package
        * Add build targets to the project and watch package build

### On the OBS project OBS:Server:$VERSION

1. Enable publishing for the whole project

### In the public mailing list / on the blog

1. At least write a mail [like this](http://lists.opensuse.org/opensuse-buildservice/2015-10/msg00016.html) to our [public mailing list](http://lists.opensuse.org/opensuse-buildservice/).
1. For bigger release we also publish an announcement on our [blog](http://openbuildservice.org/blog/).