**UNFINISHED PLUGIN**

You know what I hate? When multiple NPC's start speaking at the same time, overlapping each other and destroying your ears. This system attempts to fix that by managing ambient dialogue.

This system is not meant for important dialogue between the player and any important characters they are interacting with. Rather be used for random NPC's who might or might not be speaking to the player.

Both a subsystem and actor component which would communicate with each other to help make sure only one dialogue is active.

The component manages loading and defining dialogue options.
The subsystem manages how many dialogues can be spoken, ensuring higher priority dialogues are occurring over lower priority dialogues