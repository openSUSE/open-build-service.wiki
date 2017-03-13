# How do we release?

### On github

1. Commit the changes to the git version branch
1. Add a new ReleaseNotes-$VERSION file in the root of the git version branch
1. git tag -a $VERSION
1. git push upstream $VERSION --tags

### Create the project OBS:Server:$VERSION and modify meta file (Major release X.Y only)
1. Create the project 

    ```osc meta prj -e OBS:Server:$VERSION```

1. Modify the meta file adding the current version

    ```xml 
    <project name="OBS:Server:$VERSION">
      <title>$VERSION version of the Open Build Service Server</title>
      <description>This is the maintained version $VERSION of OBS.</description>
      <person userid="$OBS_USER" role="bugowner"/>
      <person userid="$OBS_USER" role="maintainer"/>
      ...
    </project>
    ```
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

1. Template of meta file
    ```xml
    <project name="OBS:Server:$VERSION">                                                                                                                                                                             
      <title>$VERSION version of the Open Build Service Server</title>                                                                                                                                               
      <description>This is the maintained version $VERSION of OBS.</description>                                                                                                                                     
      <person userid="$OBS_USER" role="bugowner"/>                                                                                                                                                                   
      <person userid="$OBS_USER" role="maintainer"/>                                                                                                                                                                 
      <build>                                                                                                                                                                                                        
        <enable/>                                                                                                                                                                                                    
      </build>                                                                                                                                                                                                       
      <publish>                                                                                                                                                                                                      
        <disable/>                                                                                                                                                                                                   
      </publish>                                                                                                                                                                                                     
      <debuginfo>                                                                                                                                                                                                    
        <enable/>                                                                                                                                                                                                    
      </debuginfo>                                                                                                                                                                                                   
      <repository name="xUbuntu_12.04">                                                                                                                                                                              
        <path project="Ubuntu:12.04" repository="standard"/>                                                                                                                                                         
        <arch>i586</arch>                                                                                                                                                                                            
        <arch>x86_64</arch>                                                                                                                                                                                          
      </repository>                                                                                                                                                                                                  
      <repository name="openSUSE_42.2">                                                                                                                                                                              
        <path project="openSUSE:Leap:42.2:Update" repository="standard"/>                                                                                                                                            
        <arch>x86_64</arch>                                                                                                                                                                                          
      </repository>                                                                                                                                                                                                  
      <repository name="openSUSE_42.1">                                                                                                                                                                              
        <path project="openSUSE:Leap:42.1:Update" repository="standard"/>                                                                                                                                            
        <arch>x86_64</arch>                                                                                                                                                                                          
      </repository>                                                                                                                                                                                                  
      <repository name="images" block="local">                                                                                                                                                                       
        <path project="OBS:Server:2.8" repository="openSUSE_42.2"/>                                                                                                                                                  
        <path project="openSUSE:Tools" repository="openSUSE_42.2"/>                                                                                                                                                  
        <path project="openSUSE:Leap:42.2:Update" repository="standard"/>                                                                                                                                            
        <arch>x86_64</arch>                                                                                                                                                                                          
      </repository>                                                                                                                                                                                                  
      <repository name="containment" block="local">                                                                                                                                                                  
        <path project="OBS:Server:2.8" repository="openSUSE_42.2"/>                                                                                                                                                  
        <path project="openSUSE:Tools" repository="openSUSE_42.2"/>                                                                                                                                                  
        <path project="openSUSE:Leap:42.2:Update" repository="standard"/>                                                                                                                                            
        <path project="openSUSE:Leap:42.2:NonFree" repository="standard"/>                                                                                                                                           
        <arch>x86_64</arch>                                                                                                                                                                                          
      </repository>                                                                                                                                                                                                  
      <repository name="SLE_12_SP2">                                                                                                                                                                                 
        <path project="openSUSE:Tools" repository="SLE_12_SP2"/>                                                                                                                                                     
        <path project="SUSE:SLE-12-SP2:Update" repository="standard"/>                                                                                                                                               
        <arch>x86_64</arch>                                                                                                                                                                                          
      </repository>                                                                                                                                                                                                  
    </project>    
    ```
### On the OBS project OBS:Server:$VERSION (Major release X.Y only)
1. Copy the prjconf file from OBS:Server:Unstable and apply the needed modification

    ``` osc meta prjconf OBS:Server:Unstable > prjconf_$VERSION```

1. Apply the current prjconf

    ``` osc meta prjconf OBS:Server:$VERSION -F prjconf_$VERSION ```

1. Copy obs-server from OBS:Server:Unstable

    ```osc copypac OBS:Server:Unstable obs-server OBS:Server:$VERSION```

1. Make a checkout of OBS:Server:$VERSION to have obs-server in your local

    ```osc co OBS:Server:$VERSION```

### Inside the OBS package OBS:Server:$VERSION/obs-server

1. Change the `versionformat` and `revision` inside the _service file to $VERSION

    ```xml
    <service name="obs_scm" mode="disabled">
      <param name="versionformat">$VERSION~pre.git%cd.%h</param>
      <param name="revision">$VERSION</param>
      ...
    </service>
    ```
1. `osc service disabledrun`
1. delete the old tarball
1. `osc vc obs-server.changes` and paste the ReleaseNotes-$VERSION file
1. `osc addremove`
1. `osc ci`
1. Watch the package obs-server to succeed for all distributions
1. To verify if you need some other package to build obs-server you could run

    ``` osc r -v OBS:Server:$VERSION obs-server```

1. At least we will need those packages in OBS:Server:$VERSION to build obs-server correctly

  ```
  deb 
  deltarpm 
  libarchive
  libmemcached
  memcached
  perl-BSSolv
  perl-Devel-Cover
  perl-common-sense
  perl-Diff-LibXDiff
  perl-File-Sync
  perl-GD
  perl-JSON-XS
  perl-Socket-MsgHdr
  phantomjs
  containment-rpm-docker
  obs-signd
  createrepo
  build
  ruby-common
  ruby2.4
  yum
  sphinx
  travis-deps
  nodejs
  ```
1. Copy the previous packages

    ``` osc copypac OBS:Server:Unstable $PACKAGE OBS:Server:$VERISON```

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

### Test!!!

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

### On the OBS project OBS:Server:$VERSION

1. Enable publishing for the whole project

### In the public mailing list / on the blog

1. At least write a mail [like this](http://lists.opensuse.org/opensuse-buildservice/2015-10/msg00016.html) to our [public mailing list](http://lists.opensuse.org/opensuse-buildservice/).
1. For bigger release we also publish an announcement on our [blog](http://openbuildservice.org/blog/).