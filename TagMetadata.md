A simple config system which stores metadata for tags inside `collections`.

`O_TagMetadataCollection`: This is the class that hosts a collection of metadata

Example:
![image](https://github.com/Variann/ModularityPractice/assets/6917153/2986badc-8373-4bcc-aa56-287d139d508a)

To have the system pick up your collection, go into `Project Settings` -> `Plugins` -> `TagMetadata Settings` and add your collection to the array.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/ae7b0a7a-d891-479d-aeb4-8f02e4972800)


`O_TagMetadata`: The object that is added to the tags Metadata array to grant the tag whatever data you want to add.

Example:

![image](https://github.com/Variann/ModularityPractice/assets/6917153/a279f60e-5d63-4df4-908b-75490d9fa006)

The system comes with three functions to retrieve the metadata:
![image](https://github.com/Variann/ModularityPractice/assets/6917153/f97a97d1-5ccc-43d5-a1a3-c0b931756be3)


Example to retrieve the metadata:
![image](https://github.com/Variann/ModularityPractice/assets/6917153/85ec9cc8-5d93-416e-9bed-af300a606da5)


## Notes
- All of the collections are hard referenced by the config, meaning they are loaded at all times. Be very mindful of what assets you are referencing and always use a soft reference.
- This system is meant for fixed variables, modifying any variables on the metadata objects during runtime is not recommended.

## Base Classes
- `O_TagMetadata` - The metadata object that will host your custom data.
- `O_TagMetadataCollection` - The collection that hosts the metadata objects and associates them with a tag.

# Change log:
## 1.1
- Collections now prevent identical tags.
- Added editor utility widget.
- Added `EditorAssistant` support