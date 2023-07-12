A simple game instance subsystem which keeps track of a players experience with a certain entity, such as a character or faction.

Technically this can be repurposed for a player leveling system, the only caveat is the naming scheme for everything doesn't make sense for a leveling system.
For some projects, it might make more sense to convert the subsystem into an actor component.

Experience, levels and statuses are dictated inside a data table, with the subsystem keeping track of the data and providing the functions.