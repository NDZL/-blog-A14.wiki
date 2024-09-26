<br>


<a name="mintargetapi"></a>

## Minimum Installable Target API (and view on Android’s Compatibility Framework Tools)


Level One of the significant changes in Android™14 is the introduction of a minimum installable target API level (23). This means that apps must target a certain API level to be installable on devices running Android 14, currently that is API level 23 (Android 6 Marshmallow). This change aims to improve the security and performance of apps, ensuring they use modern practices and APIs. By enforcing a minimum API level, Google aims to reduce the number of legacy apps that may not adhere to the latest security protocols and performance standards. There are also security reasons behind this rule. By enforcing a higher minimum target API level, Google ensures that apps leverage the latest improvements, reducing the risk of vulnerabilities and exploits. Finally, this helps minimize ecosystem fragmentation.
Read Google’s documentation here: [https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)

And here is what I found when I challenged this new requirement.

* Manually installing the app via adb 
 
    ![image](https://github.com/user-attachments/assets/545abe78-a7f6-4d20-987b-2d4d57ea3476)

* or tapping on the APK file 
   
    ![image](https://github.com/user-attachments/assets/5c580beb-5a0f-49d4-9d5a-619cec349d98)
 ![image](https://github.com/user-attachments/assets/173f569c-4e6c-4e01-922e-6a11917dfd8d)

persistently fails.

However, the task can be achieved using the debug tools (either through Android Studio or adb). 

![image](https://github.com/user-attachments/assets/82ad4dd9-f2f6-4476-8b61-cdfb0b80dc94)

The disclaimer below is displayed two times after installation and every time after the app’s storage is depleted.

![image](https://github.com/user-attachments/assets/b081ff40-ee1e-45be-b7e0-a28adbf1dc0b)


 
Furthermore, if Play Protect is enabled, you might also see this prompt (documented here: [https://developers.google.com/android/play-protect/warning-dev-guidance#android_app_compatibility_too_low_warning](https://developers.google.com/android/play-protect/warning-dev-guidance#android_app_compatibility_too_low_warning))

![image](https://github.com/user-attachments/assets/e0f863d5-2751-46e3-a800-c7c5015ca8e2)

  
**Implications for Developers and Best Practices—Compatibility**

Developers need to ensure their apps are compatible with Android 14. This may involve updating existing code, using compatibility libraries, or providing alternative implementations for older Android versions.
Proactively test your old app leveraging Android’s Compatibility Framework Tools introduced here [https://developer.android.com/guide/app-compatibility/test-debug#](https://developer.android.com/guide/app-compatibility/test-debug) 
and also here specifically for Android 14: [https://developer.android.com/about/versions/14/reference/compat-framework-changes ](https://developer.android.com/about/versions/14/reference/compat-framework-changes ).

Furthermore, when you build an Android app, you have three settings that determine how it interacts with different Android versions:
* _compileSdk_ - This is like choosing your toolbox. It determines which Android version's tools and APIs you can use to build your app. A higher compileSdk gives you access to newer features and functionalities.
* _targetSdk_ - This is like setting the stage for your app's performance. It tells the system which Android version your app is designed for. The system might adjust its behavior to ensure your app runs smoothly on that version.
* _minSdk_ - It specifies the minimum Android version required to install and run your app. Devices with older versions won't be able to run it. 

You can update these settings independently. For example, you can use a newer compileSdk to access the latest tools while keeping your targetSdk the same to avoid potential compatibility issues.

Overall, the compatibility framework offers several advantages. It allows to:
- Test targeted changes without actually changing the app's targetSdkVersion. You can use the toggles to force-enable specific targeted behavior changes to evaluate the impact on your existing app.
- Focus your testing on specific changes only. Rather than addressing all targeted changes simultaneously, the toggles let you turn off all targeted changes except the ones you want to test against.
- Manage toggles through adb. You can use adb commands to turn the toggleable changes in your automated test environment on and off.
- Debug faster using standard change IDs. Toggleable changes each have a unique ID and name that you can use to debug root causes in the log output quickly.

For instance, let’s exercise the permission type for FGS in Android 14. When targeting API 34+, this feature requires that the app Manifest holds a specific permission type.

Please do the following to see how your app will be good when you upgrade it to target API level 34.
-	start running your app (which targets, e.g., API 29) as it is on Android 14, and look at the Logcat. Everything runs smoothly, even if the FSG type has no specific permission declared
 
    ![image](https://github.com/user-attachments/assets/a06f272b-281b-4c85-bdcb-d078106eb1ae)


-	Then enable the specific feature through the Developer Options / App Compatibility Changes toggle “FGS_TYPE_PERMISSION_CHANGE_ID.” 
    
     ![image](https://github.com/user-attachments/assets/d781d611-9dd2-43c7-bc4f-1b1c94e147c0)

 
Again, you can just run the app and look at the Logcat.
You’ll get an exception!

![image](https://github.com/user-attachments/assets/1760e940-27b4-44ef-9ec2-ccd050480e95)

![image](https://github.com/user-attachments/assets/05c3ab23-e948-4794-bb3f-be9c0e2cdc7d)

 

To clear the exception, explicitly grant the Manifest permission FOREGROUND_SERVICE_MEDIA_PLAYBACK.

![image](https://github.com/user-attachments/assets/821c24e4-0b52-4a72-864e-12a62aa1ebf3)

 
Try it, and your app will be back on track! This tells you that when you upgrade your app to target API34, you’ll need to touch the Manifest.xml in the permissions section.

**Key Takeaway**—To combat malware that often targets older Android versions, Android 14 raises the minimum installable target API level: users are prevented from installing apps targeting API levels below 23 according to the standard workflow. However, proper workarounds are provided for developing purposes to allow installation and testing. Also, on devices upgrading to Android 14, apps with a targetSdkVersion lower than 23 will remain installed. 
This move encourages developers to keep their apps up-to-date with the latest security and privacy practices, safeguarding users from potential threats. This change is a significant step towards improving the overall Android ecosystem for users and developers.
