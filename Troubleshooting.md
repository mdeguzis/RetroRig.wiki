### Table of contents
* [Why is the artwork missing for console X?](#artwork)
* [Why does the games importer freeze on first run in XBMC/RCB?](#freeze)
* [Why do I lose control of XBMC if my PS3 controller turns off?](#ps3xbmc)
* [Why does ROM Collection Browser freeze/stall when importing?](#rcbfreeze)
* [Why can't I launch a Sega Genesis game?](#sega-launch)
* [(VirtualBox) Help! I ran out of space for ROMs!](#vboxroms)
http://trac.xbmc.org/ticket/14956

<a name="artwork"></a>
***
### Why is the artwork missing for console X?
**MAME**  
For MAME games, the artwork files are way too huge. At some point I **may** place the artwork archive into a torrent file, but I am not sure about the legality of such a thing. Please see the corresponding Rom Collection Browser [wiki entry](https://code.google.com/p/romcollectionbrowser/wiki/HowToAddMAMEOffline) to add Artwork to the offline scraper currently implemented. If you don't care about the artwork, you can carry on :) In summary , place the applicable image types into the premade folders RetroRig already has:

````
action   
cabinet
marquee
RCB
boxfront
gameplay
````

**Game Boy Advance**  
For GBA games, the images pulled down from the online scrapers seem to be corrupted. You can manually replace the photo in the `Arwork/GBA` folder, but the easiest workaround for now, is use the "giantbomb.com" scraper when importing your GBA games. To do this, hit the switch to "Change scrapers for this run" when importing **GBA games** (you don't need to do this for all games, and it may mess other games up). Change Scraper 1 to "giantbomb.com." This is a known issue and submitted to the RCB dev under [Issue 176](https://code.google.com/p/romcollectionbrowser/issues/detail?can=2&start=0&num=100&q=&colspec=ID%20Type%20Status%20Priority%20Milestone%20Owner%20Summary%20Modified&groupby=&sort=&id=176) 

<a name="ps3xbmc"></a>
***
### Why do I lose control of XBMC if my PS3 controller turns off?

This currently only applies to users of the beta branch. There is a bug in XBMC with controller hotplugging. Since the Xbox 360 wireless hub keeps the sync alive with its USB hub, there is no issue there. However, PS3 controllers will go to "sleep" and lose control of XBMC. This is a known [bug](Why do I lose control of XBMC if my PS3 controller turns off?) with XBMC at the moment, as of 20140621)

<a name="rcbfreeze"></a>
***
### Why does ROM Collection Browser freeze/stall when importing?
ROM Collection Browser (possibly due to the preset config.xml) will seem to freeze if you attempt to import games for a system that has no ROMs in it's respective folder. In this respect, it is best to choose the particular system you wish to load ROMs for that you have added only. On first boot if you only have 1 console type to import, and just some games there, import only that. If you have no ROMs whatsover in any folder, the importer will stall. In any case, how are you going to game when you have no games? I kid, I kid!

I am doing my **absolute** best to find a way around this.

<a name="sega-launch"></a>
***
### Why can't I launch a Sega Genesis game?
Gens/Gens-GS must have a monitor resolution that is within range of your support specifications of your monitor. For instance, using 1920x1080, when my test monitor only supports a native 1280x1024 resolution will cause the game not to launch. There is an option in the settings menu to change the resolution globally for emulators that support it. If you resolution is not listed as a preset, please use the custom option

<a name="vboxroms"></a>
***
### (VirtualBox) Help! I ran out of space for ROMs!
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
