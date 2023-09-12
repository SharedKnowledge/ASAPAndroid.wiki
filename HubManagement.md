A hub is a remote entity that allows peer encounter of long wide area networks and routed protocols, e.g. IP, see [ASAPHub wiki](https://github.com/SharedKnowledge/ASAPHub/wiki).

In ASAPHub terms: We are on _peer side_. We want our peer establish a new connection to another peer over a hub. First, we need a connection to a hub.

```java
SharkPeer sharkPeer = …; // discussed previous sections
HubConnectorDescription hubDescription = TCPHubConnectorDescription(“localhost”, 7070, true);
sharkPeer.addHubDescription(HubConnectorDescription hubDescription);
```
We introduced a concept of hub descriptions. It describes how to connect to a hub. 

A hub is provides an open port 7070 via TCP in our example. The final ```true``` set the _multichannel option_ on. A new TCP connection is established for each peer encounter. This peer can communicate with more than one peer. There are more than one connection to the hub. You decide in your application context if either of both is an advantage, a disadvantage or neither.

Descriptions can be removed yb calling ```removeHubDescription(hubDescription)```.

# Dis/connect hubs
Hub connections are described with a SharkPeer instance. Connections can establish in any subclass of ASAPActivity:

```java
YourActivity extends ASAPActivity {
...
    // connect all described hubs
    this.connectASAPHubs();
    ...
    // disconnect from all hubs
    this.disconnectASAPHubs();
...
}
```
Note: Adding and removing hub descriptions can have an effect on open hub descriptions:

Hub descriptions are defined on application side and are transmitted to service side of this library. A synchronization is performed whenever a change occurs. It is tested of each open hub connections is still in our hub description list. Connection is closed if this is not the case.

# HubConnectionManager

To establish a connection to the ASAPHub, ASAPAndroid utilizes the HubConnectionManager interface provided by the hub. The ASAPAndroid library is divided into a service and an app layer. At the service layer, the HubConnectionManagerService class is responsible for the connection to the ASAPHub. Connection management to the hub occurs at the service layer. Since the service layer is controlled by messages from the app layer, the HubConnectionManagerService class must additionally implement the HubConnectionManagerMessageHandler interface. At the application level, essentially only the commands that should be executed on the service side are received. The Hub connection at the application level is managed by the HubConnectionManagerApplicationSide class.

![class_diagram_hub_connection_manager](https://www.plantuml.com/plantuml/svg/hL91JiCm4Bpd5JuMGVs2gceeXo9HgL9UiBMNniAnBQyJKG5_nwQf2oWLGSefzkxEpap6AmhWGzleGcWWOWO3fnhy2nqfOCE1m74mqbibEJX7VDFkrzOO545PimK31_IbSre9I9LAIMHlnPoLLRahur2dmf6bDUTBx3qf2ekug8TN0K9BwnhC0MNgeK6_PBe_5RUiY_HCd6WZRdOHOVq3al3A9VARywXKz8zfaVtq6guXxlRMQeGBqkEpHwhZU98zo_NMIGXuBlTs1rSkCmPazZxxuzzyusziX-DX7qKn9cX2toc1WrbNfzwFd7U8_YlZTEXh5osFZTEipjVOZqi3lWOcJj_fSqX6VpkC2WODiSKxvzCy_47EUo0bhX3FvzCGZtUxHQButKG6dRrFy1OcjZwUTuL6jet-1000)

## Establishing a Connection to the Hub

If Alice wants to establish a connection to the ASAPHub from any app that uses the ASAPAndroid library, she calls the `connectHub` method of the `HubConnectionManagerApplicationSide` class with the connection parameters to the hub. Now, the app layer needs to notify the service layer of the ASAPAndroid library. To do this, the connection parameters are serialized, and the serialized message is sent to the service layer using the `sendMessage2Service` method. Once the message is received on the service layer by the `ASAPMessageHandler`, the connection parameters are deserialized. Then, the `HubConnectionManagerServiceSide` is notified that a new connection request exists. The connection parameters of the connection request are stored in a list. This is done by calling the `connectHub` method in the `BasicHubConnectionManager` class. Finally, the `connectASAPHubs` method of the `HubConnectionManagerImpl` class is called. This method is responsible for the actual connection establishment. The method iterates through the list of all connection requests and establishes a connection to each hub listed there.

![sequence_diagram_connect_hub](https://www.plantuml.com/plantuml/svg/ZPD1QiCm44NtEiLSm9ik0obH0oLT10e-mLGUR55vx4foeBUlffKBRXMidVX-y_-tHpw5Y3ukerFXtVAC7aS8zB4G6xfI2DYJThPdyBOVeafdGz0ymcLvEq_CPAAT-8gSEA_dEJr6KLhRqG7C3v5OLS5NseBuhiXvGEwfgxNFR_IC9ax-KvmyOQGylR7CgFepqjILh2saM_sg4tEpKUe4uZNueIL_iuRK1gcDbw5iT47k7FarRQiUOFW-PBKuLqxCzIIjj11qSLMFn-WNKh1d8qbF6AmfSPlB1FSvQ7RxrbKf8Y_Zx7wRoBTAK51mbwrgGzof7KPy_g-cxfB9tfD2wfI2v4V_0W00)

