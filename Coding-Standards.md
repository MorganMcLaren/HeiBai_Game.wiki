### Coding standard and format

The game is coded in the programing language C# like most Unity made projects.

* camelCase is used for all scripts written by developers
* _snakeCase is used by all scripts written by Brad Power

In order to accommodate the colour switching through tags, all objects that have a need to swap colour have a parent object with at least 2 children objects. The parent object houses all functional scripts and colliders, whereas the child object names are BObjectName for black-coloured objects and WObjectName for white-coloured objects. This is so the children can have a different tag for the rest of the object. this allows us to turn off the sprite render without fear of turning off colliders also meaning the player won't fall suddenly. This is also the case as Game Objects can only have a single sprite renderer attached at a time, so using overlayed children allows us to change their sprites to accommodate both versions of the levels.

Written by Morgan McLaren

   