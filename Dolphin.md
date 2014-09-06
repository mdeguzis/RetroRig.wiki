### Table of Contents
* [About Dolphin](#about)
* [Configuration File Locations](#config)
* [Suggested System Requirements](#sysreq)
* [Games with multiple discs](#multidisc)
* [SDL Keymap codes](#sdlkeys)

<a name="about"></a>
***
###  About Dolphin
Dolphin is a free and open-source emulator of Nintendo GameCube, Wii and Triforce that runs on Windows, OS X, Linux, and Android. It was the first emulator to successfully run commercial Nintendo GameCube and Wii games, and is the only emulator capable of running commercial Wii games. Its name refers to the development codename for the GameCube.

<a name="config"></a>
***
###  Configuration File Locations
The configuraiton files for this component are located at:
```
/home/your_user/.retrorig/.dolphin-emu/
/home/your_user/.retrorig/.dolphin-emu/Config
```

<a name="sysreq"></a>
***
###  Suggested System Requirements
Because both Gamecube and Wii games run under Dolphin, each have different system requirements. Dolphin makes use of two processors if present!

##### General
* Fast CPU with SSE2.
* GPU with Pixel Shader 2.0 or greater. 
* Some integrated graphics chips work but it depends on the model (and only with DirectX 9).
* You must have a video card that supports OpenGL 2.x fully
* Make sure your graphic drivers are up to date.

##### Gamecube
* Core 2 Duo/Quad/i3/5 or equivalent clocked @ 2.4 GHz or  higher
* 4 GB RAM
* Graphics card with Clock speed @ 600 MHz, Memory Clock @ 900 Mhz, 256 bit Bus or higher
* Middle of the road hardware is generally ok

##### Wii
Testing has shown that on middle of the road hardware (test system: core 2 quad / 6 GB RAM / Nvidia GT640), some games behaved slowly. More testing over time will tell. For now, it is reccomended to have a high end configuration for Wii Games

* Intel Core i5/i7  @ 3.2 GHz CPU or higher 
* Nvidia GeForce GTX 5xx >= 2GB GDDR5 graphics card or equivalent 
* 6 GB DDR3 RAM or higher

<a name="multidisc"></a>
***
###  Games with multiple discs
Games with more than one disc must be swapped with the letter "C" hotkey. This will bring up a file browser window, which unfortunately means you must use a keyboard or mouse to select the second disc. I am doing my best to find a way around this. I understand this goes against my vision of having RetroRig completely gamepad friendly, but it will still allow those 2 disc games to function in ROM Collection browser.

Please bear with me until I seek a solution on this.

<a name="sdlkeys"></a>
***
###  SDL Keymap codes
[SDL_keysym.h](https://github.com/mirror/dolphin-emu/blob/master/Externals/SDL/include/SDL_keysym.h) is the SDL keymap file in the Dolphin source code. You can also find a dump of the text [here](https://gist.github.com/ProfessorKaos64/341b3fb64272345e37c2). 
