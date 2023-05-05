#Collectibles
Paint bucket collectibles are used to change from the white colourscheme to the black colourscheme.
# Movement
The movement is a rigidbody within a 2D tile map with a custom movement script utilising 2D vector movement through a player input control scheme different to the normally used one provided by the Unity system.

## Player
The player uses either the Up, Down, Left & Right or W, S, A & D movement keys. Up and W are used to jump, and space can be used also. The player is able to jump diagonally but are restricted to moving side to side on the ground like most traditional platforming games

# Hazards
Hitting the hazard - burning flames - kills the player and instantly resets the level. Falling out of the map also resets the level.

## Walls
Walls are like hazards as they make traversing the map harder. However, they do not kill the player and instead act as a physical barrier which prevents you from travelling in certain directions. They can also be used like platforms.

#Platforms
Platforms, when revealed, are able to be stood on by the player. Jumping between platforms forms the second part of the core gameplay loop.