## Requirements
In order to run an application with Connichiwa, you need the following:

* A Mac with XCode (for now)
* At least one iOS device running either iOS 7 or iOS 8 (for now)

Please note that we are actively working on removing the Apple dependencies. If you are not a a Mac user, please check back in a few weeks.

## How does it work?
In order to detect other devices, Connichiwa needs help by iOS. This is why a Connichiwa application is deployed through XCode. Also, Connichiwa runs a webserver right on your iOS device, so you don't need to take care of setting up a server. Sounds difficult? It's not. With our example application you can [get your web application running in a matter of minutes](## Step 1: Get the example project). You need to add your web application to an XCode project that uses Connichiwa. By running the application on your iOS device, you will also deploy your web application and Connichiwa will then take care of running it.

## Step 1: Get the example project
The easiest way to create a Connichiwa application is to use the [example application](http://template.connichiwa.info). It is a single-view iPhone and iPad application with a fullscreen webview that displays Connichiwa. 

1. Download the [example application](http://template.connichiwa.info)
2. Double-click `ConnichiwaExampleApplication.xcodeproj`
3. Put everything related to your web application into the `www` folder. To get there, right-click it in XCode and select `Show in Finder`. Every file put into this folder will automatically be detected by XCode and copied to your iOS device.
4. Deploy the application to an iOS device

## Step 2: Start Developing!
You are ready to create a Connichiwa web application! Check out [[this page]] to find out how.

-----

#### Need more flexibility?
If you want more control and build the Framework by yourself (without using the example project) check out [[Building Connichiwa from Source]]