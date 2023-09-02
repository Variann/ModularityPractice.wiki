This plugin shares a lot of similar concepts and terminology as the Significance Manager plugin, but takes some different approaches to the same ideas.

# What is it?
- An actor component that allows an actor to resolve how significant or important it is in the scene. For example, evaluating whether or not a particle effect should be spawned.
- It is heavily multithreaded, with only functions that would modify any UObject going onto the game thread, such as ImportanceUpdated
	- Runs its EvaluateSignificance on a background thread or the game thread depending on your settings.
	- Can forcibly call EvaluateSignificance on the game thread in case you need it evaluated immediately.

# How to use
1. Add the AC_PerformanceDirector component onto your actor.
2. Go into the details panel and setup your settings.
3. Go into your actor and implement I_PerformanceDirector and override all three functions.
4. Call StartTracking or StopTracking to start evaluating its importance.

# How will it improve performance?
The goal is to bring something similar to the Significance Manager plugin, which is used in many games, including Fortnite.
When you start tracking, a timer is started going off at the interval you've set, then on another thread it'll ask what the actor "thinks" it's importance is. This is asked through I_PerformanceDirector->EvaluateImportance.
If it's importance has changed from its old importance, it'll receive an update from I_PerformanceDirector->ImportanceUpdated.

The important part is that importance update. You will only gain performance if you are disabling enough things to outweigh the tracking and update cost (Which is very minimal), this could mean disabling tick, physics, collision, shadows, etc.
The only game thread overhead you will get while using the BackgroundThread setting is the timer the component is using. That's it. Sure, there is a little bit of a cost to create the async task, potentially waking up a thread and so forth, but in general this will greatly help manage performance and alleviate stress off of the game thread and render thread (depending if you update visuals).

Common ways to evaluate importance is by checking if the actor has recently been rendered or how far away the actor is from the player character.

Multithreading is a tedious and annoying task, which leads to many developers not doing any multithreading for their project. This system does help alleviate that since it brings such a simple interface to do light multithreading and removing work from the game thread.

# Notes
- If you over-use the system (As in, too many actors with extremely short timers) you can overload the amount of threads available and the AsyncTask will start moving some of the tasks onto the game thread.
- This system will keep improving into the future as the average CPU has more threads and are getting faster.