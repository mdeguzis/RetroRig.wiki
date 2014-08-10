### Table of Contents
* [About Dolphin](#about)
* [System Requirements](#sysreq)
* [Running Games with PCSX2 Under RetroRig](#running)

<a name="about"></a>
***
###  About PCSX2
PCSX2 is a free and open-source PlayStation 2 emulator for Windows, Linux and OS X and currently the only known Playstation 2 emulator capable of running commercial games.

PCSX2, like its predecessor project PCSX (a PlayStation emulator), is based on a PSEmu Pro spec plug-in architecture, separating several functions from the core emulator. These are the graphics, audio, input controls, CD/DVD drive, and USB and FireWire (i.LINK) ports. Different plug-ins may produce different results in both compatibility and performance. Additionally, PCSX2 requires a copy of the PS2 BIOS, which is not available for download from the developers, due to the copyright concerns and legal issues associated with it. At present, PCSX2 is not compatible with PlayStation games. PSX games can be played by using GSDX with a PlayStation emulator such as PCSX or ePSXe.

The main bottleneck in PS2 emulation is emulating the multi-processor PS2 on the PC x86 architecture. Although each processor can be emulated well on its own, accurately synchronizing them is very difficult.

Source: [Wikipedia](http://en.wikipedia.org/wiki/PCSX2)

<a name="sysreq"></a>
***
###  System Requirements
Known minimum system requirements encountered during testing include:
* Capable Linux OS<sup>1</sup>
* CPU that supports SSE2 (Pentium 4 and up, Athlon64 and up)
* GPU that supports Pixel Shaders 2.0
* 512mb RAM 
* (Quite possibly) For Nvidia and AMD Graphics cards: Non-open source drivers<sup>2</sup>

Recommended
* CPU: Intel Core 2 Duo @ 3.2ghz or better
* GPU: 8600gt or better
* 1gb RAM

##### Maintainer Notes: 
<sup>1</sup> This is subjective, most major distros will be fine, but the most popular distros should suffice.  

<sup>2</sup> One thing I noticed during testing, is PCSX2 seemed to fail to run a game whatsoever when using am Nvidia graphics card, and the nouveau driver. In this sense, until confirmed by other testers and users, the suggestion will remain to use the proprietary drivers with graphics cards.

<a name="about"></a>
***
###  Running Games with PCSX2 Under RetroRig
It was quite an ordeal to find a cohesive solution to making PCSX2 gamepad-friendly and workable under RetroRig.