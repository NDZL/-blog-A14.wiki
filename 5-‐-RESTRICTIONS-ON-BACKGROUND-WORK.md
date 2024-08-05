
<br>

<a name="bgwrestrict"></a>

## Restrictions on background work

This section is meant to cover a bunch of changes:
- "Background Work Disallowed Shortly After Entering Cached State" (all apps running on A14)
- "Apps Can Kill Only Their Own Background Processes" (all apps running on A14)
- "Additional Restrictions on Starting Activities from the Background" (for apps targeting API34+)


### CACHED STATES

In Android 14, background work is disallowed shortly after once an app process enters a cached state. This change is designed to optimize battery life and performance further. When an app is in a cached state, the user is not actively interacting with it. Therefore, restricting background activities for such apps ensures that system resources are allocated to apps and services that the user is actively using. 

Developers are advised to use WorkManager or JobScheduler to schedule background tasks with appropriate constraints and delays. They should also implement robust state management mechanisms to ensure that background tasks can be resumed or rescheduled appropriately when the app transitions out of the cached state.