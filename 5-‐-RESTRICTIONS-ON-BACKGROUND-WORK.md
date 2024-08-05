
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

A
B
C

### ADDITIONAL RESTRICTIONS

R
D
S

