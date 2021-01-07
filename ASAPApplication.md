You have designed your application. You know its parts. You described data structures, know your application logic and have probably a scratch of your front end. You are ready to implement an Android application.

This library has two parts. An ASAP peer runs within a service (in short: the _ASAPService_). Once it is started, it establishes connections two other peers and runs ASAP session. You wont be bothered by this service. [ASAPApplication](http://sharksystem.net/asap/javadocASAPAndroid/net/sharksystem/asap/android/apps/ASAPApplication.html) is your facade. It is a facade that makes it easy communicate with the ASAPService.

You should implement a [singleton](https://de.wikipedia.org/wiki/Singleton) that derives from ASAPApplication. 

# Initialization
Setting up an application can be very easy but also painstaking. It is fairly straightforward with this lib, though. 
There are two steps:

* create the ASAPApplication object
* launch ASAP service

We strongly suggest to follow that pattern below. Implement a class that derives from ASAPApplication and implement a static method that is called during setup of your application. Here is a part of our [ASAPExampleApplication](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/example/ASAPExampleApplication.java) which works fine.

One hint: ASAPApplication behaves as singleton and so does your derived class. An object reference to your newly created object is kept as singleton in the ASAPApplication constructor ```super(formats, initialActivity);```. There is no need for you to implement the singleton pattern. It is already done.

```java
public class ASAPExampleApplication extends ASAPApplication {
    public static final String ASAP_EXAMPLE_APPNAME = "ASAP_EXAMPLE_APP";

    // your constructor
    private ASAPExampleApplication(Collection<CharSequence> formats, Activity initialActivity) {
        /* call super constructor - object reference of this newly created is kept and can be retrieved by 
           calling ASAPApplication .getASAPApplication
        */
        super(formats, initialActivity);

    }
    static ASAPExampleApplication initializeASAPExampleApplication(Activity initialActivity) {
        // ASAPApplication object already created?
        if(!ASAPApplication.asapApplicationInitialized()) {
            Collection<CharSequence> formats = new ArrayList<>();
            formats.add(ASAP_EXAMPLE_APPNAME);

            // create object - call super constructor in your constructor which remembers this (your) object
            new ASAPExampleApplication(formats, initialActivity);

            // step 2 - launch ASAPService
            ASAPApplication.getASAPApplication().startASAPApplication();
        } // else - already initialized - nothing happens.

        // return your newly created ASAPApplication object
        return (ASAPExampleApplication) ASAPApplication.getASAPApplication();
    }
}
```
We call the super constructor with two parameters ```super(formats, initialActivity)```. Let's have a look at the ```formats``` parameter.

Each application has at least one part. Most apps have more. A messenger app has a part that actually exchanges messages. Another part might allow exchanging personal information to manage contact list. Each of such apps will use its own data structures, let's call them _formats_. You are free to define your own message format, contact information format or whatever. You have to inform the ASAPService what formats are supported with your application. Each part of your app must have a unique identifier. 

The [MIME approach](https://en.wikipedia.org/wiki/MIME) comes in handy. You could e.g. use a format like

```application/X-[YourAppPartFormat]```

Looks familiar? HTTP and Webbrowsers makes heavy us of it.

An activity is required as second parameter. The library asks for several permissions. It must at least get access to network adapters. An activity is also required to bind (and launch) with a service. It is good practice to implement an initial activity for this reason, see below.

An ASAPApplication object is created after a successful return from ```super(formats, initialActivity)```.

Have a look at the factory method ```initializeASAPExampleApplication```. It produces an object an calls ```startASAPApplication()```. The service is started with this call and ASAP message can be exchanged.

## Initial activity
Initializing an application can be more painful than this simple scenario. Our [messenger example](https://github.com/SharedKnowledge/SharkNet2Android/wiki) requires some more steps during startup.

Contact information are read from external memory, an key store is opened etc. The application makes use of several sub components which can work independently. There wont be a lengthy discussion here but just a link to [SharkNetApp](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/SharkNetApp.java)

This example also taught us how useful an [initial activity](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/InitActivity.java) can be. Our [example](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/example/ASAPInitialExampleActivity.java) provides are very short version of this idea.

```java
public class ASAPInitialExampleActivity extends AppCompatActivity {
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        ASAPExampleApplication.initializeASAPExampleApplication(this);

        // launch real first activity
        this.finish();
        Intent intent = new Intent(this, ASAPExampleActivity.class);
        this.startActivity(intent);
    }
}
```
We defined in the manifest that this activity to be launched when the application starts. It has not even a view. It just initializes the application and creates the next activity.

Our [SN2 example](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/InitActivity.java) has a view more lines.
```java
public class InitActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        boolean launchFirstActivity = true;
        if(!SharkNetApp.isStarted()) {
            Log.d(this.getLogStart(), "Startup SharkNetApplication");
            SharkNetApp sharkNetApp = SharkNetApp.initializeSharkNetApp(this);
            Owner owner = sharkNetApp.getOwner();
            if (!owner.isOwnerSet()) launchFirstActivity = false;
        }

        if(launchFirstActivity) {
            // leave - we have no business here
            Intent intent = new Intent(this, MakanListActivity.class);
            this.startActivity(intent);
        } else {
            setContentView(R.layout.init);
        }
    }
...
}
```
We initialize the application. Is an owner already set. If so, we leave the activity an launch another one. We stick with this activity otherwise and ask for user information (not to be seen in the snipplet above but [here](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/InitActivity.java)).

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

