# How do we do minor releases?
This is a documentation about updating OBS from X.X.X to X.X.Y (so let's say from 2.8.**0** to 2.8.**1**).

For the rest of this document:
* `$VERSION`: refers to 2.8
* `$NEW_MINOR_VERSION`: refers to 2.8.1
### Collect patches for new release

1. Commit the changes to the git version branch.
1. Add a `ReleaseNotes-$NEW_MINOR_VERSION` file in the root of the git repository.
1. Mention any important change / bug fix made since the last release in the release notes file.

### Update obs-server package
1. Check out the obs-server package `OBS:Server:$VERSION:Staging`:

    ```bash
    osc co OBS:Server:$VERSION:Staging obs-server
    ```

1. Change the `versionformat` inside the `_service` file to `$NEW_MINOR_VERSION` (e.g. 2.8.1). Leave the `revision` value as the branch name (e.g. 2.8):

    ```xml
    <service name="obs_scm" mode="disabled">
      <param name="versionformat">$NEW_MINOR_VERSION</param>
      <param name="revision">2.8</param>
      ...
    </service>
    ```
1. `osc service disabledrun` to run locally the disabled services: `obs_scm` and `bundle_gems`.
1. `osc vc obs-server.changes` and paste the `ReleaseNotes-$NEW_MINOR_VERSION` file.
1. `osc addremove`.
1. `osc ci`.
1. Watch the package `obs-server` to succeed for all distributions.

### Inside the package OBS:Server:$VERSION/OBS-Appliance

1. Set the version tag inside the `OBS-Appliance.kiwi` file to `$NEW_MINOR_VERSION`:

    ```
    <version>$NEW_MINOR_VERSION</version>
    ```
### Test the new release with openQA

`OBS:Server:$VERSION:Staging` appliances are automatically tested by [openQA](https://openqa.opensuse.org/parent_group_overview/7). Make sure the tests succeed!

### Test the new release manually (optional as it is already done in the openQA tests)

1. `osc co OBS-Appliance-vmdk`
    * (If you use VirtualBox, use vdi format from OBS 2.7 on!)
1. `osc getbinaries images`
1. Start the .vmdk / .vdi file in Virtual box:
    * NOTE: if you use `VirtualBox` remember to configure your network as `Bridged Adapter`.
    * Test that apache & buildservice starts automatically.
    * Test your changes work and have not introduced any regression:
        * Create an Interconnect to openSUSE.org.
        * Create the `Admin:home` project.
        * Branch from Interconnect `openSUSE.org:openSUSE:Tools/build` package.
        * Add build targets to the project and watch package build.

### Release the packages

1. Release the staging project with `osc release OBS:Server:$VERSION:Staging`:
   * Wait until the staging project gets released.
1. Write a mail [like this](http://lists.opensuse.org/opensuse-buildservice/2015-10/msg00016.html) to our [public mailing list](http://lists.opensuse.org/opensuse-buildservice/).
1. Tag the released code:

    ```bash
    git fetch upstream
    git checkout upstream/$VERSION
    git tag -a $NEW_MINOR_VERSION
    git push upstream $NEW_MINOR_VERSION
    ```