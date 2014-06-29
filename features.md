### Table of Contents
* [Current Feature Set](#current)
* [Upcoming Planned Features](#upcoming)
* [Next Release Goals](#nextup)
* [Requesting Features](#requests)

<a name="current"></a>
***
### Current feature set

##### Main options

* Auto-install software, emulator configs, and required components
* Many supported consoles (Please see the wiki under [installation](https://github.com/ProfessorKaos64/RetroRig/wiki/Installation))
* Preset Controller mappings for supported gamepads
* Save state, load state, exit emulators with gamepad
* A cobbled together "first run" state of RCB with a blank games database and pre-set configs
* Functions to update git repo, emulator binaries, upgrade system and more
* MAME offline scrapper system built in (artwork almost ready)
* Automatically start XBMC, then directly into RCB itself (see below for xbmc session)
* Logging options for install
* Unity configuration set during config-setup to lengthen screen timeout + remove screen lock
* Beta branch for those wishing to see/test what I'm working on
* Uninstall option

##### Settings features
* Load ROMs
* Change Gamepad type via menu
* Enable SSH support with custom port selection
* BIOS loader for emulators that require it
* BIOS checker for existing emulators
* Enable XBMC session to boot directly to XBMC without Unity (beta, unstable)

<a name="current"></a>
***
### Upcoming Planned Features
This section notes some features I would like to implement. No "release date" will be given. Some features will trickle into upcoming releases, others are merely "pipedreams" that I must look into. Please do not expect all items below to become part of RetroRig. Please request features on the issues page.

* Update Rom Collection Browser with Staging/Master (if ready) skin changes for Maximinimalism  
  (You can see a preview of what that may look like [here](http://i.imgur.com/SbJwh4I.png)
* Add Steam launcher to RetorRig's home screen (Steam doesn't like my gamepad configs, needs testing)
* Move retrorig's XBMC implementation to it's own dotfile, such as .retrorig, instead of changing .xbmc (#31)
* Import/Export configurations manually for emulators and such (in progress)
* Keyboard support if folks want it? Intended for gamepads, but why not? Would need demand
* Automatically setup ROM folders with samba/guest access
* Gather more minions and awesome people :)
* Confirm support under patched XBMC for other controllers
* Add notice/option to download and place MAME artwork from EmuMovies service.
* Export/Import Config files for backup purposes  
  (replaced by appending old folder configs with .old)
* Now that XBMC will get the SteamOS treatment, add module to hook into SteamOS for ultimate awesome-sauce
* Provide video driver switcher for emulators
* Repackage Ubuntu 14.04 LTS into a new distribution???
* Install option to send error logs to git?
* Install option to copy down documentation for tools and emulators?
* Allow control of RetroRig script in XBMC with gamepad? Possible?

<a name="nextup"></a>
***
### Next Release Goals

The current release is: **0.7.9**  
Goals for release **0.8.0**

Goals for 0.8.0 release

* (done) Uninstall option
* (done) Establish beta branch
* (done) Maintain patched version of XBMC with hotplugging gamepad support  
  (thanks JC!)
* (done) Add PS3 Controller support (bluetooth)
* Provide method to add "additional emulators" over what I provide. Checklist?  
  (**pushed to release 0.8.2**)
* Add additional emulator support  
	(done) GBC  
	(done) GBA   
	(done) GBC  
	(done) TurboGraphx 16  
	(done) Neo-Geo CDZ  
	(done) Sega Game Gear  
        (done) PSP  
        (done) Sega Genesis
* (done) Verify audio and framerate work with test PC
* Add Artwork for MAME titles (likely github or torrent file for download)  
  (**pushed to release 0.8.2**)
* (done) Investigate requested enhancements on issues page
* (done) Investigate any pull requests

<a name="requests"></a>
***
### Requesting Features

Please understand that workign in new features takes time. There are other [branches](https://github.com/ProfessorKaos64/RetroRig/wiki/Installation#branches) that you can checkout with git to see what I am working on, but for the most part, please submit an [issue](https://github.com/ProfessorKaos64/RetroRig/issues) for requested features you may want.