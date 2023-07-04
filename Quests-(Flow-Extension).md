## Concept
The quest system lives in a component that can technically live anywhere, but is meant to live on the player controller, as it is common to have quests follow the player no matter what actor they are possessing. This almost became a game instance subsystem, but with plans of multiplayer support, it made more sense to have the system live on a actor component.

The quest system has the following requirements:
1. Serialization
2. Reusable components to create complex and consistent game behavior.
3. Multi-world travel with no data loss.
4. Dynamic quests and tasks.
5. Networking might get worked on once Flow has good documentation or
updated its example project to give an example of multiplayer. As of
right now (June 2023) Flow is not very clear on how networking is
supposed to work or how it is supposed to be handled.

 The components that build a quest are the following:

* The quest itself
  * Quests can be failed.
  * Quests can have requirements.
  * Quests can be repeated.
  * Quests can have a time limit.

* The task to complete the quest
  * Some tasks can be optional. Technically all tasks can be optional, it is up to your system to call "Complete Quest" if you make every task optional.
  * Tasks can be failed.
  * Tasks can be dynamically added or removed from a quest.
  * Tasks can be reset and repeated.
  * Tasks can have a time limit.

* The component
  * All functions and data is designed to live inside the component.

* Flow nodes
  * Quests and tasks are meant to be designed inside of the quest node, then if you need to listen or progress a task, you use the appropriate nodes. You can look inside these nodes to see how they interact with the quest system.

* (Optional) Link the quest to a quest chain.
* (Optional) A reward or punishment to grant to the player.
  * Rewards or punishments can be dynamically added or removed.

 Quests, tasks and chains are NOT designed to have multiple copies of
 each object being progressed by the player at the same time.
 They are all designed to be single objects.

 Quests are designed to be inside their own flow graph, especially those
 that can be repeated, but is not required.
 
 ---

 The logic flow is designed to all go through the component, so everything
 is easily callable from practically anywhere.

 For world traversal, all quest data is stored in a easily modifiable struct
 which can be stored in the game instance and then restored once the player
 has moved levels.

 This system is meant to live as much as possible inside of C++, but can
 have blueprint children. It is still advised to store all variables and
 functions in C++ and then create a way for Blueprint to work with your
 C++ data.
 It is also meant to live on the player controller