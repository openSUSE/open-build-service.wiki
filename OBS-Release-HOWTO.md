# How do we release?

**On github:**
* Commit the changes to the git version branch
* Add a new ReleaseNotes-$VERSION file in the root of the git version branch
* git tag -a $VERSION
* git push upstream $VERSION --tags

**On the OBS project OBS:Server:$VERSION**
* Disable publishing for the whole project

**Inside the OBS package OBS:Server:$VERSION/obs-server**
* Change the versionformat inside the _service file to $VERSION
* osc service disabledrun
* delete the old tarball
* osc vc obs-server.changes and paste the ReleaseNotes-$VERSION file
* osc addremove
* osc ci
* Watch the package obs-server to succeed for all distributions

**Inside the OBS package OBS:Server:$VERSION/OBS-Appliance**
* Set the version tag inside the OBS-Appliance.kiwi file to $VERSION

**Test!!!**
* osc co OBS-Appliance-vmdk
* (If you use VirtualBox, use vdi format from OBS 2.7 on!)
* osc getbinaries images
* Start the .vmdk / .vdi file in Virtual box
* Test that apache & buildservice starts automatically
* Test your changes work and have not introduced any regression
* e.g. create an Interconnect to openSUSE.org, 
* Create Admin:home project, 
* Branch from Interconnect openSUSE.org: openSUSE:Tools/build package
* Add build targets to the project and watch package build

**On the OBS project OBS:Server:$VERSION**
* Enable publishing for the whole project

**In the public mailing list / on the blog**
* At least write a mail ([http://lists.opensuse.org/opensuse-buildservice/2015-10/msg00016.html like this]) to our [http://lists.opensuse.org/opensuse-buildservice/ public mailing list].
* For bigger release we also publish an announcement on our [http://openbuildservice.org/blog/ blog]
