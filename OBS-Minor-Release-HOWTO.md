# How do we do minor releases?

### Collect patches for new release

1. Commit the changes to the git version branch
1. Add a new ReleaseNotes-$VERSION file in the root of the git version branch
1. Mention any important change / bug fix made since the last release in the release notes

### Update obs-server package

1. Disable publishing for the whole project

    ```xml
    <project name="OBS:Server:$VERSION">
      <title>$VERSION version of the Open Build Service Server</title>
      <description>This is the maintained version $VERSION of OBS.</description>
      <person userid="$OBS_USER" role="bugowner"/>
      <person userid="$OBS_USER" role="maintainer"/>
      ...
      <publish>
        <disable/>
      </publish>
      ...
    </project>
    ```

1. Make a checkout of OBS:Server:$VERSION to have obs-server in your local

    ```bash
    osc co OBS:Server:$VERSION obs-server
    ```

1. Change the `versionformat` and `revision` inside the _service file to $VERSION

    ```xml
    <service name="obs_scm" mode="disabled">
      <param name="versionformat">$VERSION~pre.git%cd.%h</param>
      <param name="revision">$VERSION</param>
      ...
    </service>
    ```
1. `osc service disabledrun`
1. Delete the old tarball
1. `osc vc obs-server.changes` and paste the ReleaseNotes-$VERSION file
1. `osc addremove`
1. `osc ci`
1. Watch the package obs-server to succeed for all distributions

### Inside the OBS package OBS:Server:$VERSION/OBS-Appliance

1. Set the version tag inside the OBS-Appliance.kiwi file to $VERSION

    ```
    <version>$VERSION</version>
    ```

1. Set the version in the repository section inside the config.sh file with the correct $VERSION (Major release X.Y only)

    ```xml
    #======================================
    # Add Default Repositories
    #--------------------------------------
    zypper ar http://download.opensuse.org/distribution/leap/42.2/repo/oss/                  openSUSE:Leap:42.2
    ...
    zypper ar http://download.opensuse.org/repositories/OBS:/Server:/$VERSION/openSUSE_42.2/ OBS:Server:$VERSION
    ```

### Test the new release

1. `osc co OBS-Appliance-vmdk`
    * (If you use VirtualBox, use vdi format from OBS 2.7 on!)
1. `osc getbinaries images`
1. Start the .vmdk / .vdi file in Virtual box
    * NOTE: if you use `VirtualBox` remember to configure your network as `Bridged Adapter`
    * Test that apache & buildservice starts automatically
    * Test your changes work and have not introduced any regression
        * e.g. create an Interconnect to openSUSE.org,
        * Create `Admin:home` project,
        * Branch from Interconnect `openSUSE.org:openSUSE:Tools/build` package
        * Add build targets to the project and watch package build

### Release the packages

1. Enable publishing for the whole project (OBS:Server:$VERSION)
1. Write a mail [like this](http://lists.opensuse.org/opensuse-buildservice/2015-10/msg00016.html) to our [public mailing list](http://lists.opensuse.org/opensuse-buildservice/).
1. Tag the released code

    ```bash
    git tag -a $VERSION
    git push upstream $VERSION --tags
    ```

