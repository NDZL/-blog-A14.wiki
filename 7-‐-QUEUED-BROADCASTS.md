<br>

<a name="queuedbroadcasts"></a>

## Queued Broadcasts

Earlier in this blog, I covered the [_cached states_](#cachedstates), and I'm adding a deep dive into how context-registered broadcasts are queued while apps are cached. According to [Google documentation](https://developer.android.com/about/versions/14/behavior-changes-all#pending-broadcasts-queued) -  the system may place context-registered broadcasts in a queue when these broadcasts are set for delivery to an app that's in the cached state.

First, we need to understand [Context-Registered Broadcasts](https://developer.android.com/develop/background-work/background-tasks/broadcasts#context-registered-receivers). These broadcasts are registered _dynamically_ within an app's context **(using registerReceiver())** rather than being declared statically in the manifest. Also, Context-registered receivers receive broadcasts as long as their registering context is valid. 

For example, if you register within an _Activity_ context, you receive broadcasts as long as the activity is not destroyed. If you register with the _Application_ context, you receive broadcasts as long as the app runs.
When the app is not running, the system might queue these broadcasts until the app starts again, providing a clear understanding of the system's behavior.

However, witnessing this queuing feature in action is more complex than one might think. It requires the app to be in a cached state without being killed. I used a couple of tricks that worked for me:
- I set the battery at a lower level `adb shell dumpsys battery set level 12`
- I opened several apps and used them intensively, e.g. watching videos on YouTube
More or less consistently, this sent my A14Challenger app into the cached state (counters stopped adding up). Not all types of broadcasts are subject to this delayed process; as an example, Google cites _less important system broadcasts_ such as [ACTION_SCREEN_ON](https://developer.android.com/reference/android/content/Intent#ACTION_SCREEN_ON) are deferred while the app is in a cached state.

Let's read together the following logcat where I captured a queued broadcast

![image](https://github.com/user-attachments/assets/444a3e3d-4d9e-4f5c-9582-e509da875778)


- At 17:27:56, my sample app entered the background. Then I disconnected the device from the power cable and manually switched off the screen.
- Soon after, I got the SCREEN_OFF event. Recall that SCREEN_OFF means "when the device becomes non-interactive."
- Before 17:30:08, I turned the device on and held on to the launcher for a while - this doesn't get logged
- At 17:30:08, I switched to the A14Challenger app, which was still in the background. Only then were the SCREEN_OFF and SCREEN_ON events delivered to my app almost concurrently.

[Refer here](https://github.com/NDZL/A14-CHALLENGER/blob/d82e1ab45544fa3398ca23d40ebf7c69a4b3d882/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L293) to replicate this behavior.

It's also relevant to note that essential broadcasts declared in the manifest temporarily remove apps from the cached state for delivery.

