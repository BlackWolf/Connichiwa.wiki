## Introduction
So, you have [set up an XCode project](First Steps: Create a Connichiwa Application) and are ready to get to the sweetness of Connichiwa? Alright, let's roll!

First, when you press "Run" in XCode, your web application is deployed to your iOS device and started. Great! You can now get remote devices to connect to your app in several ways:

* Other iOS devices running your app will be detected automatically. If you connect to them, Connichiwa will handle the handshake and launch your application on the remote device fully automated.
* Other Mac OS X computers running the [Connichiwa Client for Mac](http://mac.connichiwa.info) will be automatically detected and connected in the same way
* Other devices need to be in the same network (either Wi-Fi or Bluetooth) as your iOS device. They can then join through any web browser by opening the URL `http://IP:8000/remote`, where `IP` is the IP of the device running the application. This can be basically anything - another iOS device, an Android device, Window, Mac OS X, Linux, Chrome OS, ... . 

Now you know how to get other devices to connect to your app. Now let's finally do something with this!

## Preparing your web app
To use Connichiwa, you need to have the following in your `<head>`:

```HTML
<script src="/connichiwa-scripts/gyro.min.js"></script>
<script src="/connichiwa-scripts/jquery.js"></script> <!-- You can also use your own jQuery -->
<script src="/connichiwa/connichiwa.js"></script>
```

## Detecting & Connecting Other Devices
Let's start by reacting to new and lost nearby devices:

```JS
Connichiwa.on("deviceDetected", function(device) {
    $("#lastaction").append(device.getName()+" has been detected!");
});

Connichiwa.on("deviceLost", function(device) {
    $("#lastaction").append(device.getName()+" was lost!");
});
```

`Connichiwa.on()` adds a callback function for the given Connichiwa event. In this case, we add callbacks to the `deviceDetected` and `deviceLost` events. Both events have a single parameter: A `CWDevice` object, see [[the short API Documentation]] for details. 

Detecting devices is great, but we want to do something we them! Let's connect detected devices:

```JS
Connichiwa.on("deviceDetected", function(device) {
    $("#lastaction").append(device.getName()+" has been detected!");
    device.connect();
});

Connichiwa.on("deviceConnected", function(device) {
    device.append("Hi, I'm "+device.getName()+" and I am now part of your app!");
});
```

When a device was successfully connected, the `deviceConnected` event is fired. In this case, we use `CWDevice`'s `append()` method to append a text to each connected device.

## Distance Sensing
Now let's filter our devices: Connichiwa supports distance approximation, so let's only show content on closeby devices. For this, we replace `deviceConnected` with a new event, `deviceDistanceChanged`:

```JS
Connichiwa.on("deviceDistanceChanged", function(device) {
    if (device.isConnected() && device.distance < 2.0) {
        device.append("Hi, I'm "+device.getName()+" and I am now part of your app!");
    }
});
```

You should notice two things: 

1. We check if the device is connected using `isConnected()`. The reason is that `deviceDistanceChanged` is also fired for non-connected devices

2. The approximated distance in meters is easily available as a property of `CWDevice`

## Putting it together
Alright, let's put everything together: With a few lines, we will create an application that detects and connects nearby devices and creates a log of them. Remote devices will show and live-update their distance to the main device. Devices where the distance cannot be determined will show a replacement message:

```HTML
<div id="devicelog"></div>

<script>
Connichiwa.on("deviceDetected", function(device) {
    $("#devicelog").append(device.getName()+" has been detected!<br/>");
    device.connect();
});

Connichiwa.on("deviceLost", function(device) {
    $("#devicelog").append(device.getName()+" was lost!<br/>");
});

Connichiwa.on("deviceDistanceChanged", function(device) {
    if (device.isConnected()) {
        device.append("Hi, I'm "+device.getName()+" and I'm "+device.distance+"m from you.");
    }
});
</script>
```


## Executing JavaScript on remote devices
Oftentimes, you want to execute JavaScript on a connected device. There are three ways to do that:

1. We can append a `<script>` tag using `append()`:  
    ```JS
    device.append("<script>alert('custom javascript on remote devices!');</script>");
    ```

2. Connichiwa provides a `loadScript` method to load JavaScript files on remote devices. A callback is executed once the JavaScript was loaded:  
    ```JS
    device.loadScript("/myScript.js", function() {
        alert("myScript.js was loaded and can be used!");
    });
    ```

3. Connichiwa can automatically load scripts on any connected device for scripts that you need on any remote device anyway:
    ```JS
        Connichiwa.autoLoadScripts = [ "/firstScript.js", "secondScript.js" ];
    ```