## Morrowind Install Location
❗❗❗❗**MORROWIND MUST BE INSTALLED OUTSIDE OF PROGRAM FILES**❗❗❗❗

Windows locks down permissions on software installed in that folder and this causes issues with a number of mods and mod organisers, so it's good practice to avoid installing Morrowind there anyway, but for Joy of Painting this is an absolute must. Joy of Painting reads, edits and writes image files in your `Data Files/Textures` folder and can not do so if Morrowind is installed in `Program Files/`.

## Valid Mod Installer (i.e Not Vortex)

Any mod installer that actually supports Morrowind can be used to install Joy of Painting. This **does not include Vortex**. Vortex causes issues with  many mods, not just Joy of Painting. But it will definitely break Joy of Painting. Use Mod Organiser 2 or Wrye Mash instead. 

## MGE XE Settings

### Windowed or Borderless Fullscreen
Users have reported issues when running Morrowind in full screen mode. Go to MGE XE settings and select the "Borderless Window" setting in the "Graphics" tab. 

### MGE XE Shaders Enabled
Do not disable MGE XE shaders or the painting mechanic will not work. 

## ImageMagick
ImageMagick is an image editing tool, and it must be manually installed on your machine so it can be used by this mod.
- The version of Image Magick known to work with Joy of Painting is available on the [Joy of Painting Downloads page](https://www.nexusmods.com/morrowind/mods/53036?tab=files) (as of writing, the supported version is v7.1.1-11).

There are two versions available: installer and standalone. The installer is a smaller download and contains an exe which will install Image Magick and add it to the path. 

The standalone version installs like you would a mod, i.e. use a mod manager or extract into your Morrowind directory. This is a larger download but is less likely to cause issues with Windows permissions and doesn't need to be made available on the Path environment variable. 

## MGE XE v0.15.0 or later
Requires MGE XE v0.15 or later in order to capture the screenshots used for paintings.
- MGE XE can be found here: https://www.nexusmods.com/morrowind/mods/41102

## Morrowind Script Extender
Ensure the latest MWSE is installed by running the `MWSE-Update.exe` file which comes with MGE XE, found in your `Morrowind` directory.

## Skills Module
Skills module is required for the painting/artistry skill.
- Skills Module can be found here: https://www.nexusmods.com/morrowind/mods/46034

## The Crafting Framework
The Crafting Framework is required in order to craft art supplies.
- The Crafting Framework can be found here: https://www.nexusmods.com/morrowind/mods/51009
