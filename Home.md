# The Joy of Painting Morrowind
This mod allows you to create sketches and paintings which can be sold or displayed in frames.

## Features

### Dynamic Paintings

Sketches and paintings reflect the in-game scene, including any active shader effects. So mods like Skoomaesthesia and Weather Adjuster can be used to enhance or change the appearance of your paintings

#### "My paintings look blobby!"
The quality of your sketches and paintings are determined by your character's painting skill. At lower levels, the detail is low and they will appear blotchy. Practice your skill and level it up, and you'll see your paintings visually improve in quality!

## Requirements ##

### Morrowind Install Location
❗❗❗❗**MORROWIND MUST BE INSTALLED OUTSIDE OF PROGRAM FILES**❗❗❗❗

Windows locks down permissions on software installed in that folder and this causes issues with a number of mods and mod organisers, so it's good practice to avoid installing Morrowind there anyway, but for Joy of Painting this is an absolute must. Joy of Painting reads, edits and writes image files in your `Data Files/Textures` folder and can not do so if Morrowind is installed in `Program Files/`.

### Windowed Or Borderless Fullscreen Mode
Users have reported issues when running Morrowind in full screen mode. Go to MGE XE settings and select the "Borderless Window" setting in the "Graphics" tab. 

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

To create a sketch, simply place down a **single piece** of paper and activate it. Select either ink or charcoal drawing to enter the drawing menu. This menu works the same as paintings, and is explained below.

### Paintings
You will need the following. All of these can be purchased from painting supply merchants:
  - An easel
  - A canvas
  - A paint brush
  - An oil or watercolour palette
  - A paint refill
    - For the oil palette, you will need the "Oil Paints" item from a merchant
    - For the watercolour palette, you can buy red, blue and yellow pigment from a merchant

1. Equip your palette and select "refill" to enter the refill menu (see [Refilling Palettes](https://github.com/jhaakma/joy-of-painting/wiki#refilling-palettes) section).
2. Place the easel on the ground. 
    - If using the travel easel, activate it and select "unpack", then activate again and select "open"
3. Activate the easel and select "Attach canvas" to add a canvas from your inventory
4. Activiate again, select "Paint", and choose your art style. 
    - You must have the correct art supplies (palette, paint brush etc) either in your inventory or placed nearby

### Painting Menu
Once you have selected a drawing/painting style, the painting menu will appear. A viewport will display in the middle in the shape of the canvas, surrounded by a black border. The viewport shows the area of the scene that will be captured when you start painting. 

This menu has two modes: **Look** and **Edit**. Switch between these mods by right clicking. 

- **Look** mode lets you move the camera around the scene. 
- **Edit** mode brings up the edit menu where you can adjust the brightness, contrast, and other settings of the viewport. 
- In either mode, you can zoom in and out using the scroll wheel

Play around with the viewport and the edit menu options until you have an image you are happy with. Then enter edit mode and click "Paint". Depending on your PC, there may be a few seconds delay while the image is processed. Then you will see the painting come to life on the canvas with animated brushstrokes. Once this is done you can take your masterpiece and sell it, or display it in a frame.

#### Tips:
- Paintings tend to look best when there is a strong contrast between the subject and the background.
- For charcoal sketches, strong contrast will create a better effect
- For ink sketches, turn up the brightness until only outlines remain
- When you start out, your painting skill will be very low, which affects the visible quality of your paintings.
- To test out a higher painting skill right away, enter the following in the Lua console:
    ```
      jop.skills.painting.value = 60
    ```

## Refilling Palettes
To refill a palette, equip the palette to enter the refill menu and select a refill option

### Oil Paints
Oil Paints can be purchased from any paint supply merchant. A single Oil Paints item can refill an oil palette 10 times. 

### Watercolor
Pigments can be purchased from any paint supply merchant. You will need a red, blue and yellow pigment to refill a palette. 

## Ashfall Integration
If Ashfall is installed, nearly every item from Joy of Painting can be bushcrafted. The exception is Oil Paints for refilling an oil palette, and the travel easel (although a bushcrafted easel is available).

### Bushcraftable items
- Easel - a rugged wooden easel that can be used to hold a canvas for painting
- Canvas - Use resin, fabric and resin to create a wide or square canvas
- Paint brush - crafted with wood and plant fibres
- Palette - You can craft watercolor and oil palettes using wood
- Paper Pulp - Use plant fibre and water to create paper pulp for use in the paper mold
- Paper Mold - Used for drying paper pulp to craft paper to sketch with

### Charcoal
Charcoal can be harvested from campfires that have burned through all their fuel. You can use Ashfall charcoal for charcoal sketches.

### Watercolor refills
With Ashfall installed, you can refill watercolor palettes using different colored plants. You will need a red, blue and yellow plant, a mortar and pestle, and a container with at least 10 units of water to mix it with. 

## High Resolution Paintings
High res copies of your paintings are stored in `Data Files\Textures\jop\saved\`. There is a folder for each art style. By default, a max of 20 paintings per art style is saved. After 20, the oldest one is overwritten. This number can be increased or decreased in the MCM.