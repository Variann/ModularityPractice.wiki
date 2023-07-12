A simple game instance subsystem which keeps track of a players experience with a certain entity, such as a character or faction, similar to World Of Warcraft's Reputation system.
This can also track the status and what each level means, so level 1-5 could be Honored and 6-10 could be Exalted.

Technically this can be repurposed for a player leveling system, the only caveat is the naming scheme for everything doesn't make sense for a leveling system.
For some projects, it might make more sense to convert the subsystem into an actor component.

Experience, levels and statuses are dictated inside data assets, with the subsystem keeping track of the data and providing the functions.

The entire system is multithreaded and uses soft references. This plugin is one of my practice-grounds for multithreading (Even though this system is simple enough that it doesn't really need it).

## Technical
- Experience is cumulative, it does not reset when a player reaches a new level.