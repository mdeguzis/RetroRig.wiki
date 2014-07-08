### Table of Contents
* [About XBMC](#about)
* [How RetroRig treats XBMC](#retroxbmc)

# <a name="about"></a>
###  About XBMC
XBMC is a free and open source media player developed by the XBMC Foundation, a non-profit technology consortium. XBMC is available for multiple operating systems and hardware platforms, with a software 10-foot user interface for use with televisions and remote controls. It allows users to play and view most videos, music, such as podcasts from the internet, and all common digital media files from local and network storage media

# <a name="retroxbmc"></a>
###  How RetroRig treats XBMC
This section will expand greatly in due time, as it is the most involved and complex piece of RetroRig. I will briefly go over these pieces in summary for now, with code examples and more detailed information to follow when we are less busy with development (at a high pace right now).

##### The XBMC binaries
The general overview of how RetroRig functions is laid out as so:
* A patched/custom versin of XBMC is built and placed
* A desktop launcher contains an execution of `/usr/share/applications/startXBMC.sh`, the main script
* `startXBMC.sh` starts `xbmc-retroig` as well as monitors our XBMC version for status changes and debug information
* `xbmc-retrorig` kicks off as our main XBMC piece, settings custom code for our own dotfile and handling debug information for RetroRig by way of the built-in XBMC logging functions
* While our patched version of XBMC is running, a helper script called `gp_autodetect` sits in the background, interfacing with XBMC when a controller is connected/disconnected, so that users can still use XBMC if their controller "goes to sleep."