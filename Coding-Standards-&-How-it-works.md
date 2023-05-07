### Coding standard and format

The game is coded in the programing language C# like most Unity made projects.

* camelCase is used for all scripts written by developers
* _snakeCase is used by all scripts written by Brad Power

In order to accommodate the colour switching through tags, all objects that have a need to swap colour have a parent object with at least 2 children objects. The parent object houses all functional scripts and colliders, whereas the child object names are BObjectName for black-coloured objects and WObjectName for white-coloured objects. This is so the children can have a different tag for the rest of the object. this allows us to turn off the sprite render without fear of turning off colliders also meaning the player won't fall suddenly. This is also the case as Game Objects can only have a single sprite renderer attached at a time, so using overlayed children allows us to change their sprites to accommodate both versions of the levels.

-------------------------------------------------------------------------------

### _Multi-layered Object example: Player_Actual_

Player_Actual (Parent)
* tag "PlayerColider"  This collider is what interacts with the world
* StarPickups This script is what scoops up the stars and stores the amount collected

BPlayer (Child)
* tag "Black"  This interacts with the ColourSwitcher script and when it activates, the script knows to turn on or off this object.
* Houses the animated black character sprite.

WPlayer (Child)
* tag "White"  This interacts with the ColourSwitcher script and when it activates, the script knows to turn on or off this object.
* Houses the animated white character sprite

-------------------------------------------------------------------------------------

_Other Objects that perform this action include:_

* The portal
* The Stars

The Objects in the scene that don't need to swap have two versions, a white and a black, each tagged appropriately so they appear and have colliders when they need to or disappear and become no clip when they aren't needed.

* Platforms
* Walls
* Spikes  

  
 

Written by Morgan McLaren

   