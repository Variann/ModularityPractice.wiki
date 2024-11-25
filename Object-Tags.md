Documentation has been moved:
https://varian.gitbook.io/varian-docs/object-tags
***


A simple subsystem that allows you to add a tag to any object. This includes actors, widgets, everything that derives from `UObject` can have a tag!

You can add/remove tags through the regular `AddTagsToObject` or `RemoveTagsFromObject` function. 
![image](https://github.com/Variann/ModularityPractice/assets/6917153/3f411b1c-cb95-43ac-b5ec-d9808130bda9)


You can also use `TagRelationship`'s to create tags that are incompatible with each other. Such as a `Alive` tag automatically being removed if a `Dead` tag is applied.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/17a1f573-b64e-4623-86bb-db82cfd8578d)

- The system also comes with a `Listener` system, which allows other objects to trigger gameplay logic when another objects tags are updated.
- There is a `TagHistory` system meant for development and aid debugging to help identify who added/removed tags for itself or another object.

# Base Classes
- O_TagRelationship - Relationship class to associate a relationship between a tag and other tags.

# GAS integration
The plugin already automatically adds any tags you add as a LooseGameplayTag to the target if it is an actor and has a Ability component, but not the other way around. This way, whenever you try to activate an ability and it has a `BlockingTag` or `RequiredTags`, then it'll automatically have the tag you added to the actor through the subsystem.

To have the subsystem pick up any tags that GAS applies, you will want to make your own `ASC` component and override the `OnTagUpdated` function and implement this logic:

![image](https://github.com/Variann/ModularityPractice/assets/6917153/ebded181-7560-4e99-9941-57fb73c57d51)
![image](https://github.com/Variann/ModularityPractice/assets/6917153/b4251317-c7df-4b67-b2f1-2f2e87442dc7)

This setup will ensure that abilities, effects and any other components of `GAS` will update the `ObjectTags` subsystem.

Though this won't handle `TagRelationship`'s, you'll have to integrate that yourself or manage the tags in a way to not include tags that might be in a complicated relationship.

# Console commands
- `AddTag` and `AddTagToPlayer` : Adds a tag to the actor in front of the camera or the player. This accepts 2 optional floats. A value to assign to the tag, and a duration.
- `RemoveTag` and `RemoveTagFromPlayer` : Remove a tag from the actor in front of the camera or the player.
- `ToggleViewActorTags` : Toggle drawing text over all actors in the level with their tags.

# Performance
Virtually free. 
Inclusive call average costs:
- `GetObjectTags` - 12k calls, average time: 1.6 microseconds
- `AddTagToObject` - 9k calls, average time: 1.7 microseconds
- `RemoveTagsFromObject` - 9k calls, average time: 0.5 microseconds

# Changelog
## 1.3
- Added console commands to add/remove tags
- On-Screen debugger overlay to display the tags of an actor over them
- State tree tasks and conditions
- Vislogger support
- Actor component to add default tags to placed actors in a level

## 1.2
- Tags can now be applied temporarily with a set timer.
- Tags can now have values associated with them.
- Subsystem is no longer level bound, meaning it can keep track of tags for objects that aren't destroyed when a new level is loaded, such as the game instance.
- Added helper functions for evaluating tag relationships
- Added ImGui debugger

## 1.1
- `ObjectTags` is now a TMap instead of a TArray. Significantly improving performance in some scenarios.
- Improved `ExternalTags` support.
- Better `GAS` implementation.