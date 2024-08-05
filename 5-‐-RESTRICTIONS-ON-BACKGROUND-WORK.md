
<br>

<a name="bgwrestrict"></a>

## Restrictions on background work

This section is meant to cover a bunch of changes:
- "Background Work Disallowed Shortly After Entering Cached State" (all apps running on A14)
- "Apps Can Kill Only Their Own Background Processes" (all apps running on A14)
- "Additional Restrictions on Starting Activities from the Background" (for apps targeting API34+)


### CACHED STATES

In Android 14, background work is disallowed shortly after once an app process enters a cached state. This change is designed to optimize battery life and performance further. When an app is in a cached state, the user is not actively interacting with it. Therefore, restricting background activities for such apps ensures that system resources are allocated to apps and services that the user is actively using. 

Such behavior matches another change, about the fact that the [System enforces cached-app resource usage](https://developer.android.com/about/versions/14/behavior-changes-all#cached-apps): by design, an app's process is in a _**cached state**_ when it's moved to the background and no other app process components are running.

Developers are advised to use WorkManager or JobScheduler to schedule background tasks with appropriate constraints and delays. They should also implement robust state management mechanisms to ensure that background tasks can be resumed or rescheduled appropriately when the app transitions out of the cached state. This is because - [as stated here](https://developer.android.com/about/versions/14/behavior-changes-all#cached-apps) - _Apps that use typical framework-supported lifecycle APIs – such as [services](https://developer.android.com/guide/components/services), [JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler), and [Jetpack WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) – shouldn't be impacted by these changes_.

### KILLING OWN PROCESSES

To enhance security and system stability, Android 14 restricts apps to only killing their background processes. In previous versions, apps could kill processes of other apps, which could lead to instability and security risks. This change ensures that apps are more sandboxed and that no app can interfere with the operations of another, thereby improving overall system reliability. This means an app can no longer terminate processes belonging to other apps, even if it previously had the necessary permissions.

This restriction prevents malicious apps from forcefully terminating other apps' processes, which could lead to data loss, instability, or denial-of-service attacks. It also improves system stability by limiting an app's ability to interfere with other apps' processes. 

### ADDITIONAL RESTRICTIONS

To further enhance user experience and security, Android 14 imposes additional restrictions on starting activities from the background. Apps must request explicit user permission or meet specific criteria to launch activities while in the background. This change prevents apps from disrupting the user with unexpected activity launches and ensures that background activities do not interfere with the user’s current task. 

This builds upon previous Android versions that aimed to limit disruptive background activity and enhance the user experience. The new restrictions in Android 14 make it even more challenging for apps to launch activities without direct user interaction. 

How do we deal with this new restriction?

Start with Foreground Services: Apps targeting Android 14 that attempt to start an activity from the background must now run a foreground service. This means the app needs to provide a persistent notification to the user, clearly indicating that it's performing an ongoing operation. There are exceptions, however: the system generally allows starting an activity if it's directly initiated by a user action, such as tapping a notification or interacting with an app widget.




