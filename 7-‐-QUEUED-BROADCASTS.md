<br>

<a name="queuedbroadcasts"></a>

## Queued Broadcasts

Earlier in this blog I covered the [_cached states_](#cachedstates), and here I'm adding a deep dive into how context-registered broadcasts are queued while apps are cached. According to [Google documentation](https://developer.android.com/about/versions/14/behavior-changes-all#pending-broadcasts-queued) -  the system may place context-registered broadcasts in a queue when these broadcasts are set for delivery to an app that's in the cached state.

First, we need to understand [Context-Registered Broadcasts](https://developer.android.com/develop/background-work/background-tasks/broadcasts#context-registered-receivers). These broadcasts are registered _dynamically_ within an app's context **(using registerReceiver())** rather than being declared statically in the manifest. Also, Context-registered receivers receive broadcasts as long as their registering context is valid. 

For example, if you register within an _Activity_ context, you receive broadcasts as long as the activity is not destroyed. If you register with the _Application_ context, you receive broadcasts as long as the app runs.
When the app is not running, the system might queue these broadcasts until the app starts again.



