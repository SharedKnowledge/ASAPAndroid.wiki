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


