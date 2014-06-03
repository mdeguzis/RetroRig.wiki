### Table of Contents
* [Intro](#intro)
* [Current Settings](#current)
* [Current Adjustable Settings](#currentadj)
* [Resolution Settings](#resolution)
* [About the controller layouts](#about-controllers)
* [Controller Layout: Xbox 360](#layout-xbox360)

<a name="intro"></a>
***
### Intro

This section serves as a statement to the current preset, adjustable, and future plans for settings from within RetroRig. For manual adjustment advice and help, please see the [Advanced Configuration](https://github.com/ProfessorKaos64/RetroRig/wiki/2.-Advanced-Configuration) page on the wiki.

<a name="current"></a>
***
### Current settings

* [Mednafen](https://github.com/ProfessorKaos64/RetroRig/wiki/Medafen)

<a name="currentadj"></a>
***
### Current adjustable settings
* Resolution for emulators that support it
* Gamepad selection
* ROM loader
* Change plugins/filters/scaling (in progress)
* Enable SSH support with custom port, if desired.

<a name="resolution"></a>
***
### Resolution settings

Some emulator support custom resolutions, others only support filters/scalers/plugin configuration changes. Below is a current listing of both. The latter is not yet implemented.

**Custom resolution support**
````
Mednafen
Mupen64plus
pcsx
pcsx2
````

**Filter/Scaler/Plugin Support ONLY**

````
Stella
````

<a name="about-controllers"></a>
***
### About the controller layouts
In almost all cases, I tried to use a layout that was as true to the original gamepad (such as swapping B and A for SNES/NES controllers). I am open to suggestions on better layouts (please submit an issues ticket). On the subject of letting the user pick, each emulator is unique, and there is no "blanket" configuration, since some use A for this action, and another may use A for another. I figured a nice layout explanation would be just as effective.

<a name="layout-xbox360"></a>
***
### Controller Layout: Xbox 360

#### XBMC Navigation
Due to the dpad and triggers being mapped as buttons, the entire XML keyboard mapping file had to be rewritten.

##### General
````
Primary Control: Dpad
Back (B)
Context Menu (X)
Full Screen, Menu on home screen (Y)
Scroll Up (LB)
Scroll Down (RB)
````
##### Media
````
Volume Up (Right joystick up)
Volume Down (Right joystick down)
Pause (A)
Stop (B)
Fullscreen (X)
Skip next (Y)
Codec Info (LB)
Show Time (RB)
Info (Back)
OSD (start)
Fast forward (RT)
Rewind (LT)
BigStepForward (dpad up)
BigStepBack (dpad down)
StepBack (dpad left)
StepForward (dpad right)
````
***
##### MAME

A note on player "start" buttons. There has to be some kind of limitation somewhere with a gamepad. If you're solo gaming, start will work fine, but other players have to chime in with 2,3, or 4 on the keyboard. MAME controls are very extensive, so key entry had to be cut somewhere. 

Also, when asked on ROM startup to perform a "left/right", they are asking for the interface left/right, which is dpad right/left, not the joystick.
````
Primary Control: Joystick
UI Navigation: D-pad (joystick tends to drift)
P1-P4 Button 1 (A)
P1-P4 Button 2 (B)
P1-P4 Button 3 (X)
P1-P4 Button 4 (Y)
P1-P4 Button 5 (LB)
P1-P4 Button 6 (RB)
P1-P4 Start (Start)
P1-P4 Select (Select)
Start (Start)
Select (Select)
Exit (Guide)
UI Cancel (Guide)
UI Select (A)
UI Page UP (LB)
UI Page Down (RB)
1 Player Start - (Start)
2 Player Start - 2 
3 Player Start - 3
4 Player start - 4
P1 Coin Insert: (RB)
P2 Coin Insert 6
P3 Coin Insert 7
P4 Coin Insert 8
Volume Up: Right joystick up
Volume Up: Right joystick down
Quick Save State (Left-Thumbstick click), requires slot number 0-9!
Quick Load State (Right-Thumstick click), requires slot number 0-9!
````
***
##### Mupen64Plus

````
Primary Control: Joystick
Dpad enabled
A (A)
B (X)
C Buttons (Right Joystick)
L (LB)
R (RB)
Z Trigger (RT)
Start (Start)
Select (Select)
Exit emulator (Guide)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````
***
##### Stella

````
Primary Control: Joystick
Paddle Game Control: Joystick left/right
Fire (A)
Booster top trigger (B)
Select (Start)
Reset (Select)
Exit emulator (Guide)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````
***
##### Mednafen (GBC)
````
Primary Control: Dpad
A (B)
B (A)
Start (Start)
Select (Select)
Exit emulator (Guide)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````
***
##### Mednafen (SNES)
````
Primary Control: Joystick
A (B)
B (A)
X (Y)
Y (X)
Start (Start)
Select (Select)
Exit emulator (Guide)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````
***
##### Mednafen (NES)
````
Primary Control: Joystick
A (B)
B (A)
Start (Start)
Select (Select)
Exit emulator (Guide)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````
***
##### Mednafen (Sega Master System)
````
Primary Control: Joystick
A (B)
B (X)
C (A)
Start (Start)
Select (Select)
Exit emulator (Guide)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````
***
##### Mednafen (GBA)
````
Primary Control: Joystick  
A (B)  
B (A)  
Start (Start)  
Select (Select)  
Exit emulator (Guide)  
Quick Save State (Left-Thumbstick click)  
Quick Load State (Right-Thumstick click)  
````
***
##### Mednafen (Sega Game Gear)
````
Primary Control: Joystick
Button 1 (A)  
Button 2 (B)  
Start (Start)  
Select (Select)  
Exit emulator (Guide)  
Quick Save State (Left-Thumbstick click)  
Quick Load State (Right-Thumstick click)  
````
***
##### Mednafen (TurboGraphx 16)
**Note:** This layout uses the "[PC Engine Duo Controller](http://www.libregeek.org/wp-content/uploads/2014/06/turbographx16-PC-Engine-Duo.jpg)"
````
Primary Control: Joystick
Mode Select (Dpad Up)
Run (Start)
Select (Select)
I (B)
II (A)
III (X)
IV (LB)
V (Y)
VI (RB)
Exit emulator (Guide)  
Quick Save State (Left-Thumbstick click)  
Quick Load State (Right-Thumstick click)  
````