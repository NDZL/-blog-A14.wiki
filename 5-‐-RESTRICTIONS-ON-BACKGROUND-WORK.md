
<br>

<a name="bgwrestrict"></a>

## Restrictions on background work

This section is meant to cover a bunch of changes:
- "Background Work Disallowed Shortly After Entering Cached State" (all apps running on A14)
- "Apps Can Kill Only Their Own Background Processes" (all apps running on A14)
- "Additional Restrictions on Starting Activities from the Background" (for apps targeting API34+)

<a name="cachedstates"></a>
### CACHED STATES

In Android 14, background work is disallowed shortly after an app process enters a cached state. This change is designed to optimize battery life and performance further. When an app is in a cached state, the user is not actively interacting with it. Therefore, restricting background activities for such apps ensures that system resources are allocated to apps and services that the user is actively using. 

Such behavior matches another change, about the fact that the [System enforces cached-app resource usage](https://developer.android.com/about/versions/14/behavior-changes-all#cached-apps): by design, an app's process is in a _**cached state**_ when it's moved to the background and no other app process components are running.

Developers are advised to use WorkManager or JobScheduler to schedule background tasks with appropriate constraints and delays. They should also implement robust state management mechanisms to ensure that background tasks can be resumed or rescheduled appropriately when the app transitions out of the cached state. This is because - [as stated here](https://developer.android.com/about/versions/14/behavior-changes-all#cached-apps) - _Apps that use typical framework-supported lifecycle APIs – such as [services](https://developer.android.com/guide/components/services), [JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler), and [Jetpack WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) – shouldn't be impacted by these changes_.

Let's put this to work!

I've set up a few ways to perform work in the background [in this routine](https://github.com/NDZL/A14-CHALLENGER/blob/2f8966de0120379d366b60b1f83e1a69c440c85e/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L340) 
- a Runnable object
- a Coroutine
- a Java thread
- a JobScheduler
- a WorkManager

The cached state started when the app was run in the background and the `onStop()` method was invoked.

![image](https://github.com/user-attachments/assets/d8adc34f-c7c8-49f6-92cf-b06534516f02)

In a run, the first three workers stopped between 2 and 3 minutes after the app entered the cached state.  Such time, however, is unpredictable, so it's unrepeatable.

![image](https://github.com/user-attachments/assets/8fc86d07-a339-4547-b454-ab35b30daa36)

Here is another run when even a Java thread-based counter was added, lasting around 10 minutes.

![image](https://github.com/user-attachments/assets/b510bdaf-f603-4139-aca6-db28b52b92b7)

So, don't rely on such low-hanging solutions since they might not work as expected!

As seen above, Google recommends using the standard lifecycle tools to manage work in the background. Unfortunately, JobSchedulers and WorkManagers are subject to a minimum periodic interval of 15 minutes.
If you try to make it faster, your value will be authored: `Interval duration lesser than minimum allowed value; Changed to 900000`.
Please take it as a clear message that a fast periodic job must be done in the foreground and that the background is the right place for slowly periodic tasks.

And yes! I could also see the WorkManager doing its work after 15 minutes!

![image](https://github.com/user-attachments/assets/35585ee9-f1fa-4a23-955c-e4cf2e10f327)
 
The JobScheduler also did its duty; it was called around every 12 minutes during my tests.

![image](https://github.com/user-attachments/assets/d12e0c2f-12fe-4449-abd6-d1b13e8d49df)



### KILLING OWN PROCESSES

To enhance security and system stability, Android 14 restricts apps to only killing their background processes. In previous versions, apps could kill processes of other apps, which could lead to instability and security risks. This change ensures that apps are more sandboxed and that no app can interfere with the operations of another, thereby improving overall system reliability. This means an app can no longer terminate processes belonging to other apps, even if it previously had the necessary permissions. The `killBackgroundProcesses` API usage [is given here](https://developer.android.com/about/versions/14/behavior-changes-all#kill-own-background-processes).

This restriction prevents malicious apps from forcefully terminating other apps' processes, which could lead to data loss, instability, or denial-of-service attacks. It also improves system stability by limiting an app's ability to interfere with other apps' processes. 

### ADDITIONAL RESTRICTIONS

To further enhance user experience and security, Android 14 imposes additional restrictions on starting activities from the background. Apps must meet specific criteria to launch activities while in the background. This change prevents apps from disrupting the user with unexpected activity launches and ensures that background activities do not interfere with the user’s current task. 

This builds upon previous Android versions that aimed to limit disruptive background activity and enhance the user experience. The new restrictions in Android 14 make it even more challenging for apps to launch activities without direct user interaction. 

The [Android documentation](https://developer.android.com/about/versions/14/behavior-changes-14#background-activity-restrictions) helps clarifying two cases when launching from the background is allowed under the new rules.

Also, see this [doc page](https://developer.android.com/guide/components/activities/background-starts).

Some code around this feature:
- First, you won't get an exception if you try to start an activity from the background, violating this restriction. Instead, you'll get a _warning_ like this `Background activity launch blocked`
I've created an **`App`** and its **`Companion`** for your convenience. To exercise the new feature, refer to [this piece of code ](https://github.com/NDZL/A14-CHALLENGER/blob/92ea6b9ceb1a4ff96a0fb751f2ebe2fe9394a6e1/companion/src/main/java/com/ndzl/a14companion/MainActivity.kt#L53).

It works as follows:
- `App` [sends a Pending Intent ](https://github.com/NDZL/A14-CHALLENGER/blob/e3b45a9125dbd1a2e0e523f45f6e51d456f73df3/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L330) to `Companion`. Then `App` goes in the background.
- `Companion` receives the Pending Intent and, after 10 seconds, executes it, staying in the foreground.
- If you don't set the _`setPendingIntentBackgroundActivityStartMode`_ flag mode when `Companion` executes the intent, the target activity is triggered but not brought up. The target activity is shown with the flag set instead, despite its app being in the background.






