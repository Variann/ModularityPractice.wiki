A simple subsystem that allows you to add a tag to any object. This includes actors, widgets, even textures! (Though I don't know why you would add tags to textures... But you can!)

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

![image](https://github.com/Variann/ModularityPractice/assets/6917153/77154d42-f39f-433c-bb31-f170808f0e90)
![image](https://github.com/Variann/ModularityPractice/assets/6917153/0c395f5b-ac62-46e1-ba9e-b1bfb0438294)


But it can't automatically handle it the other way around, as in when you activate/end an ability and it applies/removes a tag off of the component, you might also want it to reflect in the `ObjectTags` subsystem.

To fix this, you'll want to make a child of `UGameplayAbility` and override `PreActivate` and `EndAbility` and implement this logic:

![image](https://github.com/Variann/ModularityPractice/assets/6917153/6546da7f-0e06-4e6f-94c3-28b6da939dc8)

Though this won't handle `TagRelationship`'s, you'll have to integrate that yourself or manage the tags in a way to not include tags that might be in a complicated relationship.

# Changelog
## 1.1
- `ObjectTags` is now a TMap instead of a TArray. Significantly improving performance in some scenarios.
- Improved `ExternalTags` support.
- Better `GAS` implementation.