On the right you'll find each plugins dedicated wiki page. On this page you'll find some of the more commonly shared concepts.

## Style guide
I have tried to follow the popular [UE5 Style Guide](https://github.com/Allar/ue5-style-guide). Though I may sometimes accidentally or purposefully sway from it. I am very open to criticism, if something is confusing or inconsistent, don't hesitate to let me know.

## My view on hierarchy
Blueprints are an amazing tool and many people prefer to stay at a blueprint level. This is why whenever I make a parent file that is meant to have children, I sometimes make a blueprint parent, which then any future blueprints are meant to derive from.
This also makes it simpler for people only working in blueprints to modify the base behavior of most things. Since I try to stay inside of C++, I rarely touch the blueprint parents.

## Example Project
- Pressing 1 will execute `ImGui.ToggleInput` console command, or you can type it out yourself. This will allow you to interact with the top bar menu that will show some of the ImGui tools I've made for some of the systems, primarily the `Quest` system and `PerformanceDirector`
- Most of the systems start at either `BP_ThirdPersonCharacter` or `PC_BasicController` (Both are blueprints, you can use Ctrl + P to bring up the search menu).
- Some plugins, such a the `PerformanceDirector` have their own maps to give an example of their use case.

## [Editor Assistant](https://github.com/Variann/ModularityPractice/wiki/Editor-Assistant)
A plugin that is simplifying a lot of plugin development for me is `EditorAssistant`. This will automatically expose the majority of classes in most of the plugins that are meant to have plenty of children into the content browser context menu and allowing any class to have custom thumbnails. This avoids a lot of boring boilerplate code required for each plugin, and allows blueprints to be put into the content browser context menu.