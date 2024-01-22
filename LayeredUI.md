LayeredUI is an alternative way of adding widgets to the screen and managing them.
This adds a project setting where you associate a tag with a ZOrder, then you add a widget to the screen using a tag instead of an integer.

This can drastically reduce those moments where  you're adding widgets to the screen, but their order is incorrect and having to find out where the `AddToViewport` function is or keeping track of all ZOrder's for your project.

It also attempts to bring some of the CommonUI design concepts to normal widgets via an interface, for example the Activate/Deactivate states.

Due to how the layering system works, widgets are rarely hard referenced across classes, other classes can also remove widgets from specific layers without referencing the class. Drastically reducing the amount of hard references through out your project.

# How to use
Much like the other systems in this repo, it uses a subsystem. This one is a local player subsystem, so it is wiped and reset each time the player changes player controllers, which is conveniently also the time you want to wipe all references to widgets.

Go into your project settings -> Game -> LayeredUI Settings and configure your `Layer Map`. It does not matter the order in the array, what matters is the number, which is your ZOrder.

The system uses two functions, `Add Widget To Layer` (There is also an async version available) and `Remove Widget From Layer`.

Widgets participating in this system can use the optional I_WidgetCommunication interface, which only has one function but can be extended.
- `Allow Multiple Instances` can prevent a widget from being added multiple times to the screen, even on different layers.

## Slots
Whenever you add a widget to a layer, it will first check if a "slot" is using that tag.

In this example, a Overlay has been registered for the `UI.Layer.Timeline` layer and a CommonUI stack has been registered for `UI.Layer.Settings`, which means whenever we add these two widgets, they will be added as children to those slots.
![image](https://github.com/Variann/ModularityPractice/assets/6917153/84e162ee-2edf-4e26-945f-a3c9a1e9e8df)
![image](https://github.com/Variann/ModularityPractice/assets/6917153/3ff2d143-f9ef-4728-8933-eb19c0edbb62)
![image](https://github.com/Variann/ModularityPractice/assets/6917153/7ee60259-a5e6-4b7b-9c02-eeb2c6597ac2)


# Notes:
- The entire system lives in C++, there's no blueprint classes for this system, but the subsystems functions are accessible in Blueprints.
- `Get/Set Widget Layer Data` might get deprecated, the system used to rely on the struct to remove a widget from a layer but it does not need it anymore, removing any necessity for these two functions.

## Base Classes
- W_UI_Manager - An optional UI manager widget with a similar goal to Lyra's UI manager to simplify layering.