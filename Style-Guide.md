# Technical
* Tile size 32x32
* Camera Aspect Ratio: 720x480
* Resolution: 720x480

**Unity Import Settings for Sprites**
* Ensure display is set to Point (no filter).
* Ensure quality is set to max.

**Scaling for Gameplay**
* The maximum distance the player can jump up and across is 2x3 units.
* Platforms fit within 2x1 units (see sprite scaling for more detail).
* Walls fit within 1x2 units but are much thicker than platforms, about 0.5 of unit (see sprite scaling)
* The outer edge of the portal's inner circle is the hitbox related to completing the level and that hitbox is approximately 2x2 units (see sprite scaling).
* Buckets and stars are the same size, fit within 1x1 unit and have a hitbox approximately 0.5x0.5 units (see sprite scaling).
* A Unity 1x1 "unit" is 100x100 pixels.

# Stylisation

### Art
* Pixel art
* Short, low frame-rate animation (modernised retro feel)

**Colour Palette**

Strictly adhere to only using black (#000000) and white (#ffffff).

**Size Consistency**

Sprites must fit within the following sized tiles and aim to fill up as much space as possible within the tiles.
* Player character - 32x32
* Platforms - 32x96
* Paint bucket - 16x16
* Stars - 16x16
* Portal - 48x48
* Background - 960x640
<img width="671" alt="Screen Shot 2023-05-07 at 10 09 23 pm" src="https://user-images.githubusercontent.com/127713300/236682743-f9bd48a1-42aa-40a7-8721-83128e5ed5e1.png">

**Animations**

General guidelines:
* Animations are drawn in 8fps (this can be slightly altered after importing into Unity, but should not be changed drastically)
* Sprite sheets: each frame of the animation takes up one tile (according to size of sprite as detailed above) and horizontally laid out in sequence.

Animations required:
* Character walking
* Character jumping
* Portal swirl



**Background Art**

Backgrounds must have both black and white in them, and cannot be overly complex. Any aesthetic choices must take the level's platform placement into consideration. A border of the opposing colour must be used. Narrative is told through these backgrounds.

* Aspect Ratio/Canvas size - 240x160


### UI

**Menus and Buttons**

Buttons and menu panels will follow these guidelines:
* 1px border (but scaled up in final)
* Indented corners
* Bevel effect on the bottom

Examples:

<img width="556" alt="Screen Shot 2023-05-07 at 10 13 49 pm" src="https://user-images.githubusercontent.com/127713300/236682852-95f88fd9-c0cc-4e68-8316-2ef7748ee982.png">



**Font**

Disposable Droid BB (free for personal use) is used for all text in the game.

<img width="759" alt="Screen Shot 2023-05-07 at 10 21 06 pm" src="https://user-images.githubusercontent.com/127713300/236683254-6069c86d-ecc5-44e2-bd88-f1f7690d6ddf.png">

Font weights used for text in the UI:
* Title - bold
* Menu headings (paused/clear) - bold
* Words inside buttons (resume/quit etc) - regular
* Numbers inside buttons (level select buttons) - bold
* Any other text on screen - regular

___
Technical section by Adam Marsh, Stylisation section by Tinyan Ng with additions from Luke Holdsworth
