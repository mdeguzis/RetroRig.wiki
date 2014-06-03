### Table of Contents
* [Intro](#intro)
* [Gamepad testing](#gamepad)

<a name="intro"></a>
***
### Intro
This section will contain guidelines for contributing code/corrections, as well as how you can help out. For now, please keep an eye on "help wanted" tags in the Issues section of the project, as well as any pull requests that are withstanding.

<a name="gamepad"></a>
***
### Gamepad testing
There is a large need for folks to test out other gamepads. Since there are many configuration files, I ask that you submit a tarball or zip archive of your emulator configurations via the contact page on www.libregeek.org, or note them in a pull request. 

The following controllers are currently supported:
````
Xbox 360 (wireless)
Xbox 360 (wired)
````

The following configurations affect controller usability:
````
$HOME/.qjoypad3/ 
$HOME/.dolphin-emu/
$HOME/.config/mupen64plus/
$HOME/.nestopia/
$HOME/.gens/
$HOME/.zsnes/
$HOME/.mame/cfg/
$HOME/.pcsx/
$HOME/.config/pcsx2/
$HOME/.stella/
$HOME/.mednafen/
/usr/share/xboxdrv/ (your xboxdrv config file, if modified)
/etc/init.d/ (your xboxdrv init script, if modified)
````

-pk