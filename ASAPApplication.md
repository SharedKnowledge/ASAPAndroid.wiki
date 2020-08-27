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
