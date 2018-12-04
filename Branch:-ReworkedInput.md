# Overview
The ReworkedInput branch drastically changes the way input from the user is handled. The old implementation used Commands to set the character's State when Input was received. Commands have been removed completely from this branch for simplicity -- each State now implements its own controls and has the ability to set a different state to the player when necessary. The input loop will simply listen for key presses and pass them along to whatever state is currently set. Read on for a more in-depth explanation of the code in this branch.

# The Player
