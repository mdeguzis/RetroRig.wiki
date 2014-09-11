* [About](#about)
* [Compiling Supermodel](#compiling)

<a name="about"></a>
***
### About
Supermodel is available in both 32-bit and 64-bit flavors for Windows and for Mac OS X. Keep in mind that the emulator is in a very preliminary state. Because it currently lacks a user interface, familiarity with your system's terminal or command prompt is essential. 

<a name="compiling"></a>
***
### Compiling Supermodel
Basic/Rough build notes are below:

##### Ensure you have the necessary tools installed (this only needs to be done once):
```
sudo apt-get install subversion build-essential libsdl1.2-dev libglew1.5-dev zlib1g-dev
```

##### Download the source from SVN:
```
mkdir Supermodel
cd Supermodel
```

a) To download the latest development version:
```
svn co https://model3emu.svn.sourceforge.net/svnroot/model3emu/trunk
cd trunk
```

b) To download a particular SVN revision of the code:
```
svn co -r REVISION https://model3emu.svn.sourceforge.net/svnroot/model3emu/trunk
cd trunk
```

where REVISION is the revision number, eg 264

c) To download a particular release:
```
svn co https://model3emu.svn.sourceforge.net/svnroot/model3emu/tags/VERSION
cd VERSION
```
where VERSION is the release number, eg 0.1.2a or 0.2a.

NOTE: version 0.1.2a does not build under Ubuntu 11.10.

d) Alternatively, download the latest release's source in a tar file from http://www.supermodel3.com/Download.html.

##### Compile the source:
```
ln -s Makefiles/Makefile.SDL.UNIX.GCC Makefile
make
```

##### Run the emulator:
```
cd bin
mkdir Config NVRAM Saves
cp ../Config/Supermodel.ini Config
./Supermodel PATH_TO_ROMS/GAME.zip
```


where PATH_TO_ROMS is the path to where all your ROMs are and GAME is the name of the game's ROM.

##### NOTE: 
For version 0.1.2a, the location of the outputted executable is different and there is no Supermodel.ini to copy.

See http://www.supermodel3.com/Usage.html for more help with running Supermodel.

Source: [Super Model 3 Forums](http://www.supermodel3.com/Forum/viewtopic.php?f=7&t=311)