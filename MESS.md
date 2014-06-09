### Table of Contents
* [About](#about)
* [Running Games Under MESS](#games)
* [Additional Reading](#readmore)

<a name="about"></a>
***
### About
This section contains any supplimental documentation for running games using the MESS emulator in RetroRig. There is a TON of documentation for MESS on the [main website](www.mess.org), so this section serves only to help you run games with RetroRig, rather than blast you with information you don't need.

<a name="games"></a>
***
### Running Games under MESS
MESS has a full command line routine built in, if you wish to run games yourself on the command line. The basic structure goes like this:
````
mess [console] [options] [path_to_game]
````
For example, say I wanted to run a Neo-Geo CDZ game:
````
mess neocdz -cdrom ROMS/Neo-Geo/CDZ/AeroFighters/AeroFighters.cue
````
##### MESS console support
Notice that the option is "CD-ROM," as well as the extension being ".cue" MESS uses "codenames" for each of the emulators it supports. It is a good idea to bookmark the [Supported MESS Consoles](http://www.progettomma.net/mess/sysset.php) page so you know the proper code names for the consoles.  Keep in mind, this information is only intended for testing purposes, as all of this is preconfigured in RetroRig for [supported consoles](https://github.com/ProfessorKaos64/RetroRig/wiki/Installation#consoles).

##### MESS option flags
Above, you can see some consoles, such as Neo-GEO CDZ, use CD-ROM files. In that particular case, a few extensions are available, but ours uses a ".cue" extension (CD ROM "cue sheet"). Most "cart-based" consoles like the Commodore64 (or if RetroRig used MESS for SNES support) will use a "-cart" option flag such as:
````
mess c64 -cart1 ROMs/Commodore\ 64/game.zip
````
Other options include:

* -cart
* -cart1
* -flop
* -flop1
* -cdrom

Please see the links in the [Additional Reading](#readmore) section below for more guidance.

<a name="readmore"></a>
***
### Additional Reading

* [Documentation](http://www.mess.org/#documentation)
* [Running Games](http://www.mess.org/#using_mess).
* [MESS User Manual](http://www.mess.org/howto)
* [Supported MESS Consoles](http://www.progettomma.net/mess/sysset.php)
