Using the framework in your application is fairly easy. 

As of now, Connichiwa is a pure iOS framework, so you need an iOS application in Xcode ready. 

### Clone Connichiwa
`git clone git@github.com:BlackWolf/Connichiwa.git` ;-)

### Download Dependencies
Connichiwa needs Nodelike in order to run. Therefore, I added Nodelike as a submodule to the repository, so downloading it can be done easily by issueing the following commands in the Connichiwa directory:

    git submodule update --init --recursive

### Use Connichiwa
The simplest method of using Connichiwa is to add the xcode project as a "framework" to your project:

1. Drag the `Connichiwa.xcodeproj` file to the "Frameworks" folder of your project in the Xcode navigator (left sidebar)
2. Click on your project in the navigator
3. Switch to the "Build Phases" tab
4. Add `Connichiwa` as a target dependency (the one with the little library next to it)
5. Add `libConnichiwa.a` to the "Link Binary With Libraries" Phase
6. Click the arrow next to the Connichiwa project in your Frameworks folder, then click the arrow next to the "Products" folder
7. Drag `ConnichiwaResources.bundle` into the "Copy Bundle Resources" phase
6. Do the exact same thing with Nodelike, found in the "Nodelike" folder of Connichiwa: Drag `Nodelike.xcodeproj` into "Frameworks", add `Nodelike` to the dependencies, add `libNodelike.a` to the linked binaries and add `NodelikeResources.bundle` to "Copy Bundle Resources"

You are all set up!

### Alternative: Using `Connichiwa.framework`
Instead of using the entire project as a framework you can cleanly add Connichiwa as a library. In my opinion it's the cleaner way if you want to use Connichiwa as-is, but it's also more work:

1. Open the Connichiwa project
2. Build the "Connichiwa Fat Binary" target by justing pressing the Play button
3. Right-click `Products/libConnichiwa.a` in the Navigator and select "Show in Finder". The directory will contain a `Connichiwa.framework` and `ConnichiwaResources.bundle`
4. Open your own project where you want to use Connichiwa
5. Drag the framework into the "Frameworks" folder of your project and select the "Copy" option
6. Drag the bundle into the "ProjectNameResources" folder of your project. Also select the "Copy" option

You have now added the framework and the needed resources for Connichiwa to your project. One more step and we are good to go: We need to make sure the resources needed by the framework are copied into your app when it is built:

1. Select your project in the Xcode Navigator (left sidebar)
2. Select the "Build Phases" tab
3. Drag `ConnichiwaResources.bundle` from the "ProjectNameResources" folder to the "Copy Bundle Resources" phase

Connichiwa.framework is now part of your project. Unfortunately, you have to repeat this process with Nodelike as well in order for the framework to work.`.

**NOTE**: In the future, I will offer the .framework and .bundle files directly so you can just download them. For now, you have to build them yourself ;-)