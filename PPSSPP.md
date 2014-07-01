### Table of Contents
* [About](#about)
* [Running Games Under PPSSPP](#games)
* [Current Acceptable Formats](#formats)
* [Default Graphics Settings](#graphics)
* [Current Bugs/Troubleshooting](#bugs)
* [Additional Reading](#readmore)

<a name="about"></a>
***
### About
PlayStation Portable Simulator Suitable for Playing Portably (PPSSPP) is a free PSP video game console emulator for Microsoft Windows, OS X, Linux, iOS, Android, BlackBerry 10 and Symbian with an increased focus on speed and portability. It was first released to the public on November 1, 2012, licensed under the GNU GPLv2 or later. The PPSSPP project was created by Henrik Rydgård, one of the co-founders of the Dolphin emulator.

In order for this emulator to function properly, I had to integrate SDL support by compiling this from source with that component set, and a few others. No Ubuntu PPA seemed to give me this, but if I find one, or get around to making a .deb package or start a PPA, I will update the installer. Because this emulator is modular, I can literally paste the build folder on some other systems, and it functions just fine. Hats off to the developers for how they designed it.

PSSPP can run your PSP games on your PC in full HD resolution, and play them on Android too. It can even upscale textures that would otherwise be too blurry as they were made for the small screen of the original PSP.

<a name="games"></a>
***
### Running Games under PPSSPP

PPSSPP (say that five times fast) launches with some parameters that are often hard to find, so I will disclose the ones I use here, in sections below, or useful ones I find as well. For the curious, you can check out the [PCMain.cpp](https://github.com/hrydgard/native/blob/master/base/PCMain.cpp#L430) (A CPP file includes the definitions from any header which it includes (because CPP and header file together become a single 'translation unit'). The main binary file is symlinked into a common directory under `/usr/bin/PPSSPPSDL`

Within XBMC, this binary call is executed:
````
/usr/bin/PPSSPPSDL --fullscreen --escape-exit %ROM%
````
This means the game launches in full-screen, and pressing the main controller button (if applicable), such as the Xbox Guide button, will exit the game. If you want to have the menu functionality back in-game, simply remove the `--escape-exit` portion from 
````
$HOME/.xbmc/userdata/addon_data/script.games.rom.collection.browser/config.xml
````

<a name="formats"></a>
***
### Current Acceptable Formats
Currently, the following ROM sets and/or file formats are supported and accepted:

##### ROM sets
* N/A

##### File Formats
* .iso

<a name="graphics"></a>
***
### Default Graphics Settings

By default, PPSSPP has rather low graphical settings, so it can still run on crumby hardware. I have largely kept these settings to an extent. Simply run `/usr/bin/PPSSPP` and enter the Settings > Graphics menu. The best guide I have found thus far is the [Beginner's Guide](http://forums.ppsspp.org/showthread.php?tid=5352) on the PPSSPP forums. There you will find some very good recommended settings. 

By default, my implementation of PPSSPP includes these key settings:

* Mode: Buffered rendering
* Frameskipping: off
* Prevent FTP from exceeding 60: ON
* Fullscreen: ON
* Rendering Resolution: 1x PSP
* Upscale level: Auto
* Upscale type: xBRZ
* Anisotropic filtering: OFF
* Texture filtering: Auto

Of course, all settings are up for debate, and if you have any trouble, or would like any defaults changed, please let me know via an Issue ticket.

<a name="bugs"></a>
***
### Current Bugs/Troubleshooting
Below is a listing of current bugs, quirks, or otherwise odd issues that currently affect the current PSP emulator (PPSSPP). Please submit an issue ticket if your problem falls outside of what is listed here.

##### PPSSPP interface button mappings reported incorrectly
There is a rather odd bug in the current build RetroRig uses for its PSP emulator (PPSSPP v.0.9.8-1406-gd040b98). Controls are reported incorrectly in the settings screen but function fine if you launch and play a game. This is all well and good within RetroRig when you are just playing a game, but if you wish to exit RetroRig and configure anything, you must use the mouse, as PPSSPP interprets the incorrect mapps, rather than their actual event code you pressed prior.

<a name="readmore"></a>
***
### Additional Reading
* [Main Website](http://www.ppsspp.org/)
* [Beginners Guide](http://forums.ppsspp.org/showthread.php?tid=5352)