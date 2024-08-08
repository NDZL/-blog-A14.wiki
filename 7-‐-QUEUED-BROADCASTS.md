<br>

<a name="queuedbroadcasts"></a>

## Queued Broadcasts

Earlier in this blog I covered the [_cached states_](#cachedstates), and here I'm adding a deep dive into how context-registered broadcasts are queued while apps are cached. According to [Google documentation](https://developer.android.com/about/versions/14/behavior-changes-all#pending-broadcasts-queued) -  the system may place context-registered broadcasts in a queue when these broadcasts are queued for delivery to an app that's in the cached state.



