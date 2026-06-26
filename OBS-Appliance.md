We are building an OBS appliance so you can run OBS on a couple of platforms. They are the most prominent way people install OBS.

Among the images we build are Hybrid ISOs and images for VMware, VirtualBox, etc. Our appliances are based on openSUSE LEAP. You can find more information about them on our [website](https://openbuildservice.org/download/).

All these images are built and configured via KIWI. We have one main [OBS-Appliance](https://build.opensuse.org/package/show/OBS:Server:Unstable/OBS-Appliance) and a couple of **OBS-Appliance-\*** packages that are branched from OBS-Appliance. Each package branch has a slightly adjusted configuration to build the different image types.

That way we keep the differences between our OBS Appliances minimal and also ensure that changes are applied to appliances.


## Running the appliance locally with `virt-manager`

### Installation of `virt-manager`

We will use `virt-manager` to run the downloaded image. Make sure you have `libvirt` and `virt-manager` installed. Make sure the `libvirtd.service` is up and running. On a machine with openSUSE Tumbleweed you should:
1. `sudo zypper install libvirt virt-manager`
1. `sudo systemctl enable libvirtd --now`

Make sure your user is part of the `libvirt` group, otherwise `virt-manager` needs to be started with root rights, which is usually not a good idea. You can do the following to achieve this: 
1. Check for the existence of the libvirt group -> `sudo getent group | grep libvirt`
1. Incase it does not exist -> `sudo groupadd --system libvirt`
1. Now add your user to the group -> `sudo usermod -a -G libvirt $(whoami)`
1. Restart the libvirtd.service -> `sudo systemctl restart libvirtd.service`

### Download the image you want to test

1. Navigate to the download subdirectory. It should be one of these:
    * http://download.opensuse.org/repositories/OBS:/Server:/Unstable/images/
    * http://download.opensuse.org/repositories/OBS:/Server:/2.10:/Staging/images/
    * http://download.opensuse.org/repositories/OBS:/Server:/2.9:/Staging/images/
1. Download the `.qcow2` image:
    * e.g.: `curl -s http://download.opensuse.org/repositories/OBS:/Server:/2.10:/Staging/images/obs-server.x86_64-2.10.11-qcow2-Build1.17.qcow2`

### Import the image with `virt-manager`

1. Open virt-manager in your console:
    * `virt-manager`
1. Import the image:
    1. Click `File | New Virtual Machine | Import existing disk image | Browse Local | Browse`.
    1. Select the `.qcow2` file you have downloaded.
    1. Choose the operating system: `openSUSE Unknown`, and click `Forward`.
    1. In "Memory and CPU settings" stay with the defaults and click `Forward`.
    1. Click `Finish`.

You should see a new window with a text console booting a system. It takes a while until you finally see the last output welcoming you to Open Build Services (OBS) Appliance.


## Running the appliance locally with `VirtualBox`

1. Install VirtualBox
1. Navigate to the download subdirectory. It should be one of these:
    * http://download.opensuse.org/repositories/OBS:/Server:/Unstable/images/
    * http://download.opensuse.org/repositories/OBS:/Server:/2.10:/Staging/images/
    * http://download.opensuse.org/repositories/OBS:/Server:/2.9:/Staging/images/
1. Download the `.vdi` image.
1. Open VirtualBox and create a new virtual machine for the downloaded `.vdi` image.
1. Under `System` settings, ensure only `Hard Disk` is checked under the `Boot Device Order`.
1. Under the `Storage` settings -> Devices, add `Controller:SATA` and add attachment the `.vdi` image from stem 3.
1. Under `Network` settings -> `Adapter 1` check `Enable Network Adapter`. Select `NAT`. To access the machine via web and SSH, click Port Forwarding and add these two rules:
    * Name: ssh, Protocol: TCP, Host Port: 222, Guest Port: 22
    * Name: web, Protocol: TCP, Host Port: 8443, Guest Port: 443

## Enabling ssh access

In order to make it easier to access the virtual machine (whichever you chose), we will enable its ssh daemon.
1. In the terminal open inside the virtual machine, log in as root with de default password provided in the appliance:
    * Login: `root`
    * Password: `opensuse`
1. In `/usr/etc/ssh/sshd_config` set `PermitRootLogin yes`
1. Enable the sshd service:
    * `systemctl enable sshd --now` or restart `sshd` if it's already enabled.

Now you can access the machine via SSH. From your host, run: `ssh -p 2222 root@127.0.0.1` (Password: `opensuse`).
Once you access via SSH, you can find the Rails project in `/srv/www/obs/api`.

## Test the appliance via WebUI.

Inside the Virtual Machine, you can run any command, access the code (/srv/www/obs/api/), run tests, etc. However, if you need to test the WebUI, you can do it from the outside.

1. Open the browser on your host.
1. Access the WebUI via `https://127.0.0.1:8443`.

It can take a few seconds to respond for the first time.