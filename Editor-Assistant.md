(This plugin is still under development)

The `EditorAssistant` (EA) is a plugin that extends the editor and provides a few abstract widgets to help create editor utility widgets.

This includes:

- Adding custom entries to the content browser context menu without touching C++. Can also have plugins auto populate this without referencing the plugin by just using custom metadata.
- Override the thumbnail of assets in the content browser.
- Dropdown menu in the level editor toolbar for specified maps and editor utility widgets.
- Base widgets to quickly create “Assistant” utility widgets.

# Credits:
- Thanks to MKLabs for some of the code I'm using for the content browser extension.
- Thanks to Erlite from the Unreal Engine discord for helping me with some of the thumbnail property code.

# Content Browser

The config will automatically try to populate itself when the engine is loaded and will automatically append the name of the plugin at the beginning of the path so everything is put under the same category.

To have the config discover classes, metadata can be added to the UCLASS like so:

![image](https://github.com/Variann/ModularityPractice/assets/6917153/922f9780-c5b4-496c-807d-f90e8ed813ef)

Available `UCLASS` metadata:

- `ContextMenuCategory`: What category should the entry be made inside of.
- `ContextMenuEntryName`: The name of the entry. The | character can be used to create submenus, such as `Widgets|Text` will create a `Widgets` category and put the `Text` entry inside of it.
- `ContentMenuPrefix`: Prefix applied to the name of the asset.
- `ContextMenuAssetName`: Name to apply to the asset.
- `ContextMenuPostfix`: Postfix applied to the name of the asset.

Available `UPROPERTY` metadata:
- `ThumbnailOverride`: Only usable on UTexture2D properties. The thumbnail in the content browser and context menu entry will now be overridden by this texture.

This metadata can be added to any plugin without creating a reference to EA. Simply add the metadata and it’ll “just work”.

This is how I am simplifying a lot of my work as a developer by having this plugin automatically add the majority of my other plugin’s classes into the content browser’s context menu, because the traditional way requires so much boilerplate code.

* All classes using the metadata method will also be sorted automatically inside another entry inside of the category you’ve designated it to, labeled with the name of the plugin the class is from.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/255fe1a5-1a25-4265-a386-ac9d5a419257)

- This system has had the amazing benefit of helping people get used to naming schemes per project, since this system automatically fills in the prefix and postfix. People spend less time looking up a style guide to find out how to name their asset.

## Bugs
- You can't add an entry to an existing category that wasn't made by the plugin, such as the "User Interface" category, it'll just create another category with the same name. This seems to be more of a limitation of how the context menu is designed and/or the way I'm approaching it.
- Not a bug, but can be interpreted as one: Many factories are not coded correctly so that you can feed it a child class of the class the factory supports. This means if you wanted to create a child of a class that uses a special factory, most of the factories in most plugins and code base don't actually use the `Class` parameter in the `FactoryCreateNew` function. Meaning it is impossible to re-use the majority of factories to create children. The `ControlRigBlueprintFactory` is one example. Because of this, all assets use either the default data asset factory or the default blueprint factory and some assets might not receive the custom editors or tools that were made for them through the custom factory they were designed for. As far as I can tell, there's no way around this, or a catch-all solution since everyone creates their factories in their own ways. Because of this, I won't be supporting custom factories.

# Thumbnail renderer

There are three ways to override the thumbnail:

1. Use the `ThumbnailOverrides` map in the config settings.
2. For blueprints, the system will look for any `Texture2D` variable with the name “`ThumbnailOverride`” (Advised to use soft reference). This is primarily used for Blueprint programmers.
3. Use the `ThumbnailOverride` meta property specifier on a `UTexture2D` property to use for the thumbnail. (Advised to use soft reference).

![image](https://github.com/Variann/ModularityPractice/assets/6917153/462e2683-b837-4d69-9847-124e1db74a42)

The priority for what is chosen is also in the same order as above.

Example of a variable in a data asset using the metadata.
![image](https://github.com/Variann/ModularityPractice/assets/6917153/f635b14e-297c-4353-bd8c-77117512657f)

Example of a variable having the ThumbnailOverride and showing that it appears in the content browser context menu entry.
![image](https://github.com/Variann/ModularityPractice/assets/6917153/23a1b9e9-4741-4a2e-887d-d7326435f399)


You can even reference .uasset files from C++ without having the variable be visible in the editor.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/44e5595a-fcb7-44c4-af3a-864f1f2d420f)

![image](https://github.com/Variann/ModularityPractice/assets/6917153/8b567134-77e2-41ee-9589-b26f7e878de2)


## Bugs:

- After installing the plugin, the thumbnail might not load until the asset is opened or reloaded. You will want to make any changes to it so you get the little asterisk label and save the asset.
- Technically not a bug, but textures can be a very low LOD when first loaded. You will want to open the texture and set the `TextureGroup` to `UI`.
- In some scenarios after setting the texture to null, the thumbnail won't update. You will want to right click the asset -> `Asset Actions` -> Press `Clear Thumbnail`

# Editor Utility Widgets

It is becoming quite common practice to have a main “assistant” editor utility widget. These are widgets that are created to host majority of other utility widgets. The plugin comes with a few tools that are often used for these types of tools.
- Camera controls to help align the camera on a specific axis with a selected object, similar to Blender's gizmo controls. In the future, I do want to recreate Blender's gizmo inside of the Unreal level window.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/3753b96a-2c95-4f87-9c87-10f7e849efc0)

- Collision Vision, a useful tool for hiding all actors in the level and only showing those that match a specific collision response to help optimize collision channels.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/dd319f62-77c9-485b-a318-49bb5c26f07e)


# Editor
- Dropdown menu for specific maps

![image](https://github.com/Variann/ModularityPractice/assets/6917153/da4cd888-36a9-458c-a4d3-720397c19fb8)

- Dropdown menu for specific editor utility widgets

![image](https://github.com/Variann/ModularityPractice/assets/6917153/bbc5163c-998c-4ab9-bf5f-0204d64d2790)



# Todo
- Add "Template" option to the context menu entries. This would mean that whenever you make a class, it would use another class as a template to initialize any variables or functions. Essentially "duplicating" the template.
- A `Validate Asset` button in the toolbar, which would mimic the validation system used in my `Inventory Framework Plugin` asset.
- Sort context menu options alphabetically
- Open/toggle Editor Utility Widgets via keybinds.