# Requirements
In order to run an application with Connichiwa, you need the following:

* A Mac with XCode (for now)
* At least one iOS device running either iOS 7 or iOS 8 (for now)

Please note that we are actively working on removing the Apple dependencies. If you are not a a Mac user, please check back in a few weeks.

# Get the example project
The easiest way to create a Connichiwa application is to use the example project we provide. 

# Start developing!


# Alternative Method: Build the Framework yourself
If you want more control you can build the framework by yourself. This allows you to make changes to the framework's source code. This way, you can also include the framework into your project so that an update of the framework is automatically reflected in your project.

## Build the Connichiwa Framework
1. Download Connichiwa from the [Project Page](https://github.com/BlackWolf/Connichiwa) or clone it and all submodules:

    git clone https://github.com/BlackWolf/Connichiwa.git --recursive

2. Open `Connichiwa.xcodeproj`
3. Make sure "Connichiwa Fat Binary" is selected as the current target at the top
4. Build the framework by pressing the start button or CMD+B

## Include Connichiwa into your Project
To include the framework into your project we need to find it: 

1. In Xcode, go to the Project navigator (CMD+1)
2. Open the `Products` folder. Right-click `libConnichiwa.a` and select `Show in Finder`
3. The directory will contain the files `Connichiwa.framework` and `ConnichiwaResources.bundle`
4. Open your own project in XCode, and drag `Connichiwa.framework` into root of your Project navigator. Check `Copy items if needed`
5. Drag `ConnichiwaResources.bundle` into the `Supporting Files` folder of your project. Check `Copy items if needed` as well

Connichiwa is now part of your project.

## Dependency: Add Nodelike
Nodelike is a must-have dependency of Connichiwa. It is part of the repository and was already built when you built the `Connichiwa Fat Binary`. Actually, it sits in the same folder as the files from the previous step and the files are called `Nodelike.framework` and `NodelikeResources.bundle`. Perform the same steps as with Connichiwa before.

## Dependency: System Frameworks
As a last step, you need to include the necessary iOS Frameworks that Connichiwa depends on. For this, in your XCode project:

1. Select the project at the top of your Project navigator
2. Select the `Build Phases` tab
3. Expand the `Link Binary With Libraries` phase
4. Click +
5. Search for and add `JavaScriptCore.framework`, `CoreBluetooth.framework` and `CoreLocation.framework`

Done!