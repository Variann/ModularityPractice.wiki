You know what I hate? When multiple NPC's start speaking at the same time, overlapping each other and destroying your ears. This system attempts to fix that by managing ambient dialogue.

This system is not meant for important dialogue between the player and any important characters they are interacting with. Rather be used for random NPC's who might or might not be speaking to the player.

Both a subsystem and actor component which communicate with each other to help make sure only one dialogue is active, or at least only one dialogue is clearly audible. Multiple ambient dialogues can play, but their volumes will be adjusted for the highest priority and latest dialogue.

The component manages loading and defining dialogue options.
The subsystem manages how many dialogues can be spoken, ensuring higher priority dialogues are occurring over lower priority dialogues

## Classes
- AC_DialogueController - does not need children.
- DA_AmbientDialogue - Data asset to extend your dialogue sound files. This is the primary class you'll be making children of.
- DialogueManager_SubSystem - Subsystem for managing the dialogue.
- O_AmbientDialogueRequirement - Object to add requirements to your dialogue to trigger, used by DA_AmbientDialogue