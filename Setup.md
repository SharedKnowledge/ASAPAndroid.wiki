There are two ways to set up a project. Clone another similar project an throw out everything you do not need. Setup a clean empty project and add what you need. Both way have their pros and cons.

Throwing out code can be boring and it tends to be a bit weird. You are going to deal with code for which you do not have any interest. It is like tidy up a cellar room. But it works.

You will not miss any detail when starting from the scratch. Your write (or copy) the manifest, copy (and understand) each line of code e.g. to get a reference to a SharkPeer. It takes usually a bit more time but you will be more familiar with the system afterwards. 

Either way leads to a running GUI for your application anyway. You choose.

* [Fresh](#fresh)
* [Cloning](#cloning)

# Fresh
1. Create a fresh Android project.
2. Add the latest release of the following jars to your project. How? Nearly same as adding an aar, see below.
    * [ASAPPeer](https://github.com/SharedKnowledge/ASAPJava/tags)
    * [ASAPHub](https://github.com/SharedKnowledge/ASAPHub/tags)
    * [SharkPeer](https://github.com/SharedKnowledge/SharkPeer/tags)
3. Add ASAPAndroid lib to your project to your project. It comes as [aar file](https://github.com/SharedKnowledge/ASAPAndroid/tags). 
    * Copy the latest version to the app subfolder of your project. (You might remove version number. It makes updates easier sometimes.)
    * Choose File->Project Structure in Android Studio. 
    * Go to Dependencies <All Modules>. 
    * Press + to add a new dependency.
    * Add an aar file.
    * type aar file name, e.g. ASAPAndroid.aar (or ASAPAndroid_[version].[subversion].[minor].aar). Your app folder is considered to be working directory in this step.

You should find an entry 
```java
    implementation files('ASAPAndroid.aar')
```
in your build.grade(:app) file. (You could actually add this line instead of going your way through studios menus.)

4. This step is optional. Copy all ```uses-permission``` lines from this [AndroidManifest](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/AndroidManifest.xml) into yours. Those permission are already defined in the ASAPAndroid lib and will be inherated from your application. Sometimes it causes problems in either way. Your build process might fail due to a doubled declaration of permissions or something like that. In that case: Remove those ```uses-permission``` lines from your manifest again.

5. Declare our ASAPService in your manifest file by adding those line (can also be found in this [AndroidManifest](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/AndroidManifest.xml))
```xml
...
<service
    android:name="net.sharksystem.asap.android.service.ASAPService"
    android:enabled="true"
    android:exported="true"
/>
...
```
6. Add a single empty Activity. Do not forget to add it to your manifest beside our ASAPService. Build and run your application. You have succeeded if your (empty) Activity launches.
# Cloning
Our main objective was implementing a developer framework but no application. We needed an application as a beacon. We needed a non trivial application that leverages all features of our developer framework. This application helped to shape the API. This application is not meant to be good looking (it is definitely not) or even fully tested (it is not). It proofs to things: 1. Our developer framework works. 2. We can implement an application with it.

That application is [SharkNet2Android](https://github.com/SharedKnowledge/SharkNet2Android).

Here are the steps:

1. Clone it.
2. Remove all [unit tests](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/test/java/net/sharksystem/sharknet/android) [and Android tests](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/androidTest/java/net/sharksystem/sharknet) (if there are any). You can write your own.
3. Remove all [src packages](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/main/java/net/sharksystem) **but** [sharknet/android](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/main/java/net/sharksystem/sharknet/android).
4. Remove [settings subpackage](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/main/java/net/sharksystem/sharknet/android/settings).
5. Remove all resource like [layouts, menues, string etc.](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/main/res). **You do not remove the folder** but the resource files only.
6. Add (if not already present) the latest release of the following jars to your project:
    * [ASAPPeer](https://github.com/SharedKnowledge/ASAPJava/tags)
    * [ASAPHub](https://github.com/SharedKnowledge/ASAPHub/tags)
    * [SharkPeer](https://github.com/SharedKnowledge/SharkPeer/tags)
7. Add (if not already present) [ASAPAndroid](https://github.com/SharedKnowledge/ASAPAndroid/tags) as android component to your project.
Have a look at [AndroidService build.gradle](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/ASAPAndroidService) and [settings.gradle](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/settings.gradle)
8. Remove all activity descriptions but InitialActivity from manifest file.
9. Try to build the systems. Throw out what makes problems. (Remaining code under sharknet/android will make trouble. Some of it requires the [SharkPKI jar](https://github.com/SharedKnowledge/ASAPCertificateExchange/tags). Add it if you plan to use [encryption](https://github.com/SharedKnowledge/ASAPJava/wiki/Cryptography) Comment out anything that makes trouble in the code. This code might come in handy as template when you start implementing your own GUI.) Repeat this step until your project can be build. (It is like tidy up a messy room. I am sorry. But it will lead finally to success).
