Here comes a simple rule. Please follow it and you won't have any trouble:

_Each of your activities derives from ASAPActivity_. That's it.

```java
YourActivity extends ASAPActivity {...}
```
**There is one exception from this rule:** The InitialActivity must no be an ASAPActivity.

You inherit a lot of useful methods, e.g. 
```java
ASAPPeer asapPeer = this.getASAPPeer();
```
You can always get a reference to the ASAPPeer that runs behind the curtains if you need it.
