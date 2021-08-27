Android devices often provide a set of point-to-point protocols. Those protocols can easily managed from you activities if they derive from ASAPActivity.

# Bluetooth
```java
YourActivity extends ASAPActivity {
...
    this.startBluetooth();
    this.stopBluetooth();
}
```
Bluetooth is switched on or off. This library will initiate an ASAP encounter whenever a _paired_ device comes close. 

```java
YourActivity extends ASAPActivity {
...
    this.startBluetoothDiscoverable();
    this.startBluetoothDiscovery();
}
```
This device becomes discoverable or starts discovering other devices in it surrounding. Both actions stop automatically after about a minute.

```java
YourActivity extends ASAPActivity {
...
    this.isBluetoothDiscoverable() 
    this.isBluetoothDiscovery() 
    this.isBluetoothEnvironmentOn() 
}
```
You activity can check Bluetooth related status.

# Hub management
TODO