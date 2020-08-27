This library is meant to support implementing interactive Android apps. Such applications use activities. 

Any activity of your application that has anything to do with ASAP, network settings must be a subclass of 
[ASAPActivity](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPActivity.java)

# Constructor
ASAPActivities must be constructed with its [ASAPApplication](./ASAPApplication). An ASAPApplication singleton makes it very simple:

```java
public class YourActivity extends ASAPActivity {
    public YourActivity() {
        super(YourASAPApplication.getYourASAPApplication());
    }
}
```
A variant is chosen in the [example app](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/example/ASAPExampleRootActivity.java). Choose this if I you want to avoid an ASAPApplication singleton.

```java
public class ASAPExampleRootActivity extends ASAPActivity {
    public static final String ASAP_EXAMPLE_APPNAME = "ASAP_EXAMPLE_APP";
    private static ASAPApplication asapApplication;

    static {
        Collection<CharSequence> formats = new ArrayList<>();
        formats.add(ASAP_EXAMPLE_APPNAME);
        ASAPExampleRootActivity.asapApplication = new ASAPExampleApplication(formats);
    }

    public ASAPExampleRootActivity() {
        super(ASAPExampleRootActivity.asapApplication);
    }
```
It the same idea. Any further activity would now derive from ```ASAPExampleRootActivity```.

# Life cycle
ASAPActivity performs a number of things when a change in the life cycle happens. It bind and unbinds from the ASAPService on start/resume pause/destroy. It activates or stops issuing broadcasts. You do not have to deal with those things at all. One thing is important:

**Don't forget to call the super method for each lifecycle method.** We try to force you with appropriate code annotations. In case we forgot: Call super at any time, e.g.

```java
protected void onStart() {
    super.onStart(); // really important!
}
```

# Layer 2 network management
This library allows you to ignore nearly any detail of layer 2 connections management. 


```java
YourActivity yourActivity = ..; //

yourActivity.startBluetooth();
yourActivity.stopBluetooth();

yourActivity.startBluetoothDiscoverable();
yourActivity.startBluetoothDiscovery();
```
Hopefully, it is self-explaining. Bluetooth environment is started and stopped. 

It is tried to re-establish a connection to paired devices in certain intervals as long as the layer 2 protocol is running.

A pairing is made by a discovery procedure, see [Android Developer Guide](https://developer.android.com/guide/topics/connectivity/bluetooth#DiscoverDevices). A device must be discoverable to be found. Devices must look for each other by initiating a discovery.
Both processes can only be switched on. The shut down automatically after less then a view minutes.

## Alternative protocols
We work on that. There are already some prototypical implementation in the library for Wifi Direct. We also plan to support [LoRa](https://en.wikipedia.org/wiki/LoRa) but also Internet protocols, especially e-mail and secure channels via [TOR](https://en.wikipedia.org/wiki/Tor_%28anonymity_network%29).

# Send / Receive ASAP Messages
## To anybody
Your application must be able to produce a byte code message. ASAP is going to transmit this message. 

```java
// we took this name in ASAPApplication example
CharSequence appName = "application/x-mySuperAppMessenger";
// choose a uri to distingush messages within your app
CharSequence uri = "mySchema://openChat";
// your message
byte[] message = ...;
/* 
true: message will be stored and delivered as soon as possible and presumably several times
false: message will be sent over open connections and forgotten
true is the better choice.
*/
boolean persistent = true;

try {
    yourActivity.sendASAPMessage(appName, uri, message, persistent);
}
catch(ASAPException e) {
    // do something, e.g. inform users...
}
```
That is the very nature of ASAP. Your applications wants a message to be delivered. It tags it with application name and describes it in more details with a uri. We are in an ad-hoc environment. Your application should not need to know about current connections. One _A_ in ASAP stands for _asynchronous_. Use ```persistent=true```.

This message is sent to the ASAPService which stores it for further delivery. This message is delivered during each new peer encounter. ASAP makes sure that this delivery is made only once. (See the [era concept](https://github.com/SharedKnowledge/ASAPJava/wiki) for details.)

That's it. Receiver application will be informed with listener about newly arrived messages. 

## Closed channels
```java
CharSequence appName = "application/x-mySuperAppMessenger";
CharSequence uri = "mySchema://chatAliceBob";

Collection<CharSequence> recipients = new List<>();
recipients.add("Bob"); // assumed you are Alice

yourActivity.createClosedASAPChannel(appName, uri, recipients);
byte[] message = ...;
// message would only reach Bob
yourActivity.sendASAPMessage(appName, uri, message, true);
```


# Direct interacting with ASAPStorage
Advanced topic. [TODO]


For that reason: Each activity that makes use of ASAP library functions **must derive** from [ASAPActivity](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPActivity.java) simply by a line like this:

`public class YourActivity extends ASAPActivity`.

[SettingsActivity](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/settings/SettingsActivity.java) is an example

ASAPActivity has a single constructor that requires a reference to you ASAPApplication, see above.
Using the singleton pattern, a code can look like this:

<pre><code>public SettingsActivity() {
    super(SharkNetApp.getSharkNetApp());
}
</pre></code>

### call life cycle methods
Whenever you implement a life cycle method like `onStart()` make sure that the super method is always called:

<pre><code>@Override
    protected void onStart() {
        super.onStart(); // call super method
        // do something for your own app
    }
</pre></code>

See e.g. [SettingsActivity](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/settings/SettingsActivity.java)

### send an asap message
Sending a message is pretty simple with a derived class of ASAPActivity.

ASAPApp send their message to the ASAPService with the library. ASAPService will deliver that message as soon as an appropriate device showed and created a connection. That process is hidden from developers. Just call sendASAPMessage on your ASAPActivity.

Example:
<pre><code>ASAPActivity yourASAPActivity = ...;
Collection<CharSequence> recipients = ...;
byte[] yourMessage = ...;
yourASAPActivity.sendASAPMessage(
    "yourAppName", 
    "yourSchema://RestOfYOURUri", 
     recipients, 
     message);
</pre></code>
Parameters must not be null or have length of zero.

You must specify a name for your application. You can define a URI to identify context (semantics) of your message. Currently, only one recipient can be set. That is considered an architectural bug and will be fixed asap. In most cases, there is no need to set an era explicitely. 

### receiving an asap message
Actually, ASAPService received a message in an ASAP session most probably in an ad-hoc network. The service stores this message and notifies listeners about a new arrival.

[ASAPApplication](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPApplication.java) encapsulates that process. It is assumed, you have implemented a class that derives from ASAPApplication. You can now add an [ASAPMessageReceivedListener](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPMessageReceivedListener.java) listeners with it.

<pre><code>ASAPApplication yourASAPApp = ...;
ASAPMessageReceivedListener listener = ...;
yourASAPApp.addASAPMessageReceivedListener("yourURI", listener);
</pre></code>

The listener has to implement a single method
`void asapMessagesReceived(ASAPMessages messages);`

The parameter provides access to a number of (in that case newly arrived) messages, see [ASAPMessages](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/net/sharksystem/asap/apps/ASAPMessages.java) 

# Example
This repository contains an example which was implemented for testing purpose only, see [example package](https://github.com/SharedKnowledge/ASAPAndroid/tree/master/app/src/main/java/net/sharksystem/asap/android/example) and namely [ASAPExampleActivity](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/example/ASAPExampleActivity.java)

[SN2](https://github.com/SharedKnowledge/SharkNet2Android) is going to become a decentralized messager based on asap.
