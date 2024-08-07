
<br>

<a name="exactalarms"></a>

## On Exact Alarms

Another critical update is the default denial of exact alarms, which is applied to all apps running on Android 14. See https://developer.android.com/about/versions/14/behavior-changes-all#schedule-exact-alarms and also here https://developer.android.com/about/versions/14/changes/schedule-exact-alarms 

Also, recall what Android 13 already added to this topic (https://developer.android.com/about/versions/13/features#use-exact-alarm-permission) and its impact on apps targeting the Play Store.

On Android 14, apps can no longer schedule exact alarms by default. More precisely, the SCHEDULE_EXACT_ALARM permission is no longer pre-granted to most newly installed apps targeting Android 13 and higher—it is denied by default.

_Exact alarms can wake the device from sleep and consume significant power, so restricting their use helps extend battery life. Developers who require exact alarms must request special permission from the user. While some apps might require precise timing for specific functionalities, most can adapt to using inexact alarms without significant impact. Developers can request permission for SCHEDULE_EXACT_ALARM if necessary, but they must provide a clear justification for its use._

This means that alarms set using `setExact()` or `setExactAndAllowWhileIdle()` will no longer fire at the precise time specified unless the app has been granted special permission or meets specific exemption criteria. 

Explore Alternative Approaches - Investigate alternative methods for achieving the desired functionality without relying on exact alarms, such as using WorkManager or JobScheduler for background tasks. 

However, let's see our sample app's behavior when it tries setting an exact alarm.
I've added a `<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM"/>`.
Also, I noticed that it does not appear as a standard _runtime_ permission; 

![image](https://github.com/user-attachments/assets/a9eae5a3-8641-416c-8038-95ab788c01e8)

Rather, it looks like one of those permissions that require _special_ attention by the user

![image](https://github.com/user-attachments/assets/5a5f6f0c-cec6-4e45-b8be-c6bc1bc5ffd9)

So, let me grant it ( _manually_ ). Once set, an Advanced section in the App Info reminds that Alarms are allowed

![image](https://github.com/user-attachments/assets/87eea82a-ae36-405c-af4e-cb02ee80c57b) ![image](https://github.com/user-attachments/assets/79447e32-0ddf-4131-9937-270c11c1e694)


It's all set! Here [I'm firing the alarm](https://github.com/NDZL/A14-CHALLENGER/blob/25ecb5e217b7d3f7b848ccfcb75ab71125c33c95/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L365) 

Note that
- Trying to set the exact alarm without the proper permission in place returns `Caller com.ndzl.a14challenger needs to hold android.permission.SCHEDULE_EXACT_ALARM or android.permission.USE_EXACT_ALARM to set exact alarms.`
- One code line before, I had to assert `canScheduleExactAlarms()`
- Exact Alarms work through a system component invocation, which is triggered by a pending intent
- At the scheduled time, a specific broadcast receiver ( `ExactAlarmReceiver` ) is invoked
- The broadcast receiver is manifest-declared
    
    ![image](https://github.com/user-attachments/assets/ca6bbffc-ae8c-4375-96b4-75a68fa5ae8e)

- In my case, I set the `android.app.AlarmManager.RTC_WAKEUP` type of alarm, which wakes up the device in case it's sleeping

Once scheduled, alarms are managed by the OS, so you can even list them `adb shell dumpsys alarm`

![image](https://github.com/user-attachments/assets/e025cff8-5e5c-4637-818e-292d7a2a1fc5)

From a debugger perspective, you'll see this

![image](https://github.com/user-attachments/assets/e1ecd653-5827-4f91-80f0-323fa1083bea)





