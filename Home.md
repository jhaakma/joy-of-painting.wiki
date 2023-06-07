# The Joy of Painting Morrowind
This mod allows you to create sketches and paintings which can be sold or displayed in frames.

## Requirements ##

### Morrowind Install Location
❗❗❗❗**MORROWIND MUST BE INSTALLED OUTSIDE OF PROGRAM FILES**❗❗❗❗

Windows locks down permissions on software installed in that folder and this causes issues with a number of mods and mod organisers, so it's good practice to avoid installing Morrowind there anyway, but for Joy of Painting this is an absolute must. Joy of Painting reads, edits and writes image files in your `Data Files/Textures` folder and can not do so if Morrowind is installed in `Program Files/`.

### ImageMagick
ImageMagick is an image editing tool, and it must be manually installed on your machine so it can be used by this mod.
- Download and run the latest .exe from here: https://imagemagick.org/script/download.php#windows

### MGE XE v0.15.0 or later
Requires MGE XE v0.15 or later in order to capture the screenshots used for paintings.
- MGE XE can be found here: https://www.nexusmods.com/morrowind/mods/41102

### Morrowind Script Extender
Ensure the latest MWSE is installed by running the `MWSE-Update.exe` file which comes with MGE XE, found in your `Morrowind` directory.

### Skills Module
Skills module is required for the painting/artistry skill.
- Skills Module can be found here: https://www.nexusmods.com/morrowind/mods/46034

### The Crafting Framework
The Crafting Framework is required in order to craft art supplies.
- The Crafting Framework can be found here: https://www.nexusmods.com/morrowind/mods/51009


## How to Play

### Sketches
To create a sketch you will need some paper or parchment, and some charcoal or a quill and ink well. These can all be purchased from selected painting supply merchants. If you have Ashfall installed, you can also get charcoal from destroyed campfires, and even craft your own paper using the paper mold.

To create a sketch, simply place down a **single piece** of paper and activate it. Select either ink or charcoal drawing to enter the drawing menu. This menu works the same as paintings, and is explained below

### Paintings
Paintings require a little more preparation. You will need a canvas to paint on, an easel to attach the canvas to, a paint brush, and either an oil palette or a watercolor palette. You'll need to fill the palette with paint before you can use it.



#### Tips:
- Paintings tend to look best when there is a strong contrast between the subject and the background.
- For charcoal sketches, strong contrast will create a better effect
- For ink sketches, turn up the brightness until only outlines remain
- When you start out, your painting skill will be very low, which affects the visible quality of your paintings.
- To test out a higher painting skill right away, enter the following in the Lua console:
    ```
      jop.skills.painting.value = 60
    ```
