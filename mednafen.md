### Table of Contents
* [About Mednafen](#about)
* [Pre-configured changes for RetroRig](#preconfig)
* [SDL2 Support](#sdl2)

# <a name="about"></a>
###  About Mednafen
Mednafen is an OpenGL and SDL multi-system free software wrapper that bundles various third-party emulation cores into a single package, and is driven by command-line input. It is distributed under the terms of the GNU General Public License.

Mednafen is an acronym for "My Emulator Doesn't Need A Frickin' Excellent Name" and was before known as Nintencer. Mednafen has RetroArch/Libretro port.

# <a name="preconfig"></a>
###  Pre-configured changes for RetroRig
This section will expand in the future, but I will briefly go over what I change in the default configuration file.
* Pre-configured control mappings
* Aspect ratio set to original aspect (stretch X, Y without distortion)
* Full screeen turned on
* Save state and load state to button mapping on gamepad
* Exit via Esc (normal operation, but done with gamepad)
* OpenGL video scalers and shaders configured for best results (always changing). Most use 'ipsharpner` and `hq2x`

# <a name="sdl2"></a>
###  SDL2 Support
This is currently in progress in the beta to better take advantage of key features of the development library, most notably dual-display support and relative position specification.
