# Intro
The Asynchronous Semantic Ad-hoc Protocol (ASAP) is address and content-based routing protocol for large scaled ad-hoc networks. OK, now in English:

Some apps want to deliver messages from phone to phone with an ad-hoc network, like Bluetooth. Some even want a hop-to-hop feature, like A sends something to B, B to C and so forth. 

Classic ad-hoc network routing protocols (like DSDV, DSR) do not fit exactly. They look for an existing route from A to C at a specific moment. But what if B moves, has first a connection with A which get lost and finally connects with C. There would never be a route from A to C over B at _one_ moment in time. We talk about _delayed_ ad-hoc networks. B could transmit the message anyway. But not with an ad-hoc network routing protocol.

BTW, human society always was such an ad-hoc network. We meet, talk, meet others, talk again... Call it gossip. We call it _routing in large scale delayed ad-hoc networks_.

The good old SMTP follows the store-and-forward concept to deliver e-mails from host to host. ASAP follows that idea. But it does not require Internet. It only requires point-to-point protocols, regardless of their reliability. UDP is fine. TCP is good as well. A secured channel via TOR is even better. Bluetooth works as well as Wifi Direct, LoRa etc. pp. ASAP has no requirements at all. Connection breakdown is considered normal. ASAP does not assume that a connection to another peer can be re-established. ASAP works like it's other meaning implies: It delivers messages as soon as possible.

Each ASAP message can (no _must_) have a sender, recipient and a uri. The later allows a semantic tagging which allows implementing content-based routing. Each peer can decide based on a topic whether to forward a message or not. You could implement a pure decentralized variant of something like Twitter with that feature. The ultimate echo chamber.

We use the term _peer_ with ASAP due to the lack of a better name. ASAP is not basis of a Peer-to-Peer system, though. A P2P system is meant to optimize throughput of a network by an adaptive data allocation strategy. ASAP is much easier. An ASAP peer has got data. It can transmit and received data. That's it. Your app can make more of it.

Your messages could be chat messages, smart contracts, a certificate. Any app that can work by exchanging message is an ASAP app. As we could see, ASAP mimics verbal communication in a very rudimentary way. Anything that can be done by verbal communication can be blueprint of a ASAP application. We would not introduce an artifical server which does not exist in human verbal communication. We would implement it the same way we talk. It would be as secure as a private verbal conversation.

Before you begin, have a look at the [ASAP wiki](https://github.com/SharedKnowledge/ASAPJava/wiki) to learn the view core concepts.
This repository is *not* the ASAP implementation. This project provides an Android library for a (hopefully) convinient way to build decentralized systems with Android.

Version 1 supports Bluetooth as layer 2 protocol. We work on others (Wifi, LoRa but also wide range networks, especially SMTP, TOR etc.).

## Architectural concepts
An [ASAPPeer](https://github.com/SharedKnowledge/ASAPJava/wiki#asap-peer) is the central element. It stores, delivers and received messages from other peers. An ASAPPeer runs as a service in this library. It runs in the background, establishes ad-hoc connection whenever possible and allowed. It launches [ASAP sessions](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAP-Session) automatically. 

You application has not to deal with any details of layer 2 protocols, like connection establishment, sending data etc. pp. Your application just sends and receives messages. ASAP makes the store and forwarding. Your application can control the behaviour of the ASAPService, though.

Android applications can send messages to services. Service use broadcast to notify activities. We use the same concept in the library and hide those details from you application.

The [ASAPApplication](../ASAPApplication) is the application side proxy of the ASAPPeer running in the service. You must implement a _singleton_ class that is a aubclass of ASAPApplication. Example code follows later.

ASAP messages are exchanged whenever peers [encounter](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAP-Session) each other. Your app stores messages. The ASAPService performs that exchange and notifies ASAPApplication about received data. You implement a listener and subscribe with ASAPApplication.

Android activities play an important role in those scenarios. The manage to get information from users (e.g. a message in a chat) and show information on screen. Activities actually send and receive messages. [ASAPActivity](../ASAPActivity) provides a number of useful methods. Activities who deal with message exchange must be a subclass of ASAPActivity. ASAPActivity will bind to and unbind from the ASAPService during ```onCreate()``` and ```onStop``` They register themselves as broadcast listener and so an. ASAPService (service site) and ASAPApplication (your app site) communication is hidden in this library and that is a good thing. It makes implementing much easier.

It is actually pretty simple to implement a Bluetooth based messenger with this library. The [example code](https://github.com/SharedKnowledge/ASAPAndroid/tree/master/app/src/main/java/net/sharksystem/asap/android/example) code consists of four classes which are not very complicated. The complex stuff is hidden in this library. As it should be.

## Creating / Installing the library
This project is meant to be used as library. Check out the code an compile it into a lib. Make sure that the build.gradle file in your app folder (!) contains a line like that:

`apply plugin: 'com.android.library'`

You can also download a released version, see [ASAPAndroid-Release](https://github.com/SharedKnowledge/ASAPAndroid/releases)

Import the library in your Android application as new module. See Android-Studio reference how to add modules to your application.

# Implement you app
## Design communication
Your first job is to define your application. You app consists of a number of peers which can store data. You are free to describe the data structure. You are not free to define when a data exchange is made. See peers as autonomeous entities who can move and establish connection on their own. Often, peers and (human) users could and should be seen as a unit, literally when it comes to smartphone apps. User can move and switch on and off their phones as they please. At least, they should have that freedom.

If your application requirements do not fit to this model - you are not going to implement a decentralized application. That's no problem, though.

Define datastructures and behaviour. Ask yourself: What data structures are transmitted and what algorithms are to be performed when data arrive. Write it down.

You can start implementing with this design.

