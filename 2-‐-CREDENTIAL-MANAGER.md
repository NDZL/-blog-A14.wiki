
<br>

<a name="credman"></a>

## Credential Manager

Android 14 introduces a revamped [Credential Manager](https://developer.android.com/about/versions/14/features#credential-manager), providing a more secure and user-friendly way for apps to handle user credentials. This unified system simplifies authentication flows and improves security by storing credentials in a protected environment. The Credential Manager can now handle different types of credentials, such as passwords and federated login tokens, by providing a consistent interface for developers. The Credential Manager aims to improve security by encouraging more robust, more secure authentication methods and reducing the reliance on passwords. Please remember that Credential Manager is part of Play Services.

It has been designed to support back Android 4.4 (API level 19) devices through a [Jetpack Library](https://developer.android.com/training/sign-in/passkeys) using Google Play services.

Credential Manager offers several services to developers:
- Traditional username and password
- Passkeys - which is based on the Fido Alliance industry-standard https://fidoalliance.org/how-fido-works/ and https://developer.android.com/identity/sign-in/credential-manager#about-passkeys
- Federated sign-in solutions
- Enhanced Autofill

**USERNAME AND PASSWORDS**—The Credential Manager makes it easier to manage usernames and passwords, and I'm sharing the following lines of code so you can learn how it works.
First, could you import the correct libs into your project? 

At the time of writing, Credential Manager v1.2.2 was the latest stable version available.

So, in Kotlin gradle, ensure to include these two libraries.

![image](https://github.com/user-attachments/assets/fc5fa411-4321-485a-8fa5-84ac1b7b353f)

![image](https://github.com/user-attachments/assets/2c5ce205-d393-483c-87a2-9d7de91709f0)

And if in doubt when prompted about what version to import, choose the one with the @1.2.2 inside

![image](https://github.com/user-attachments/assets/15e2b02c-c6ca-463a-8728-c9f6d14eae3d)


Add this code when you need to **_save_** new credentials.

![image](https://github.com/user-attachments/assets/5f830b7d-bb5b-4da7-a3c9-3450cb76a650)

Such code is also available on GitHub

https://github.com/NDZL/A14-CHALLENGER/blob/cb12b2f9f640f3a0127e3b19e5146f99924337ad/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L65

The key actions are
- Create an instance of the CredentialManager
- Submit a password creation request by calling the createCredential method
- Manage exceptions, e.g., the user canceling the request or if it fails

Be mindful that the `createCredential` function is of _suspend_ type, so it needs to be called from inside a coroutine scope.

And here is what you'll get

![image](https://github.com/user-attachments/assets/daeba067-a990-4463-aa2f-4123ec20860b)


Should the user reject the Save action by pressing 'Never,' an exception is returned.

`Exception handling
com.ndzl.a14challenger               D  CreateCredentialException During save password, found password failure response from one tap 16: [28435] The save prompt is disabled for the current app. To restore, remove this app from the "Never save" list in the Smart Lock for Passwords settings for all accounts on this device.
`
So, to remove the exception just added to the Password Manager, you need to visit

`Settings / Passwords and Accounts / Autofill service / Google Password Manager / Settings icon:`

![image](https://github.com/user-attachments/assets/47fb5f3d-0006-40ae-9940-88a4d73037cf)

And what if no Google Account is set on the device? Sadly, you get this error message.
`“CreateCredentialException During save password, found password failure response from one tap 16: [28434] Cannot find an eligible account.”`

Finally, to **_retrieve_** a saved password, use this code

![image](https://github.com/user-attachments/assets/6bb52c86-8459-44c7-bd39-6fd39cd63230)

- The Credential Manager instance must already exist or needs to be created as in the save case
- Then define the GetCredentialOptions
- Eventually, call the `credentialManager.getCredential`
    - It returns an object structured like this

     `get result android.credentials.TYPE_PASSWORD_CREDENTIAL Bundle[{androidx.credentials.BUNDLE_KEY_ID=ndzl, androidx.credentials.BUNDLE_KEY_PASSWORD=Zebra123}]`


**PASSKEYS** - 
Passkeys are probably the most exciting feature in the new Credential Manager and are extensively covered in Google's blog post https://android-developers.googleblog.com/2023/07/credential-manager-beta-easy-secure-authentication-with-passkeys-on-android.html 

Passkeys are next-generation credential standards designed to replace traditional passwords. Passkeys leverage strong cryptographic techniques and biometric authentication to provide a more secure and user-friendly login experience. Credential Manager seamlessly integrates with passkeys, allowing users to create, store, and use passkeys across different apps and websites.

Passkeys are a safer and easier replacement for passwords. With passkeys, users can sign in to apps and websites using a biometric sensor (such as a fingerprint or facial recognition), PIN, or pattern. This provides a seamless sign-in experience, freeing your users from having to remember usernames or passwords.

Passkeys rely on WebAuthn (Web Authentication), a standard jointly developed by the FIDO Alliance and the World Wide Web Consortium (W3C). WebAuthn uses public-key cryptography to authenticate the user. The website or app the user is signing into can see and store the public key but never the private one. The private key is kept secret and safe. And because the key is unique and tied to the website or app, passkeys are un-phishable, adding further security.
Credential Manager allows users to create passkeys and store them in [Google Password Manager](https://support.google.com/accounts/answer/6208650).

**FEDERATED SIGN-IN** - To start working with Federated Sign-in, I found this helpful https://medium.com/androidbytesensei/integrate-credential-manager-with-signin-with-google-5680762cec06

Here, I did some experimenting with it.

- The sample code to refer to is https://github.com/NDZL/A14-CHALLENGER/blob/6a2fb9a2287001b397f3b9d86b7b2a60ef6b0d48/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L133
- A key point about this method is to get a `setServerClientId`, which sits in the Google Cloud Console
  - For this, you need to set up a cloud project and the related Credentials, specifically linked to your Android app and its signing certificate.
    
![image](https://github.com/user-attachments/assets/64147d83-e08c-4f2f-b357-46cd4af224b8)

  - If you are using Android's debug certificate, get the SHA1 signature with this command from the project console ` ./gradlew signingReport  `
  - for a production keystore, use 'keytool -keystore <path-to-debug-or-production-keystore> -list -v'

- with that information, Google Cloud creates a ClientID for Android, and that's the string you need to paste in the Kotlin code
- the same credentials must be used to log in as a Google Account in the Android device

With the proper setup in place, your sign-in workflow starts with this prompt

![image](https://github.com/user-attachments/assets/e2c5db96-0bfb-4003-9dbf-a02feec71275)



**AUTOFILL** - 
The autofill experience in Android 14 receives notable improvements, making it more intelligent and context-aware. Credential Manager can better identify login fields and suggest relevant credentials based on the current app or website. This streamlines the login process and reduces users' need to enter their credentials manually.

Credential Manager in Android 14 marks a significant step towards a _passwordless_ future, offering users a more secure, convenient, and user-friendly way to manage their credentials. Developers are encouraged to leverage these new features to enhance their apps and provide a seamless login experience for their users.
