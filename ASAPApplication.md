# Concept
This library has two parts. An ASAP peer runs within a service (in short: the _ASAPService_). Once it is started, it establishes connections two other peers and runs ASAP session. You wont be bothered by this service. [ASAPApplication](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPApplication.java) is your facade. It is a facade that makes it easy communicate with the ASAPService.

You should implement a [singleton](https://de.wikipedia.org/wiki/Singleton) that derives from ASAPApplication. 

# Initialization
You have designed your application. You know its parts. You described data structures, know your application logic and have probably a scratch of your front end. You are ready to implement an Android application.

First: Create a _singleton_ class that derives from [ASAPApplication](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/apps/ASAPApplication.java). 

Here is our [ASAPExampleApplication](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/example/ASAPExampleApplication.java)

```java
public class ASAPExampleApplication extends ASAPApplication {
    public ASAPExampleApplication(Collection<CharSequence> formats) {
        super(formats);
        this.id = ASAP.createUniqueID();
    }

    public CharSequence getASAPOwnerID() {
        return this.id;
    }
}
```

Let's have a look at the ```formats``` parameter.

Each application has at least one part. Most apps have more. A messenger app has a part that actually exchanges messages. Another part might allow exchanging personal information to manage contact list.

Each of such apps will use its own data structures, let's call them _formats_. You are free to define your own message format, contact information format or whatever. 

You have to inform the ASAPService what formats are supported with your application. Each part of your app must have a unique identifier. 

The [MIME approach](https://en.wikipedia.org/wiki/MIME) comes in handy. You could e.g. use a format like

```application/X-[YourAppPartFormat]```

Looks familiar? HTTP and Webbrowsers makes heavy us of it.

The ```super(formats)``` starts and initializes the ASAPService. You app is no ready to received messages with your announced format.

It is probably a good idea to implement a singleton / factory method like this

```java
public class ASAPExampleApplication extends ASAPApplication {
public class ASAPExampleApplication extends ASAPApplication {
    // make it private - see singleton pattern.
    private ASAPExampleApplication(Collection<CharSequence> formats) {
        super(formats);
        this.id = ASAP.createUniqueID();
    }

    public CharSequence getASAPOwnerID() {
        return this.id;
    }

    private static final ASAPExampleApplication singleton = null;

    public ASAPExampleApplication getASAPExampleApplication () {
        if(ASAPExampleApplication.singleton == null) {
            Collection<CharSequence> formats = new HashSet();
            formats.add("application/x-mySuperAppMessenger");
            formats.add("application/x-mySuperAppContacts");

            ASAPExampleApplication.singleton = new ASAPExampleApplication(formats);
        }

        return ASAPExampleApplication.singleton;
    }

}
```
## ID?
What is this id-thing?

```java
    ...
    this.id = ASAP.createUniqueID();
    ...
    public CharSequence getASAPOwnerID() {
        return this.id;
    }
```
Very good question. We try to get rid of as asap. It is bad design on our site. For the time being: Please copy those lines. Thank you.

# Listener
ASAP exchanges messages as [ASAPChunks](https://github.com/SharedKnowledge/ASAPJava/wiki#asynchronous-semantic-ad-hoc-protocol-asap---developer-api). There is no need to go into details: A chunk is simply a collection of message of the same ```format``` with the same ```uri```.

You have to register a listener if you want to get informed about newly arrived messages. [ASAPChunkReceivedListener](https://github.com/SharedKnowledge/ASAPJava/wiki#receive-asap-messages) is already explained. In Android, ASAPService receives ASAPMessages and notifies ASAPApplications with broadcasts. You do not have to be concerned about this. You just have to register your listener with the ASAPApplication.

```java
// somewhere initialized
ASAPExampleApplication asapApp = ... ;
 // see ASAPJAva and link above
ASAPChunkReceivedListener yourMessengerListener = ...;

asapApp.addASAPMessageReceivedListener
        ("application/x-mySuperAppMessenger", yourMessengerListener);
...
// to remove
asapApp.removeASAPMessageReceivedListener
        ("application/x-mySuperAppMessenger", yourMessengerListener);
```
Activities will listen for incoming messages in most cases. Don't forget activity lifecycle. It is often a good idea to add listeners with onCreate(), onStart() or onResume() and remove them with on onPause(), onDestroy(). But you will figure out what's best.

# Send messages
ASAPMessages are sent with [ASAPActivity](./ASAPActivity). It's because of Android: ASAPService send messages which is an Android Service. Such a service can be reached by a Android Activity. It is not a big problem. Most messages are a result of user interactions which happen within an activity. 

Algorithms which create messages _without_ user interactions can run in service side and don't need this library at all. They can directly use [ASAPJava](https://github.com/SharedKnowledge/ASAPJava/wiki)


