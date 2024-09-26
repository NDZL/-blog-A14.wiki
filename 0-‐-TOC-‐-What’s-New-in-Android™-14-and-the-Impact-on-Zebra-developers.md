<br> 

<span style="font-size: 3em;">H</span>ello Developers, it's that time of year again – the days are getting shorter, the nights are filled with coding, and Android 14 is making its way to Zebra devices! And while that might spark a flicker of "Oh no, what do I have to change now?" in the hearts of developers, take a deep breath. For the vast majority of apps, the transition will be smooth sailing.

However, some relevant shifts and new features under the hood might need your attention. We're not talking about a ground-up rewrite, and in many cases, your apps will work flawlessly with zero changes. And even when adjustments are needed, they're often minor tweaks rather than monumental overhauls.

This blog post is your guide to navigating the Android 14 landscape. I'll explore the key changes, highlight potential compatibility hiccups, and equip you with the knowledge to make the transition as seamless as possible. So grab your favorite beverage, settle in, and let's explore what Android 14 has in store for us!

Here is the list of topics I'm going to dive into.

`  **SECURITY FEATURES AFFECTING ALL APPS** ` 
`  ` 
` - [Minimum installable target API level](#mintargetapi) ` 
`  ` 
` **SECURITY FEATURES AFFECTING APPS TARGETING API LEVEL 34+** ` 
`  ` 
` - [Credential Manager](#credman) ` 
` - [Screenshot detection](#screendetect) ` 
` - [Restrictions to implicit and pending intents](#intentrestrict) ` 
` - [Restrictions on background work](#bgwrestrict) ` 
`  ` 
` **PERFORMANCE AND CORE FEATURES AFFECTING ALL APPS** ` 
` - [Schedule exact alarms are denied by default](#exactalarms) ` 
` - [Queued Broadcasts](#queuedbroadcasts) ` 
`  ` 
` **PERFORMANCE AND CORE FEATURES AFFECTING APPS TARGETING API LEVEL 34+** ` 
` - [Typed Foreground Services](#fgstyperequired) ` 
` - [OpenJDK17](#openjdk17) ` 
`  ` 
` **ANDROID 14 FOR ENTERPRISE** ` 
` - [What's new for enterprise](#enterprise) ` 
`  ` 
` [Conclusions](#conclusion) ` 

Notes to the reader.
* All blog code was developed and tested on Zebra AT_FULL_UPDATE_14-19-22.00-UG-U00-PRD-ATH-04 BSP.
* Reference code is found here [https://github.com/ZebraDevs/A14-CHALLENGER](https://github.com/ZebraDevs/A14-CHALLENGER)
* "Android™" is a trademark of Google LLC.