# Design parameters
The quest system is a game instance subsystem, meant to be interacted with from anywhere, but primarily inside a Flow graph.

The quest system has the following requirements:
1. Serialization
2. Reusable components to create complex and consistent game behavior.
3. Multi-world travel with no data loss.
4. Simple to use and easy to follow design process.

 The components that build a quest are the following:

* The quest itself
  * Quests can be failed.
  * Quests can have requirements.
  * Quests do not have rewards. Rewards should be selected/granted through UI and other Flow nodes that can easily be connected to the `Completed` pin on the quest node.

* The task to complete the quest
  * Some tasks can be optional. Technically all tasks can be optional, it is up to your system to call "Complete Quest" if you make every task optional.
  * Tasks can be failed.
  * Tasks can use instanced objects for their requirements and fail conditions.

* The subsystem
  * All functions and data is designed to live inside the quest subsystem.

* Flow nodes
  * Quests and tasks are meant to be designed inside of the quest node, then if you need to listen or progress a task, you use the appropriate nodes. You can look inside these nodes to see how they interact with the quest system.

* (Optional) Link the quest to a quest chain. (This feature is not yet implemented)

It's now up to your code to retrieve the actor or controller to use the interface function. From there, you can start using the component.

# Flow interaction
![image](https://github.com/Variann/ModularityPractice/assets/6917153/cedcfa3b-1fd1-4354-a043-6230710cb6c3)
![image](https://github.com/Variann/ModularityPractice/assets/6917153/a0c26f72-030a-451d-883c-e764bebdf1d5)


The `StartQuest` node will display the title and all tasks and required progress from the quest asset. There are other nodes that will progress, listen to, or retrieve the current state of a quest or task.

# Base Classes
- `QuestSubSystem` - Game instance subsystem that handles and stores all quests. Majority of the functions you will be calling can be found in this class.
- `DA_Quest` - The asset that defines your quest and its tasks, requirements, fail conditions, rewards and other data.
- `FN_AddTaskToQuest` - Not recommended to use, your quests should not have dynamic tasks as it just complicates QA.
- `FN_ListenToTask` - Listens to a quest tasks progress.
- `FN_ProgressTask` - Progresses a task by a set amount.
- `FN_Quest` - The quest node. This is customized to show the quest title and its tasks inside the node.
- `O_TaskFailConditionBase` - Base class to create fail conditions for tasks.
- `O_TaskRequirementBase` - Base class to create requirements for a task.

# ImGui
I've made a ImGui debugger using my fork of the ImGuiBlueprint project. Refer to the front wiki page for how to activate the debuggers.

# Known bugs:
- The `StartQuest` node might cause crashes when in standalone mode. This crash does not happen in packaged builds.

# Change log
## 1.2
- Quests are now stored in a `TMap`
- Removed support for dynamic tasks. This was just complicating QA.
- All the subsystem functions are now static.
- Rewards have been removed, should be handled through UI and/or flow nodes.

## 1.1
- Quest component changed to subsystem.
- Added Vislog support.
- Added `EditorAssistant` support.
- Custom thumbnail for quests added.
- `FE_CommonData` has been split into two for dialogue and quests.
- Tasks now use instanced objects for conditions and requirements