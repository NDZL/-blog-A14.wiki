In this blog post, we’ll cover two main areas: features affecting all apps, and new features or changes applicable to apps targeting Android 14 specifically.
All blog’s code tested on AT_FULL_UPDATE_14-19-22.00-UG-U00-PRD-ATH-04.zip

## Features Affecting All Apps

### Minimum Installable Target API (and view on Android’s Compatibility Framework Tools)

Level One of the significant changes in Android™14 is the introduction of a minimum installable target API level (23). This means that apps must target a certain API level to be installable on devices running Android 14. This change aims to improve the security and performance of apps, ensuring they use modern practices and APIs. By enforcing a minimum API level, Google aims to reduce the number of legacy apps that may not adhere to the latest security protocols and performance standards. There are also security reasons behind this rule. By enforcing a higher minimum target API level, Google ensures that apps leverage the latest improvements, reducing the risk of vulnerabilities and exploits. Finally, this helps reduce ecosystem fragmentation.
Read Google’s documentation here https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level
And here is what I found when I challenged this new requirement.
Manually installing the app via adb 
 
![image](https://github.com/user-attachments/assets/545abe78-a7f6-4d20-987b-2d4d57ea3476)

or tapping on the APK file 
   
![image](https://github.com/user-attachments/assets/5c580beb-5a0f-49d4-9d5a-619cec349d98)
 ![image](https://github.com/user-attachments/assets/173f569c-4e6c-4e01-922e-6a11917dfd8d)

persistently fails.
