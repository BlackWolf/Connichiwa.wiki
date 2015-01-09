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
A remote device only gets really useful if you can execute JavaScript on it. There are three ways to do that:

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
Attaches the given callback to Connichiwa's own load event. This is equivalent to jQuery's `load()` except it also fires when the page was loaded before the callback is attached. This is particularly useful on remote devices, where we often load JavaScript files asynchronously.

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

##### `Connichiwa.onMessage(name, callback)`
Every time a message with the given name is received from another device, the given callback will be executed. This is the main way to react to messages from other devices. The callback will receive a single argument, which is the message that has been passed to `Connichiwa.send()` or `Connichiwa.broadcast()`. 

**Additional message properties**:

Connichiwa adds some properties to a message when sending it that can be useful:

* `_source`: The identifier of the sending device
* `_target`: The identifier of the receiving device (the current device), but can also be the strings "master" or "broadcast"
* `_id`: A unique ID that identifies each message
* `_name`: The message name

**Arguments**:
* `name`: The name of the messages that callback should be attached to
* `callback`: The callback function to execute when messages with the given name are received

**Example**:
```JS
var message = { "newvalue" : 90 };
Connichiwa.send(device, "rotate", message);

//... on another device (or the same device), the message can be handled...

Connichiwa.onMessage("rotate", function(message) {
   infoPanel.css("-webkit-transform", "rotate("+message.newvalue+"deg)");
});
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

## `CWDevice`
A lot of messages in Connichiwa use objects of type `CWDevice` - for example every device-related event (such as `deviceDetected`). You also need `CWDevice` objects to send messages to another device.

##### `getIdentifier()`
Returns the unique identifier of the device, as the string representation of a 128-bit UUID

##### `getLaunchDate()`
Returns the startup time of Connichiwa on the device

##### `getName()`
Returns the name of the device as a string or the string "unknown"

##### `getPPI()`
Returns the pixels per inch (pixel density) of the device's display. This might be an approximation.

##### `isLocal()`
Returns `true` if the `CWDevice` represents the current device, otherwise `false`

##### `isNearby()`
Returns `true` if the device is in Bluetooth range and detected and `false` if the device has been lost

##### `canBeConnected()`
Returns `true` if a call to `connect()` will have an effect on this device. This returns `false` if the device is out of range or already connected.

##### `isConnected()`
Returns `true` if the device is connected and can be used by the application. Calls such as `append()` or `loadScript()` will have no effect as long as the device is not connected.

##### `connect()` (master only)
The master device can connect nearby devices by calling this method on a `CWDevice`. If the device is already connected this method will have no effect.

##### `append(targetElement, html)`
Will append the given piece of HTML (or a copy of the given DOM or jQuery object) to the given element on the device.

**Arguments**:
* `targetElement` - A CSS selector that represents an element on the target device. The given HTML will be appended to that element using jQuery's `append()`. Can also be a DOM or jQuery object, in which case an id-based selector will be created. If the selector returns no matches on the other device, this method will have no effect. If the selector has multiple matches, this method will behave like jQuery's `append()` for multiple matches.
* `html`: Can be either a string representing HTML code, a DOM object or a jQuery object. The latter two will be cloned and converted to HTML. The HTML code represented by this will be appended to the device.

**Example**:
Append a piece of HTML code to the device's `<body>` tag:
```JS
device.append("body", "<b>Some HTML code</b>");
``` 

Append a copy of an jQuery object to the device's `<body>` tag:
```JS
device.append("body", $(infoPanel));
``` 

Append a piece of HTML code to an HTML element with ID "container" on the device. If no such HTML element exists on the remote device, this call will have no effect.
```JS
var container;
Connichiwa.onLoad(function() {
    container = $("<div></div>");
    container.attr("id", "container");
    container.html("<b>Welcome to Connichiwa!</b>");
    $("body").append(container);
});

Connichiwa.on("deviceConnected", function(device) {
    device.append(container, "<b>Some HTML code</b>");
});
``` 

##### `loadScript(url, callback)`
Loads the JavaScript file at the given URL on the device. The optional callback function is executed after the script has been loaded.

**Arguments**:
* `url`: A URL to a JavaScript file that should be loaded on the device
* `callback` (optional): Will be called after the file has been loaded

**Examples**:
```JS
Connichiwa.on("deviceConnected", function(device) {
    device.loadScript("/remoteScript.js", function() {
        //remoteScript.js has loaded, which contained our Connichiwa code for the other device
        //Now that our remote device installed its event handlers, it will respond to our messages
        var message = { "newvalue": 90 };
        device.send("rotate", message);
    });
});
```

##### `send(name, message)`
A shortcut for `Connichiwa.send(device, name, message)` with the `CWDevice` as the first parameter.

## Device Stitching
Connichiwa supports "device stitching", which means determining the relative position of two devices using a cross-device gesture. The documentation for this will be coming soon :-)