# Movement
The movement is a rigidbody within a 2D tile map with a custom movement script utilising 2D vector movement through a player input control scheme different to the normally used one provided by the Unity system.

### Player
The player uses a Up, Down, Left & Right movement without the ability to strafe diagonally. At this point the players can only move in one direction at a time meaning they need to re-press the key to move, no holding down a button while using another.

### Hazards
Hitting a hazard, such as spikes, kills the player and bring up the death screen which allows you to exit out of the level or restart the level you're on.