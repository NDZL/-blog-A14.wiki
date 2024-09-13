
<br>

<a name="openjdk17"></a>

## OpenJDK Alignment


The newly introduced alignment to OpenJDK 17 might cause some Android APIs to execute differently than in the past. Google is documenting some of these changes in [OpenJDK 17 updates-1](https://developer.android.com/about/versions/14/behavior-changes-14#core-libraries) and [OpenJDK 17 updates-2](https://developer.android.com/about/versions/14/features#core-libraries).

The most relevant changes could affect 

- Sealed Classes: Enhanced control over class hierarchies and inheritance. 

- Pattern Matching for `switch`: More expressive and concise switch statements. 

- Pattern Matching for `instanceof`, which allows an object to be treated as having a specific type in an instanceof without any additional variables, see [here.](https://openjdk.org/jeps/394)

- Records: Simplified creation of data classes. 

- Text Blocks: Improved handling of multi-line strings. Appreciate the improvement [here.](https://openjdk.org/jeps/378)

- UUID handling
- Regular Expressions: changes about IllegalArgumentException.


### UUIDs
For the following input string, for instance,

![image](https://github.com/user-attachments/assets/0f175ad5-4082-45c4-aaba-b6b06bd014da)

You'll get different exceptions when targeting:
- Android 11 (aligned to Java8): a `java.lang.IllegalStateException` is raised,  `Caused by: java.lang.NumberFormatException: For input string: " 123e4567" under radix 16`. So it's inovking another exception type and misleading the developer.
- Android 14: a `java.lang.IllegalStateException` is raised, `Caused by: java.lang.IllegalArgumentException: UUID string too large`. This is focused on the UUID API and might be more meaningful to the developer.

[UUID Code reference](https://github.com/NDZL/A14-CHALLENGER/blob/a58652d3d4884e13d4e1d53d1afc1ff9fd76a4c2/app/src/main/java/com/ndzl/a14challenger/MainActivity2.kt#L418)

### Regex
I've already mentioned the `java.lang.IllegalStateException` regarding UUID, but it also involves how regular expressions raise exceptions.

In the following lines, I explore some of these changes by comparing the behavior of two apps that were built with different target API levels.

To compare the different behaviors of JDK 17 vs. JDK 8, I used two different modules aligned to the respective language versions.

Module 'app', targeting API 34 [with this reference code](https://github.com/NDZL/A14-CHALLENGER/blob/master/app/src/main/java/com/ndzl/a14challenger/RegexStressTest.java)

![image](https://github.com/user-attachments/assets/29bca10f-6ea7-489c-9b46-025b01244275)

be mindful also to set

![image](https://github.com/user-attachments/assets/e5c93dbd-d45a-4702-948d-4947551e6c79)



Module 'oldApiTarget', targeting API 27 [with this reference code](https://github.com/NDZL/A14-CHALLENGER/blob/master/oldApiTarget/src/main/java/com/ndzl/a14oldtarget/OldTargetRegexStressTest.java)

![image](https://github.com/user-attachments/assets/0492b8b9-b2da-4685-bbdf-e1fc827fc250)

Unfortunately, at the time of writing, Kotlin is not leveraging JDK17 for Regex APIs, due to compatibility reasons, according to some online sources.

![image](https://github.com/user-attachments/assets/109cafd1-48d4-49bf-a0be-141f9949ace2)

Running a similar code in native Java returns a different exception and is likely aligned to JDK17, given the module settings above.

![image](https://github.com/user-attachments/assets/15d2e2e4-9802-43ed-9856-f15490284e0b)


#### Regex exceptions linked to Group references

This Java snippet, for instance, returns the same exception in both JDK 8 and 17

![image](https://github.com/user-attachments/assets/cad93717-4cf3-4f6b-8734-59b6622e5864)


![image](https://github.com/user-attachments/assets/0b206081-4c24-4e7b-bd14-da8efbacf7d1)

On the converse, the following piece of code returns a different exception at a lower level

![image](https://github.com/user-attachments/assets/db44ff8a-e1cb-4801-a495-ff7280f020b2)

JDK 17: 
![image](https://github.com/user-attachments/assets/a64f2f8b-9ac4-47f9-abaf-82bd59de8295)

JDK 8: 
![image](https://github.com/user-attachments/assets/eed8469d-6c87-48f3-aa5a-ccef55b5cfa8)

Such were examples I could generate by myself with AI support. 
Google is not sharing specific code snippets that might further fit the adoption of the new JDK 17. I'm going to update this section for any new reference I come across.




