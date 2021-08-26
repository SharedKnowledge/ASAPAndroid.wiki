TODO - review!


A little movie gives an overview what you had to do to use ASAP - and what you would gain in return ([German](http://www.sharksystem.net/asap/BuildYourOwnASAPApp_ger.mkv) / [English](http://www.sharksystem.net/asap/BuildYourOwnASAPApp.mkv)).

This library is the Android [platform support](https://github.com/SharedKnowledge/ASAPJava/wiki/Asynchronous-Semantic-Ad-hoc-Protocol#platform-support) of [ASAPJava](https://github.com/SharedKnowledge/ASAPJava/wiki). The general [concept of implementing a ASAP app also applies to Android](https://github.com/SharedKnowledge/ASAPJava/wiki/Asynchronous-Semantic-Ad-hoc-Protocol#working-with-this-library).

Android specifics are explained in [this developers guide](./Implement-an-Android-ASAP-application).

If you like, have a look in our more complex ASAP based messenger [SharkNet2](https://github.com/SharedKnowledge/SharkNet2Android/wiki) (which is and probably will always be work in progress).

## Setup Android Studio for your ASAP Android app
[This movie](http://www.sharksystem.net/asap/SetupNewASAPAppProject.mkv) shows how to set up Android Studio to become ready for a new ASAP. application.

**Very important: permissions.** Please, add permission in your manifest file, e.g. like this
```java
<!-- ASAPEngine needs to write in files -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

<!-- ASAP requires networks access ->
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<!-- if you plan to use Wifi direct -->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />

<!-- if you plan to use Bluetooth -->
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
```