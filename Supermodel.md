* [About](#about)
* [Compiling Supermodel](#compiling)
* [Running Games Under Supermodel3](#running)
* [(Advanced) Adding Supermodel3 Games To RetroRig](#adding)
* [Additional Documentation](#docs)

<a name="about"></a>
***
### About
Supermodel is available in both 32-bit and 64-bit flavors for Windows and for Mac OS X. Keep in mind that the emulator is in a very preliminary state. Because it currently lacks a user interface, familiarity with your system's terminal or command prompt is essential. Supermodel3 runs many popular Sega arcade cabinets, such as The Lost World, Star Wars Trilogy Arcade, and Virtua On!

##### Please Note!!!
Supermodel3 arcade games are NOT supported by RetroRig!!! This information is for **advanced users** only at this time.

<a name="compiling"></a>
***
### Compiling Supermodel
Basic/Rough build notes are below:

##### Ensure you have the necessary tools installed (this only needs to be done once):
```
sudo apt-get install subversion build-essential libsdl1.2-dev libglew1.5-dev zlib1g-dev
```

##### Compiling
```
mkdir Supermodel
cd Supermodel
svn co https://model3emu.svn.sourceforge.net/svnroot/model3emu/trunk
cd trunk
ln -s Makefiles/Makefile.SDL.UNIX.GCC Makefile
make
```

##### Setup folders:
```
cd bin
mkdir Config NVRAM Saves
cp ../Config/Supermodel.ini Config
```

If you want to try it, I have uploaded a compiled set of code [here](http://www.libregeek.org/RetroRig/Ubuntu-Trusty/emulators/Supermodel3/Supermodel3.tar.gz)

<a name="about"></a>
***
### Running Games Under Supermodel3

Basic usage of running games under supermode is as such:
```
cd <to_directory_containing_supermodel>
./Supermodel PATH_TO_ROMS/GAME.zip
```
#####Note:
PATH_TO_ROMS is the path to where all your ROMs are and GAME is the name of the game's ROM. Running supermodel's binary executable with no* ROM specified will yield available options. The most useful being fullscreen, wide-scree, res=X,Y, and options like ones to enable the on-screen cross-hairs for The Lost World.

#### Example profiles:
A set of example bash scripts to launch games game be found at libregeek.org [here](http://www.libregeek.org/RetroRig/Ubuntu-Trusty/emulators/Supermodel3/Supermodel3_Script_Pack.tar.gz). You will have to amend the paths in the script files, the path to sueprmodel3's binary, as well as change the behaviour of your file browser if you wish to double click them in the GUI. For Ubuntu, open the file browser, go to edit > preferences > behaviour, and enable the "Run Executable text files when they are opened", or "Ask each time." 

I did not at the time of making the scripts, but you should be able to symlink the supermodel3 binary into `/usr/bin` with little issue. This will negate you having to cd to the directory in the start script. I figured the start scripts would be nice, since each game often needs a little tweak to the command, like adding crosshairs to the screen for The Lost World.

<a name="adding"></a>
***
### (Advanced) Adding Supermodel3 Games To RetroRig
This section details the general overview of adding supermodel3 support to RetroRig.

##### If you wish to add Supermodel3 Sega games to RetroRig, the rough steps are below:

1. Run RetroRig
2. Open the context menu and choose to add a new ROM collection
3. Choose "Scrape Game Info and Artwork Online", although it won't matter what you choose here
4. For platform, choose Other and enter "Supermodel3"
6. For the emulator path, choose `/bin/bash`
7. For emulator params, accept the "%ROM%" default
8. Choose the path to your supermodel3 ROMs (zip archives)
9. File Mask should be "*.sh"
10. You can create a folder under `RetroRig/Artwork/Supermodel3` and previous to this step or choose any folder you wish
11. Finish

##### If you wish to make the center button exit the game (hard-coded to `Esc`):

1. Create an antimicro gamepad profile with the center button set to Esc. 
2. Place this in your `~/.retrorig/.config/antimicro/` directory. 
3. Modify your `~/.retrorig/.xbmc/userdata/addon_data/script.games.rom.collection.browser/config.xml` file simlilar to below:

```
<preCmd>antimicro --hidden --profile /home/test/.retrorig/.config/antimicro/am_supermodel3_ps3_blu.joystick.xml &amp;</preCmd>
<postCmd>killall antimicro</postCmd> 
```

##### To break it down
If you use the script examples linked above, and corrected the paths to where you stored the ROMs and emulator, RetroRig will input the scripts and list them in the new "Supermodel3" console cateogry. If they do not work, run the commands in the script file in a Terminal window to make sure they work

**Please** see the Readme.txt linked in the next section for troubleshooting!!! I cannot stress this enough!

<a name="more"></a>
***
### Additional Documentation
* [Supermodel3 Usage](http://www.supermodel3.com/Usage.html)
* [Compiling (forum post)](http://www.supermodel3.com/Forum/viewtopic.php?f=7&t=311)
* [Supermodel3 Readme](http://www.libregeek.org/RetroRig/Ubuntu-Trusty/emulators/Supermodel3/README.txt)