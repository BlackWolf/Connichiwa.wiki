## Introduction
So, you have [set up an XCode project](First Steps: Create a Connichiwa Application) and are ready to get to the sweetness of Connichiwa? Alright, let's roll!

First, when you press "Run" in XCode, your web application is deployed to your iOS device and started. Great! You can now get remote devices to connect to your app in several ways:

* Other iOS devices running your app will be detected automatically. If you connect to them, Connichiwa will handle the handshake and launch your application on the remote device fully automated.
* Other Mac OS X computers running the [Connichiwa Client for Mac](http://mac.connichiwa.info) will be automatically detected and connected in the same way
* Other devices need to be in the same network (either Wi-Fi or Bluetooth) as your iOS device. They can then join through any web browser by opening the URL `http://IP:8000/remote`, where `IP` is the IP of the device running the application. This can be basically anything - another iOS device, an Android device, Window, Mac OS X, Linux, Chrome OS, ... . 

Now you know how to get other devices to connect to your app. Now let's finally do something with this!

## Preparing your web app
To use Connichiwa, you need to have the following in your `<head>`:

    <script src="/connichiwa-scripts/gyro.min.js"></script>
    <script src="/connichiwa-scripts/jquery.js"></script> <!-- You can also use your own jQuery -->
    <script src="/connichiwa/connichiwa.js"></script>

## Detecting & Connecting Other Devices

    Connichiwa.on("deviceDetected", function(device) {
        $("#lastaction").append(device.getName()+" has been detected!");
    });

    Connichiwa.on("deviceLost", function(device) {
        $("#lastaction").append(device.getName()+" was lost!");
    });

As you can see, Connichiwa passes `deviceDetected` and `deviceLost` events to your app. Connichiwa events can be handled with the `Connichwa.on()` method. Both events get a `CWDevice` object passed, see [[the short API Documentation]] for details. 

Now, let's change the code so each detected device is connected. We need to connect to another device so we can show content on it:

    Connichiwa.on("deviceDetected", function(device) {
        $("#lastaction").append(device.getName()+" has been detected!");
        device.connect();
    });

Once a device has been connected, the `deviceConnected` event is fired:

    Connichiwa.on("deviceConnected", function(device) {
        device.append("Hi, I'm "+device.getName()+" and I am now part of your app!");
    });

Connichiwa provides convenient functions to show or update content on other devices. In this case, we used `CWDevice`'s `append()` to add a given piece of HTML to the other device's body.

## Executing JavaScript on remote devices
Oftentimes, you want to execute JavaScript on a connected device. There are three ways to do that:

1. We can append a `<script>` tag using `append()`:  
`device.append("<script>alert('custom javascript on remote devices!');</script>");`

2. Connichiwa provides a `loadScript` method to load JavaScript files on remote devices. A callback is executed once the JavaScript was loaded:  

    device.loadScript("/myScript.js", function() {
        alert("myScript.js was loaded and can be used!");
    });

3. Connichiwa can automatically load scripts on any connected device for scripts that you need on any remote device anyway:

   Connichiwa.autoLoadScripts = [ "/firstScript.js", "secondScript.js" ];
 
## Proximity Sensing
