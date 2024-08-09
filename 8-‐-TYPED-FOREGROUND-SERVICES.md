
<br>

<a name="fgstyperequired"></a>

## TYPED FOREGROUND SERVICES 

Android 14 requires apps to declare specific foreground service types to improve clarity and control over foreground services. Foreground services are used for tasks that need to be immediately noticeable to the user, such as ongoing notifications or critical operations. By requiring apps to specify the type of foreground service, Android 14 ensures that these services are used appropriately and that users better understand why a service is running. 

Mandatory Foreground Service Type Declaration actions:
- When starting a foreground service using startForeground(), apps must now provide one or more foreground service types from the ServiceInfo class.
- These types categorize the service based on its primary function, such as FOREGROUND_SERVICE_TYPE_CAMERA, FOREGROUND_SERVICE_TYPE_LOCATION, or FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK. 
- The complete list of types [is published here.](https://developer.android.com/about/versions/14/changes/fgs-types-required)
- Additionally, Android 14 introduces foreground service types for [health](https://developer.android.com/about/versions/14/changes/fgs-types-required#health) and [remote messaging](https://developer.android.com/about/versions/14/changes/fgs-types-required#remote-messaging) use cases. The system also reserves new types for [short services](https://developer.android.com/about/versions/14/changes/fgs-types-required#short-service), [special use cases](https://developer.android.com/about/versions/14/changes/fgs-types-required#special-use), and [system exemptions](https://developer.android.com/about/versions/14/changes/fgs-types-required#system-exempted).

Foreground services are strongly discouraged, and when a use case in your app isn't associated with any of these types, Google recommends that you migrate your logic to use [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) or [user-initiated data transfer jobs](https://developer.android.com/about/versions/14/changes/user-initiated-data-transfers).

[The code around this line](https://github.com/NDZL/A14-CHALLENGER/blob/d82e1ab45544fa3398ca23d40ebf7c69a4b3d882/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L87) shows how a typed FGS must be managed when targeting Android 14 API level. However, the critical difference is in the Manifest.xml

![image](https://github.com/user-attachments/assets/bee349cd-1738-45a5-a7dd-40ebaa30093a)

Where the type declaration occurs.
