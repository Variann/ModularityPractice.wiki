LayeredUI is an alternative way of adding widgets to the screen and managing them.
This adds a project setting where you associate a tag with a ZOrder, then you add a widget to the screen using a tag instead of an integer.

This can drastically reduce those moments where  you're adding widgets to the screen, but their order is incorrect and having to find out where the `AddToViewport` function is or keeping track of all ZOrder's for your project.

It also attempts to bring some of the CommonUI design concepts to normal widgets via an interface, for example the Activate/Deactivate states.

Due to how the layering system works, widgets are rarely hard referenced across classes, other classes can also remove widgets from specific layers without referencing the class. Drastically reducing the amount of hard references through out your project.