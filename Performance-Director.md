This plugin shares a lot of similar concepts and terminology as the Significance Manager plugin, but takes some different approaches to the same ideas.

# What is it?
- An actor component that allows an actor to resolve how significant or important it is in the scene. For example, evaluating whether or not a particle effect should be spawned.
- It is heavily multithreaded, with only functions that would modify any UObject going onto the game thread, such as ImportanceUpdated
	- Runs its EvaluateSignificance on a background thread or the game thread depending on your settings.
	- Can forcibly call EvaluateSignificance on the game thread in case you need it evaluated immediately.