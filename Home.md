# ASAPJava first
We assume:
* Your are familiar with the [ASAPJava](https://github.com/SharedKnowledge/ASAPJava/wiki) 
* You implemented (a little) ASAP/Shark app.
* You plan to implement an Android GUI for your app and to use protocols provided by your Android device.

# Your app logic needs no changes
You application logic uses [ASAPPeer](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPPeer) or even better [SharkPeer](https://github.com/SharedKnowledge/ASAPJava/wiki/SharkComponent) to deliver messages with your  ASAP P2P network. Here is the good news. Both interfaces are available in Android if you use this library. The is no need the change a single line in your application logic. 

The recommended way is this:
1. Implement your application logic.
2. Test it in a pure Java environment, see [ASAPJava lib](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPPeer)
3. produce a lib (Produce JVM byte code. Go to your class files root directory. Produce a jar file with the jar command.)
4. [Setup a new Android project](./Setup). Add your lib (beside others) to this project.
5. Implement a GUI.

Suggested rules:
* Your Android project only implements a GUI, no application logic.
* You find a bug in your app logic (will happen) - go back to your Java program. Fix the bug. Produce a new lib and come back here. This procedure is much faster. It keeps your code split into application logic and GUI – separation of concern, MVC etc. are very effective principles. It gives you even the chance to implement an alternative (G)UI beside Android for your app if you like.

# ASAPService - ASAPActivity
TODO