
<br>

<a name="screendetect"></a>

## Screenshot Detection

In Android 14, Google introduced a significant change in how apps can detect screenshots being taken on the device. Previously, apps could broadly monitor for screenshots using the ACTION_USER_PRESENT broadcast. However, in Android 14, this capability is restricted to enhance user privacy and security. This change aims to prevent apps from indiscriminately tracking user activity and potentially compromising sensitive information captured in screenshots. This privacy-preserving API invokes a callback and displays a toast message when the user takes a screenshot while an app activity is visible. The backgrounds are explained here [https://developer.android.com/about/versions/14/features/screenshot-detection](https://developer.android.com/about/versions/14/features/screenshot-detection)

Specific Use Cases Allowed: While general screenshot detection is restricted, Android 14 provides a new API, `onScreenshotTaken()`, within the Activity class, allowing apps to detect screenshots only within their own app's bounds. This means an app can be notified when a screenshot of its content is explicitly taken. By limiting screenshot detection to an app's content, Android 14 also reduces the risk of malicious apps monitoring screenshots containing sensitive data from other apps. 

It's worth noting that Zebra provided Administrators with a way to prevent screenshots starting with Mx5.0. See [https://techdocs.zebra.com/stagenow/2-4/csp/display/#screen-shot-enabledisable](https://techdocs.zebra.com/stagenow/2-4/csp/display/#screen-shot-enabledisable) if you need to extended the Android 14 feature about screenshot limitation to previous platforms.

Specific Use Cases: The new onScreenshotTaken() API provides a secure and controlled mechanism for apps that require screenshot detection within their bounds. 

Examples
- My app detects a screenshot taken **manually** by pressing the power button and the volume down
    
    ![image](https://github.com/user-attachments/assets/038d2f87-4df9-4806-8cb0-6ed8bcc98968)

    To achieve that, I implemented the `registerScreenCaptureCallback(mainExecutor, screenCaptureCallback)` based on `val screenCaptureCallback = Activity.ScreenCaptureCallback`.

    Note that the toast message is managed directly by the OS. Find the source code about this feature here [https://github.com/NDZL/A14-CHALLENGER/blob/3255579e50d2cb5e8f1c6b656719f5af8c15bb94/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L260](https://github.com/NDZL/A14-CHALLENGER/blob/3255579e50d2cb5e8f1c6b656719f5af8c15bb94/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L260)


- I also tried capturing the screen content via Media Projection (the sample app's button 'TAKE SCREENSHOT'). In that case, the app is **not** notified of the screens taken.

    See the code using Media Projection here [https://github.com/NDZL/A14-CHALLENGER/blob/3255579e50d2cb5e8f1c6b656719f5af8c15bb94/app/src/main/java/com/ndzl/a14challenger/ScreenCaptureService.kt#L53](https://github.com/NDZL/A14-CHALLENGER/blob/3255579e50d2cb5e8f1c6b656719f5af8c15bb94/app/src/main/java/com/ndzl/a14challenger/ScreenCaptureService.kt#L53)

The changes to screenshot detection in Android 14 prioritize user privacy and security by restricting general screenshot monitoring. Developers must adapt their strategies for handling sensitive content and leverage the new onScreenshotTaken() API for specific use cases within their app's bounds. 
Finally, to prevent taking screenshots at all, use this command

`activity.getWindow().setFlags(LayoutParams.FLAG_SECURE, LayoutParams.FLAG_SECURE)`