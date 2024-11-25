Documentation has been moved:
https://varian.gitbook.io/varian-docs/flow-extension
***


Dialogue is only handled through dialogue nodes inside of flow graphs, but there are external ways of interacting with the system.

A common tool utilized in dialogue systems are conditions and events. Events are easy as you have the output pins for each dialogue option, conditions are a little bit more complicated.

* Conditions are instanced UObjects, allowing you to modify variables per-node, and allows for multiple classes so you can have multiple conditions.

# Design parameters
The system is designed to be pretty simple. For now, the example project is mimicking the style of Monster Prom and Hades, but long-term I want it to be as complex as the dialogue you can find in Witcher 3 and Cyberpunk 2077.

Example:
![image](https://github.com/Variann/ModularityPractice/assets/6917153/aa7323e6-af56-47c8-bce6-689ea857a2e2)

Here is a much more complex implementation with some things customized. I have also utilized EditorScriptingTools to add the in-game UMG widget to the details panel to see a preview of how the dialogue text box and the buttons will look like in-game, all while inside the editor.

![image](https://github.com/Variann/ModularityPractice/assets/6917153/070857e6-7c8e-4f1a-98cb-1aab0ee58145)

# Base Classes
- DA_DialogueCharacter - Contains all data revolving a character. This is meant to be modified for your project.
- FN_DialogueBase - The base node for dialogue boxes. This node is customized to have the output pins automatically populate with the dialogue options.
- O_DialogueConditionBase - Object that handles the conditions for a dialogue option to appear.

# Change log
## 1.1
Added `EditorAssistant` support.

# Todo
- Option `GUID` should be more descriptive about where the option can be found in the project. For example; GraphClassName-CharacterName-OptionText-NodeGUID-OptionGUID