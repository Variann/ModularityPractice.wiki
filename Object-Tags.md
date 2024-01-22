A simple subsystem that allows you to add a tag to any object. This includes actors, widgets, even textures! (Though I don't know why you would add tags to textures... But you can!)

You can add/remove tags through the regular `AddTagsToObject` or `RemoveTagsFromObject` function. 
![image](https://github.com/Variann/ModularityPractice/assets/6917153/3f411b1c-cb95-43ac-b5ec-d9808130bda9)


You can also use `TagRelationship`'s to create tags that are incompatible with each other. Such as a `Alive` tag automatically being removed if a `Dead` tag is applied.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/17a1f573-b64e-4623-86bb-db82cfd8578d)

- The system also comes with a `Listener` system, which allows other objects to trigger gameplay logic when another objects tags are updated.
- There is a `TagHistory` system meant for development and aid debugging to help identify who added/removed tags for itself or another object.

## Base Classes
- O_TagRelationship - Relationship class to associate a relationship between a tag and other tags.