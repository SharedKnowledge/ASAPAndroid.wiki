[TODO - work in progress]

# code
[ASAPActivity](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPActivity.java)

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
