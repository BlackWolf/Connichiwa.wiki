## Global Stuff
Connichiwa has some global variables and settings that you can adjust. These are:

* `Connichiwa.isMaster()`: `true` if the current device is the master device (where your application is running). `false` if the device is a remotely connected device
* `Connichiwa.getIdentifier()`: A string representing a 128-bit UUID, in the form `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. This is the unique identifier of the current device
* `Connichiwa.autoConnect` (only on master): Setting this to true will make Connichiwa automatically connect any device in range. 
* `Connichiwa.autoLoadScripts` (only on master): An array of paths. Each path should point to a JavaScript file that will be automatically loaded on each connected device.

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
### The onLoad event
Connichiwa sents its own onLoad event. A callback can be attached to it using `Connichiwa.onLoad()`. On the master, this is equivalent to jQuery's `load()`, on remote devices this will be fired at an appropriate time when everything Connichiwa-related has been loaded:

```JS
Connichiwa.onLoad(function() {
    /* Do something with Connichiwa, you can be sure it has been loaded now. */
});
```

### Device Events
Connichiwa sends a number of events to your application. These events are **not** sent to remote devices. They are handled using `Connichiwa.on()`, which is only available on the master device. It takes the name of the event and the callback to execute when the event is triggered. For example:

```JS
Connichiwa.on("deviceDetected, function(device) {
    /* Handle the deviceDetected event */
});
```

The events sent by Connichiwa are:

* `deviceDetected`: Sent when a new device was detected nearby
* `deviceDistanceChanged`: Sent when the distance of a nearby device changes. Is sent for ALL nearby devices, not only connected devices.
* `deviceLost`: Sent when a previously detected device was lost
* `deviceConnected`: Sent when a remote device was connected. The device can now be used as a remote device.
* `connectFailed`: Sent when the connection to a remote device failed.
* `deviceDisconnected`: Sent when a connected remote device was disconnected

### Sending & Handling custom events
Your application can also create and respond to custom events, which is the main way of communication between devices. 