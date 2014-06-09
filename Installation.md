### Table of Contents
* [Supported Consoles] (#consoles)
* [Supported Gamepads] (#gamepads)
* [Pre-requisites] (#prereq)
* [Installation] (#install)
* [Using VirtualBox] (#vbox)
* [Alternative Branches] (#branches)

<a name="consoles"></a>
***
### Supported Consoles

* Nintendo Entertainment System
* Super Nintendo Entertainment System
* Nintendo 64
* Sega Master System
* Game Boy Color
* Game Boy Advance
* Atari 2600
* MAME
* TurboGrafx 16 PC-Engine
* Neo Geo CDZ (US)

<a name="gamepads"></a>
***
### Supported Gamepads
* [Xbox 360 Controller](https://github.com/ProfessorKaos64/RetroRig/wiki/Setting-up-the-Xbox-360-controller)

Please refer to the [Gamepads](https://github.com/ProfessorKaos64/RetroRig/wiki/Gamepads) section of the wiki for unsupported controllers and other documentation.

<a name="prereq"></a>
***
### Pre-requisites

You will need git and dialog to run the installer:
````
sudo apt-get install dialog git
````
<a name="install"></a>
***
### Installation

RetroRig will try to install them for you (for instance, if you download the zip archive), but if you experience any issues starting the script,enusre they exist with the CLI commands 'which dialog' and 'which git" to ensure they report back.

##### To clone this repo via the CLI:

git clone https://github.com/ProfessorKaos64/RetroRig

##### To install:
````
cd RetroRig  
./config-setup.sh
````
It is a good idea to load your [ROMs](https://github.com/ProfessorKaos64/RetroRig/wiki/ROMs) ahead of time. If you do not, SSH accessed can be enabled in the settings menu, or you can simply use your graphical folder browser to transfer them in the respective folder under $HOME/Games/ROMs

sudo access is needed for updates, installs, and folder creation. If you wish, you can review the script code beforehand to see what sudo does.You can also choose to just copy configuration filesfrom each folder if you wish to just steal some notes on how to setup the emulators. Please reference the issues area on Github for current issues, or the release-roadmap for upcoming items.

You can also download a zip file or by other means on the github page.

<a name="vbox"></a>
***
### Using VirtualBox
Using an Xbox controller (wired or wireless) is not without a few caveats with software such as VirtualBox. You do not want to select any configuration in RetroRig's installer, rather choose "(No Change) - Virtual Machines". This is important, because with a guest OS, and your PC as the host OS, you will be sharing **your** USB controller and configuration, not the one that RetroRig inserts into your init scripts.
#### Suggested VM Settings
Below are the suggested settings for running RetroRig under a virtual machine guest OS. If you experience any issues, be sure to submit an issue on the main github project page for RetroRig.
##### General
* Name: Ubuntu
* Type: Linux
* Version: Ubuntu (64 bit)

##### System  
Motherboard:
* Base Memory: 2048 MB minimum
* Chipset: PIIX3
* Pointing device: USB Tablet
* Extended Features: Enable I/O APIC, Hardware Clock in UTC Time  

Processor:
* Processor(s): 1 or more

Acceleration:
* Enable VT-x/AMD-V
* Enable Nested Paging

##### Display

Video:
* Video Memory: 64 MB (recommended)
* Monitor Count: 1
* Extended Features: Enabled 2D Acceleration (recommended)
* Extended Features: Enabled 3D Acceleration (optional)

##### Storage
* Controller Type: SATA
* Disk size: 40 GB (minimum reccomended)

##### USB
![alt text](http://i.imgur.com/x2dchmO.png "VirtualBox USB settings")
* Before beginning, make sure the Xbox controller, or wireless hub is connected to your host system
* You do **not** need to load xboxdrv or configure the gamepad, the host OS will detect the USB controller
* RetroRigs installation contains the necessary configuration files
* Ensure "Enable USB Controller" is selected
* Ensure "Enable USB 2.0 (EHCI) Controller" is selected
* **Make sure** You add your connected controller on your **host OS** to the "USB Device Filters" section. The name will appear something like:
````
Microsoft Corporation Controller [0114]
```` 

##### Shared folders
* It may be useful to share a folder here if you store your ROMs on the host OS.

### Help! I ran out of space for ROMs!
If you used a fixed disk size for your VM, and need to expand it, you must clone the disk using the Vboxmanage command (resizing fixed disks is not supported currently). Make sure you fully shutdown (do not save the state) the VM, and for safety, VirtualBox itself as well. The following syntax applies:

````
VBoxManage clonehd "OLD.vdi" "NEW_NAME.vdi" --variant Standard
````
In my case, the command to resize my VM to 45 GB was:
```` 
VBoxManage clonehd "Ubuntu 14.04 LTS.vdi" "Ubuntu 14.04 LTS (new).vdi" --variant Standard
````
We now have a dynamically-resizable disk image, which means we can expand our disk to, say, 50 GB via the following command:
````
VBoxManage modifyhd NEW_NAME.vdi --resize 51200 
````
**The Choice**  
Where 51200 is the MB equivalent of 50GB. You can choose whatever size you like, as long as you're sure it fits in your hard drive. This resizing process may take a couple minutes, depending on the size. Note that this command only works because we have a dynamic disk image. A fixed-size disk image would give us an error, and if you do get an error here, that's most likely it. 

Example output:
````
mikeyd@archboxmtd /m/s/v/Ubuntu> 
VBoxManage clonehd "Ubuntu 14.04 LTS.vdi" "Ubuntu 14.04 LTS (new).vdi" --variant Standard
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Clone hard disk created in format 'VDI'. UUID: e0d34a4d-a4c8-4088-a4e7-6fa081632436
```` 

You have a choice: if all you want to keep your newly-dynamic disk image, you can stop here. If you want to go back to a fixed-size disk image for the speed benefits (and I wouldn't blame you if you did), keep reading.

**Changing drives**  
We're done with the command line. The next step we have to take is within the VirtualBox GUI. Open up VirtualBox. Select the virtual machine you resized and go to 'Settings'. Now go to 'Storage' on the left-hand side. Within the 'Storage Tree' box, highlight 'Controller: SATA' and click on the small 'Add Hard Disk' icon (it should be on the right). Now click on 'Choose an existing disk' and browse to the location of your newly-created virtual drive. Select it and click Open. You should see it appear under the 'Controller: SATA' label. If there are any other drives there, be sure to remove them by highlighting them and clicking the red 'Remove Attachment' icon at the bottom. You're done!

**Resizing**  
The last thing to do is expand the disk using gparted. You have to grow the main partition to the entire disk space. Click the main partition on the bar displaying the disk space and click the Resize icon at the top. In this new window, drag the slider to the end of the disk so there is a 0 in the 'Free Space Following' on the disk (or as little as possible), hit Resize, and click the check mark icon back in the main window to apply the operation. After this completes, you have a larger disk at your disposal!

Source: [Ruben.codes](http://blog.ruben.codes/2013/01/tutorial-resize-static-virtualbox-vdis.html)

<a name="branches"></a>
### About the other branches

I make daily changes to this project, so if you notice something wrong, please submit an issue. 

* master - "stable" (as much as I can I suppose)
* beta - "test bed" for changes to merge into master
* vbox-beta - branch for beta vbox implementation

You can use and play around with the other branches by "checking out" another branch like so
````
git checkout vbox-beta  
````
You can check which branch you are on with:
````
git status
````

The vbox-beta branch is a bit unstable and some emulators don't work quite right. I may have to adjust, note down certain video driver needs (despite using guest-additions). There is also some quirks with using a controller which is shared over from the host OS (that was fixed with a workaround). The beta will remain vbox free in the configuration script, and master will not contain any vbox support until it is stable in vbox-beta. And no, I will never give up! haha. I enjoy a good problem to tackle.  

You can refer Issue #18 for the current set of problems and potential fixes.  Please see the wiki for more