***
**This plugin is no longer maintained, I have replaced it with a Mass system**
***

This plugin shares a lot of similar concepts and terminology as the Significance Manager plugin, but takes some different approaches to the same ideas.

# What is it?
- An actor component that allows an actor to resolve how significant or important it is in the scene. For example, evaluating whether or not a particle effect should be spawned.
- It is heavily multithreaded, with only functions that would modify any UObject going onto the game thread, such as `ImportanceUpdated`
	- Runs its `EvaluateSignificance` on a background thread or the game thread depending on your settings.
	- Can forcibly call `EvaluateSignificance` on the game thread in case you need it evaluated immediately.

# How to use
1. Add the `AC_PerformanceDirector` component onto your actor.
2. Go into the details panel and setup your settings.
3. Go into your actor and implement `I_PerformanceDirector` and override all three functions.
4. Call `StartTracking` or `StopTracking` to start evaluating its importance.

# How will it improve performance?
The goal is to bring something similar to the Significance Manager plugin, which is used in many games, including Fortnite.
When you start tracking, a timer goes off at the interval you've set, then on another thread it'll ask what the actor "thinks" it's importance is through `I_PerformanceDirector` -> `EvaluateImportance`.
If it's importance has changed from its old importance, it'll receive an update from `I_PerformanceDirector` -> `ImportanceUpdated`.

You will only gain performance if you are disabling enough things to outweigh the tracking and update cost (Which is very minimal), this could mean disabling tick, physics, collision, shadows, etc.
The only game thread overhead you will get while using the `BackgroundThread` setting is starting the timer the component is using. There is a tiny cost on the game thread, but in general this will greatly help manage performance and alleviate stress off of the game thread and render thread (depending if you update visuals).

Common ways to evaluate importance is by checking if the actor has recently been rendered, if the actor is behind the player or how far away the actor is from the player.

Multithreading is a tedious task, which leads to many developers not doing any multithreading for their project. This system helps alleviate that by bringing such a simple interface to do light multithreading and removing work from the game thread.

# Notes
- If you over-use the system (As in, too many actors with extremely short timers) you can overload the amount of threads available and the AsyncTask will start lagging your game thread. In general, your code should take less time to execute than the timer interval is going off. So if your code takes 1.2 MS to complete, but the timer is going off every 1 MS, you will overload the system.
- This system will keep improving into the future as the average CPU has more threads and are getting faster.
- If the timer is set to 0, then it'll run on tick, but keep in mind that multithreading on tick "does" work for some time, but you will start randomly crashing. This is why when tick is enabled, the importance evaluation is ran on the game thread.
- The biggest bottle neck will be the `EvaluateImportance` function, and thus should be highly optimized. I highly recommend you override that function inside C++ and perform your evaluation in there as every ounce of performance will really matter if you want to use this for hundreds of actors.

# ImGui
I've made a ImGui debugger using my fork of the ImGuiBlueprint project. Refer to the front wiki page for how to activate the debuggers.