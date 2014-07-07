### Table of Contents
* [About ROM Collection Browser](#about)
* [Using Rom Collection Browser](#using)
* [Formats](#formats)

<a name="about"></a>
***
###  About ROM Collection Browser
With this XBMC addon you can browse and launch emulator roms and standalone games (Windows, Linux, Mac and Xbox). It will scrape game info and artwork from various online sources or imports local available game descriptions, images and videos. RCB can also parse simple text and xml files with additional game information like genre, publisher, developer, release year, etc. 

<a name="about"></a>
***
###  Using ROM Collection Browser

Using RCB is quite easy. Refer to the [gamepads](https://github.com/ProfessorKaos64/RetroRig/wiki/Gamepads) section for the layout of the controller you are using. Most of it is self explanatory, but here are some hints:

**The Context Menu**  
The context button (X on the 360 controller or □ square on PS3) will bring up a list of things you can do with RCB. From here you can import games or scrape the game systems for artwork, as well as define favorite games you can easily launch from the fly-in search menu (by pressing left) There are other advanced settings here, which are best left to the developer page below.

For all other information, please see the [RCB Google Code](https://code.google.com/p/romcollectionbrowser/) page.

<name="formats"></a>
***
### Formats
RCB accepts many formats for emulators, as well as many launch flags and options. Below is how RetroRig currently has these setup:

#### Atari 2600
Emulator in use: Stella  
Emulator parameters: %ROM%    
Accepted formats for ROMs: *.bin  
Notes:  

***
#### Game Boy Color  
Emulator in use: mednafen  
Emulator parameters: %ROM%      
Accepted formats for ROMs: *.zip,*.gbc  
Notes:  

***
#### Game Boy Advance  
Emulator in use: mednafen  
Emulator parameters: %ROM%      
Accepted formats for ROMs: *.zip,*.gba   
Notes:   

***
#### MAME
Emulator in use: mame (Ubuntu build)  
Emulator parameters: %ROM%      
Accepted formats for ROMs: *.zip  
Notes: Some games require BIOS files to be placed under RetroRig/ROMs/MAME  

***
#### Neo-Geo CDZ
Emulator in use: mess  
Emulator parameters: neocdz -cdrom "%ROM%"     
Accepted formats for ROMs: *.cue   
Notes: Requires BIOS files be placed under RetroRig/BIOS/MESS  

***
#### Nintendo 64
Emulator in use: mupen64plus  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.v64,*.z64,*.zip 
Notes:   

***
#### Nintendo Entainment System
Emulator in use: mednafen  
Emulator parameters: %ROM%  
Accepted formats for ROMs: *.zip,*.nes  
Notes:   

***
#### Super Nintendo Entertainment System
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *zip,*.smc
Notes:  

***
#### Sega Game Gear
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip,*.gg
Notes:  

***
#### Sega Master System
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip,*.sms
Notes:  

***
#### Sega Genesis
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip,*.bin   
Notes:  

***
#### Turbographx 16
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip ,*.PCE 
Notes:  