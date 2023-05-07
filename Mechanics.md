# Collectibles
### Paint Bucket
Paint bucket collectibles are used to change from the white colour scheme to the black colour scheme and make up the primary core mechanic of the game as well as form the first part of the core gameplay loop. Objects in the scene that are the opposite colour as the paint bucket disappear and become intangible while objects of the opposite colour appear and become tangible. Alongside this, the background becomes, predominantly, the same colour as the bucket used. Some items, such as the player, the goal and hazards, are always visible and tangible in both modes.

### Stars
Star collectibles are optional collectibles the player can earn from level to level. You can collect three stars per level and collecting all three stars will reward the player with an alternative level select button that shows you have collected all three stars on that level previously.

# Movement
The movement is a rigidbody within a 2D tile map with a custom movement script utilising 2D vector movement through a player input control scheme different to the normally used one provided by the Unity system.

## Player
The player uses either the Up, Down, Left & Right or W, S, A & D movement keys. Up and W are used to jump, and space can be used also. The player is able to jump diagonally but are restricted to moving side to side on the ground like most traditional platforming games

The player is unable to walk through wall hazards or platforms and must use these two objects to avoid hazardous spikes and falling to their death in order to reach the goal at the end of the level, in the form of a portal.

# Hazards
Hitting the hazard - burning flames - kills the player and instantly resets the level. Falling out of the map also resets the level.

## Walls
Walls are like hazards as they make traversing the map harder. However, they do not kill the player and instead act as a physical barrier which prevents you from travelling in certain directions. They can also be used like platforms.

# Platforms
Platforms, when revealed, are able to be stood on by the player. Jumping between platforms in order to reach the goal at the end of the level forms the second part of the core gameplay loop.

# Goal
Reaching the goal, a spinning portal, brings up a small menu screen called "the win screen" which allows the player to quit back to the main menu or move on to the next level.
___
Written by Adam Marsh