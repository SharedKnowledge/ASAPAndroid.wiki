# Intro
The Asynchronous Semantic Ad-hoc Protocol (ASAP) is a variant of a store-and-forward protocol specifically tailored for spontaneous mobile ad-hoc networks. ASAP can also be used as basis for a high-secure-communication system when users feel the demand to get full control not only of their data but also their communication infrastructure.

This repository is *not* the ASAP implementation, see [ASAP Repository](https://github.com/SharedKnowledge/ASAPJava/wiki) instead. This project is an adapter to use ASAP in an Android environment.

Features:
* Bluetooth support
* Wifi-direct support
* use ASAP as service

## Architectural concepts
App using ASAP shall be called _ASAPApps_ in that document. An ASAPApp should know as little as possible from the underlying ASAP library. Most ASAPApps only want to sent messages to other peers and receive messages. 

ASAPApps can also make use of the internal local data storage. As each store-and-forward protocol, ASAP keeps messages in a local storage at least until delivery. Received messages are also stored locally. Listening ASAPApps are informed about message arrival. ASAPApps will keep those messages in their own storage.
Nevertheless, developers can choose to make both storages (messages to be delivered, received messages) persistent and use them for their own app. 

## Creating / Installing the library
This project is meant to be used as library. Check out the code an compile it into a lib. Make sure that the build.gradle file in your app folder (!) contains a line like that:

`apply plugin: 'com.android.library'`

You can also download a released version, see [ASAPAndroid-Release](https://github.com/SharedKnowledge/ASAPAndroid/releases)

Import the library in your Android application as new module. See Android-Studio reference how to add modules to your application.

## Developing
The library mainly works within a service. ASAPApps send messages to the service to e.g. start Bluetooth. An ASAPApp is informed about received message by means of a broadcast. The library is required to take control of the life cycle of activities to e.g. bind and rebind to a the ASAP service.

### ASAPActivity - root class
For that reason: Each activity that makes use of ASAP library functions **must derive** from [ASAPActivity](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPActivity.java) simply by a line like this:

`public class YourActivity extends SharkNetActivity`.

A very simple example is the [RadarActivity](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/radar/android/RadarActivity.java)

### call life cycle methods
Whenever you implement a life cycle method like `onStart()` make sure that the super method is always called:

<pre><code>@Override
    protected void onStart() {
        super.onStart(); // call super method
        // do something for your own app
    }
</pre></code>

See e.g. [SettingsActivity](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/settings/SettingsActivity.java)