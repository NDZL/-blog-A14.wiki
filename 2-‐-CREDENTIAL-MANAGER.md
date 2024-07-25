## Credential Manager

Android 14 introduces a revamped [Credential Manager](https://developer.android.com/about/versions/14/features#credential-manager), providing a more secure and user-friendly way for apps to handle user credentials. This unified system simplifies authentication flows and improves security by storing credentials in a protected environment. The Credential Manager can now handle different types of credentials, such as passwords and federated login tokens, by providing a consistent interface for developers. The Credential Manager aims to improve security by encouraging stronger, more secure authentication methods and reducing the reliance on passwords. Recall that Credential Manager is part of Play Services.

It has been designed to support back Android 4.4 (API level 19) devices through a [Jetpack Library](https://developer.android.com/training/sign-in/passkeys) using Google Play services.

Credential Manager offers several services to developers:
- Passkeys - which is based on the Fido Alliance industry-standard https://fidoalliance.org/how-fido-works/ and https://developer.android.com/identity/sign-in/credential-manager#about-passkeys
- Federated sign-in solutions
- Traditional username and password
- Enhanced Autofill


**PASSKEYS** - 
Passkeys are probably the most exciting feature in the new Credential Manager and are extensively covered in Google's blog post https://android-developers.googleblog.com/2023/07/credential-manager-beta-easy-secure-authentication-with-passkeys-on-android.html 

Passkeys are next-generation credential standard designed to replace traditional passwords. Passkeys leverage strong cryptographic techniques and biometric authentication to provide a more secure and user-friendly login experience. Credential Manager seamlessly integrates with passkeys, allowing users to create, store, and use passkeys across different apps and websites.

Passkeys are a safer and easier replacement for passwords. With passkeys, users can sign in to apps and websites using a biometric sensor (such as a fingerprint or facial recognition), PIN, or pattern. This provides a seamless sign-in experience, freeing your users from having to remember usernames or passwords.

Passkeys rely on WebAuthn (Web Authentication), a standard jointly developed by the FIDO Alliance and the World Wide Web Consortium (W3C). WebAuthn uses public-key cryptography to authenticate the user. The website or app the user is signing into can see and store the public key but never the private one. The private key is kept secret and safe. And because the key is unique and tied to the website or app, passkeys are un-phishable, adding further security.

Credential Manager allows users to create passkeys and store them in [Google Password Manager](https://support.google.com/accounts/answer/6208650).

**FEDERATED SIGN-IN** - 
TO BE DEVELOPED

**AUTOFILL** - 
The autofill experience in Android 14 receives notable improvements, making it more intelligent and context-aware. Credential Manager can now better identify login fields and suggest relevant credentials based on the current app or website. This streamlines the login process and reduces the need for users to enter their credentials manually.

Credential Manager in Android 14 marks a significant step towards a _passwordless_ future, offering users a more secure, convenient, and user-friendly way to manage their credentials. Developers are encouraged to leverage these new features to enhance their apps and provide a seamless login experience for their users.