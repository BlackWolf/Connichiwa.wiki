## Include the API
In order to use any Connichwa functions, you need the following in your `<head>`:

```HTML
<script src="/connichiwa-scripts/gyro.min.js"></script>
<script src="/connichiwa-scripts/jquery.js"></script> <!-- You can also use your own jQuery -->
<script src="/connichiwa/connichiwa.min.js"></script>
```

## Connecting other devices
There are numerous events related to device detection and connection. You can attach one ore more callback functions to a device using `Connichiwa.on()`, for example:

```JS
Connichiwa.on("deviceConnected", function(device) {
    /* Do something with the connected device */
});
```

Every such callback will receive a single argument of type `CWDevice`. See the [[API Documentation|First Steps: Quick API Documentation]] to learn the details of `CWDevice`.

##### Detection
When a device running a Connichiwa application (currently iOS or Mac OS X devices) is near your device, it will be detected using Bluetooth and trigger the `deviceDetected` event. When the Connichiwa application is terminated, Bluetooth is switched off or the device moves out of range, it will trigger the `deviceLost` event. 

Please note that devices that connect directly through a web browser will not trigger detection events, but only connection-related events.

**Example**:
```JS
Connichiwa.on("deviceDetected", function(device) {
    //Create a div that represents the device and add it to the body.
    //This way, we will see a list of all nearby devices
    var deviceDiv = $("<div></div>");
    deviceDiv.attr("id", "device-"+device.getIdentifier());
    deviceDiv.html("<b>"+device.getName()+"</b>");
    $("body").append(deviceDiv);
});

Connichiwa.on("deviceLost", function(device) {
    $("device-"+device.getIdentifier()).remove();
});
```

##### Distance Approximation
The distance to detected devices is approximated and accessible through the `CWDevice`'s `distance` property. The distance if given in meters. Changes in the distance trigger the `deviceDistanceChanged` event. Please be aware that this distance is an approximation based on the bluetooth signal strength. This approximation can be inaccurate, in particular with many Bluetooth devices nearby. Your application should never rely on exact values.

**Example**:
```JS
Connichiwa.on("deviceDistanceChanged", function(device) {
    //Update the device's div to include the current distance
    $("device-"+device.getIdentifier()).html("<b>"+device.getName()+"</b><br/>"+device.distance+"m");
});
```

##### 