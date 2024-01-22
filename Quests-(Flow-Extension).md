## Design parameters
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
    * It's not suggested to add tasks to a quest, as that complicates the design process. You should instead create all the tasks inside the quest, but have them be disabled or hidden in some way until you want to "add" them to the quest.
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

 Quests are designed to be inside their own flow graph, then used as sub graphs, especially those that can be repeated, but is not required. All you need is a reference to the quest data asset.

## How to use
1. Add the QuestManager component to your actor or controller.
2. Add the I_FlowQuest interface to the same class the quest manager lives on.
3. Override the GetQuestComponent function and pass in the quest manager component.

It's now up to your code to retrieve the actor or controller to use the interface function. From there, you can start using the component.

# Flow interaction
![image](https://github.com/Variann/ModularityPractice/assets/6917153/cedcfa3b-1fd1-4354-a043-6230710cb6c3)
![image](https://github.com/Variann/ModularityPractice/assets/6917153/a0c26f72-030a-451d-883c-e764bebdf1d5)


The StartQuest node will display the title and all tasks and required progress from the quest asset. There are then other nodes that will progress, listen to, or retrieve the current state of a quest or task.

# Base Classes
- QM_CoreQuestManager - Blueprint Actor component that handles and stores all quests.
- DA_Quest - The asset that defines your quest and its tasks, requirements, fail conditions, rewards and other data.
- FN_AddTaskToQuest - Not recommended to use, your quests should not have dynamic tasks as it just complicates QA.
- FN_ListenToTask - Listens to a quest tasks progress.
- FN_ProgressTask - Progresses a task by a set amount.
- FN_Quest - The quest node. This is customized to show the quest title and its tasks inside the node.