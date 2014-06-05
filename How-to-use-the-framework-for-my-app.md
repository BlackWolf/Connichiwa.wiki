Using the framework in your application is fairly easy. 

As of now, Connichiwa is a pure iOS framework, so you need an iOS application in Xcode ready. 

### Clone Connichiwa
`git clone git@github.com:BlackWolf/Connichiwa.git` ;-)

### Download Dependencies
Connichiwa needs Nodelike in order to run. Therefore, I added Nodelike as a submodule to the repository, so downloading it can be done easily by issueing the following commands in the Connichiwa directory:

    git submodule update --init --recursive

### Include Connichiwa
To use Connichiwa you have to add it to your project, make sure its resources are present and then do the same with Nodelike, as Connichiwa cannot run without Nodelike. Don't worry, the process is fairly easy and takes less than five minutes!

1. Open the Connichiwa Xcode project
2. Build the "Connichiwa Fat Binary" target by justing pressing the Play button
3. Right-click `Products/libConnichiwa.a` in the Navigator and select "Show in Finder". The directory will contain a `Connichiwa.framework` and `ConnichiwaResources.bundle` - those are the two files we need.
4. Open the project where you want to use Connichiwa
5. Drag the framework into the "Frameworks" folder of your project and select the "Copy" option
6. Drag the bundle into the "ProjectNameResources" folder of your project. Also select the "Copy" option

You have now added the framework and the needed resources for Connichiwa to your project. One more step and we are good to go: We need to make sure the resources needed by the framework are copied to your app when it is built:

1. Select your project in the Xcode Navigator (left sidebar)
2. Select the "Build Phases" tab
3. Drag `ConnichiwaResources.bundle` from the "ProjectNameResources" folder to the "Copy Bundle Resources" phase

Connichiwa.framework is now part of your project. 

### Include Nodelike
Unfortunately, I cannot deliver Nodelike directly within the Connichiwa framework. Therefore, perform the same steps as you did in the previous section for Connichiwa, but this time for the Nodelike project found in the Nodelike folder of the Connichiwa repo.

### Include System Frameworks
As a final step there is one system framework that your app needs to include: Again, go to the "Build Phases" of your application and add the following system frameworks to the "Link Binary With Libraries" phase:
`JavaScriptCore.framework`
`CoreBluetooth.framework`
`CoreLocation.framework`

**NOTE**: In the future, I will offer the .framework and .bundle files directly so you can just download them. For now, you have to build them yourself ;-)