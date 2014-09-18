### Table of Contents
* [About](#about)
* [Ubuntu Packaging](#ubuntu)

<a name="about"></a>
***
###  About
This page serves as a landing page on information about RetroRig's packaging process, statuses, and other information.

<a name="ubuntu"></a>
***
### Ubuntu PPA Packaging
Below is the current state of packaging:

##### Packaging Status Table

| Program Name          |Version                     |Issues          | dual monitor support|Comments|Active
|:-----------------------|:--------------------------:|:----------------:|:----------------:|:----------------:|:----------------:|
| dolphin-emu	        | 2:4.0.0.1	             |    |ok| |pk
| mednafen	            | 0.9.36.2.2	             | |ok|
| mupen64plus-core      | 2:2.0.1.0	                 | |ok| 
| mupen64plus (misc. debris)| 2:2.0.0.0 | |n.a.| audio, video, data, etc.||
| pcsx2	                | 2:1.2.2.1	 |  |ok|||
| stella	            | 2:4.0.0	                 | |not ok|
| xbmc	                | 3:13.1.8                   | |ok|
| antimicro	            | 2.5.20140905.0           | |n.a.|||
| qjoypad	            | Removed from 0.9.5b           | |n.a.|||
| PPSSPP| needs packaging           | |not ok|
| MAME| needs packaging           | |not ok|
| MESS| needs packaging           | |not ok|
|gens| 1:2.16.7.2.2          | |ok|in testing|pk,jc|


<a name="ubuntu"></a>
##### Tutorial on Ubuntu Packaging

To supply software in general, and to take control of the actual program versions that get installed in RetroRig and under Ubuntu, a Personal Package Archive (PPA) is utilized.  

Firstly, not all programs have been packaged for Ubuntu. In RetroRig we try to make good for that. The goal is to finally move all unpacked software to the PPA.

Secondly, we like to control software versions to be installed. A basic idea in RetroRig is to encapsulate the emulator installation and configuration and hide it to the end user. While doing so, we decide on a particular program version. By adding a prefix to it's version tag, we can ensure that exactly this package get's installed, even if the official Ubuntu repositories provide a newer version. 

And thirdly, we have changed the source code of many of the programs in use. Be it bug fixes, feature improvements, or just compatibility with recent desktop environments for abandoned programs, if we see a need for improvement, we fork programs and amend them.

