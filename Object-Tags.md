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
The plugin already automatically adds any tags you add as a LooseGameplayTag to the target if it is an actor and has a Ability component. This way, whenever you try to activate an ability and it has a `BlockingTag` or `RequiredTags`, then it'll automatically have the tag you added to the actor through the subsystem.

You will want to make your own `ASC` component and override the `OnTagUpdated` function and implement this logic:
![image](https://github.com/Variann/ModularityPractice/assets/6917153/ebded181-7560-4e99-9941-57fb73c57d51)
![image](https://github.com/Variann/ModularityPractice/assets/6917153/7c4d6667-2d35-4219-86f9-2c3b137c22f5)

This setup will ensure that abilities, effects and any other components of `GAS` will update the `ObjectTags` subsystem.

Though this won't handle `TagRelationship`'s, you'll have to integrate that yourself or manage the tags in a way to not include tags that might be in a complicated relationship.

# Performance
Virtually free. 
Inclusive call average costs:
- `GetObjectTags` - 12k calls, average time: 1.6 microseconds
- `AddTagToObject` - 9k calls, average time: 1.7 microseconds
- `RemoveTagsFromObject` - 9k calls, average time: 0.5 microseconds

# Changelog
## 1.1
- `ObjectTags` is now a TMap instead of a TArray. Significantly improving performance in some scenarios.
- Improved `ExternalTags` support.
- Better `GAS` implementation.

# Todo
- Console commands to add/remove tags. This would take in a number and a string. The number representing how far a line trace should go forward to find an actor to perform the command on, and the string being the tag. If the number is 0, apply to the player controller pawn.
- Temporary tags, any tags applied can have a timer associated with it and it'll automatically remove itself.
- Tag Values, any applied tag can get a value associated with it and the value can be updated at any time.
- Extract tag relationship into its own system so it can be used with any tags container. This will greatly improve GAS support.
- Better cross-world support. Right now, it's bound to the level and some objects aren't bound to the level, so their tags are getting removed.