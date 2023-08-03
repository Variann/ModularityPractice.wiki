LayeredUI is an alternative way of adding widgets to the screen and managing them.
This adds a project setting where you associate a tag with a ZOrder, then you add a widget to the screen using a tag instead of an integer.

This can drastically reduce those moments where  you're adding widgets to the screen, but their order is incorrect and having to find out where the `AddToViewport` function is or keeping track of all ZOrder's for your project.