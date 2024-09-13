.
<br>

<a name="screenshare"></a>

## App Screen Sharing

Android 14 Quarterly Platform Release 2 introduces a new API for app screen sharing, enabling users to share their app’s content with others easily. This feature opens up possibilities for collaboration, remote assistance, and more engaging user experiences while minimizing the amount of information shared.

This is achieved by more granular permissions for screen sharing, allowing users to grant specific apps access to capture their screen content. It means users can choose which apps can record or share their screen, preventing unauthorized access and protecting sensitive information.

[This Google documentation](https://developer.android.com/about/versions/14/features/app-screen-sharing)  is a good starting point, but your one-stop-shop for this topic is [the article from Google's Francesco Romano.](https://android-developers.googleblog.com/2024/03/enhanced-screen-sharing-capabilities-in-android-14.html)  Also, recall that [the user consent is required for each MediaProjection capture session](https://developer.android.com/about/versions/14/behavior-changes-14#media-projection-consent).

    
***
`Quoting the article`

Apps that use the MediaProjection APIs are capable of **starting app screen sharing without any code changes**. However, it’s important to test your app to ensure that the screen sharing experience works as intended, since the user flow changes with this new behavior. Previously, the user would stay in the host app after the permission dialog. With app screen sharing the user is not returned to the host app, but the target app to be shared is launched instead. If the target app was already running in foreground (e.g. in multi window mode), then it simply becomes the top focused app.

***





