## Global Stuff
##### `Connichiwa.isMaster()`
`true` if the current device is the master device (where your application is running). `false` if the device is a remotely connected device

##### `Connichiwa.getIdentifier()`
A string representing a 128-bit UUID, in the form `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. This is the unique identifier of the current device

##### `Connichiwa.autoConnect` (master only)  
Setting this to true will make Connichiwa automatically connect any device in range. 

##### `Connichiwa.autoLoadScripts` (master only)
An array of paths. Each path should point to a JavaScript file that will be automatically loaded on each connected device.

## Executing JavaScript on remote devices
For almost any application you will need to execute custom JavaScript on remote devices. There are three ways to do that:

1. Append a `<script>` tag using `Connichiwa.append()`. `device` is a `CWDevice` object.
    ```JS
    Connichiwa.append(device, "<script>alert('custom javascript on remote devices!');</script>");
    ```

2. Using `Connichiwa.loadScript` method to load an entire file. `device` is a `CWDevice` object. The callback is optional and is called after the JavaScript was loaded:
    ```JS
    Connichiwa.loadScript(device, "/myScript.js", function() {
        alert("myScript.js was loaded and can be used!");
    });
    ```

3. Connichiwa can automatically load scripts on any connected device:
    ```JS
        Connichiwa.autoLoadScripts = [ "/firstScript.js", "secondScript.js" ];
    ```

## Events
#####  `Connichiwa.onLoad(callback)`
Attaches the given callback to Connichiwa's own load event. On the master, this is equivalent to jQuery's `load()`, on remote devices this will be fired at an appropriate time when everything Connichiwa-related has been loaded:

**Arguments**:
* `callback`: The callback to execute when the load event fires

**Example**:
```JS
Connichiwa.onLoad(function() {
    /* Do something with Connichiwa, you can be sure it has been loaded now. */
});
```

##### `Connichiwa.on(event, callback)` (master only)
Attaches a callback to the given event. Connichiwa sends a number of events to your application, mostly related to nearby devices. Connichiwa sends a number of events to your application. 

**Possible Events**:
* `deviceDetected`: Sent when a new device was detected nearby. Receives the detected `CWDevice` as its only argument.
* `deviceDistanceChanged`: Sent when the distance of a nearby device changes. Is sent for ALL nearby devices, not only connected devices.  Receives the detected `CWDevice` as its only argument.
* `deviceLost`: Sent when a previously detected device was lost.  Receives the detected `CWDevice` as its only argument.
* `deviceConnected`: Sent when a remote device was connected. The device can now be used as a remote device.  Receives the detected `CWDevice` as its only argument.
* `connectFailed`: Sent when the connection to a remote device failed.  Receives the detected `CWDevice` as its only argument.
* `deviceDisconnected`: Sent when a connected remote device was disconnected.  Receives the detected `CWDevice` as its only argument.

**Arguments**:
* `event`: The name of the event to handle
* `callback`: The callback to execute when the given event is triggered

**Example**:
```JS
Connichiwa.on("deviceDetected", function(device) {
    device.connect();
});
```

### Custom Messages
Your application can also create and respond to custom messages, which is the main way of communication between devices.

##### `Connichiwa.send(device, name, message)`
Sends the given message (a JSON object) with the given name to the given device.

**Arguments**:
* `device`: A device identifier, a CWDevice or the string "master". The message target.
* `name`: The name of the message.
* `message`: A valid JSON object that can contain arbitrary key-value pairs which will be sent to the target device. Keys starting with an underscore `_` are reserved by Connichiwa and should not be used.

**Example**:
```JS
var message = { "newvalue" : 90 };
Connichiwa.send(device, "rotate", message);

//... on another device (or the same device), the message can be handled...

Connichiwa.onMessage("rotate", function(message) {
   infoPanel.css("-webkit-transform", "rotate("+message.newvalue+"deg)");
});
```

##### `Connichiwa.broadcast(name, message, sendToSelf)`
Broadcasts the given message with the given name to all devices. If `sendToSelf` is set to true, the message will also be broadcasted to the device where the call originated from.

**Arguments:**
* `name`: The name of the message.
* `message`: A valid JSON object that can contain arbitrary key-value pairs which will be sent to the devices. Keys starting with an underscore `_` are reserved by Connichiwa and should not be used.
* `sendToSelf`: If set to `true`, the message will also be sent to the device that calls `broadcast()`, otherwise it won't. Default: `false`

**Example**:
```JS
var message = { "newvalue" : 90 };
Connichiwa.broadcast("rotate", message, true);
```

##### `Connichiwa.respond(originalMessage, responseName, response)`
Convenience method that will respond to a message. The given response will be sent back to the device the given originalMessage originated from.

**Arguments**:
* `originalMessage`: The message to respond to. The response will be sent to the device this message came from.
* `responseName`: The name of the response message.
* `response`: A valid JSON object that can contain arbitrary key-value pairs which will be sent. Keys starting with an underscore `_` are reserved by Connichiwa and should not be used.

**Example**:
```JS
Connichwa.onMessage("rotate", function(message) {
    infoPanel.css("-webkit-transform", "rotate("+message.newvalue+")");
    var response = { "success": true };
    Connichiwa.respond(message, "didrotate", response);
});
```

## Device Stitching
Connichiwa supports "device stitching", which means determining the relative position of two devices using a cross-device gesture. The documentation for this will be coming soon :-)