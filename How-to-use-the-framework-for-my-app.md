Using the framework in your application is fairly easy. 

As of now, Connichiwa is a pure iOS framework, so you need an iOS application in Xcode ready. Then, clone the Connichiwa git repository using `git clone`

### Download Dependencies
Connichiwa needs Nodelike in order to run. Luckily, I added Nodelike as a submodule to the repository, so downloading it can be done easily by issueing the following commands in the Connichiwa directory:

    git submodule init
    git submodule update

### Build Connichiwa
If you want to make changes to Connichiwa (or Nodelike, for that matter) you can do so now by just opening their xcode projects and start coding. If you want to use them as-is, you have to build the necessary files:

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

All done!

### Build Nodelike
Do the exact same steps as you just did with Connichiwa, but with Nodelike. This is needed because Connichiwa depends on Nodelike - it will not run without it. Nodelike is found in the `Nodelike` subfolder of the main repository folder. The naming is the same as with Connichiwa - `Nodelike.framework` and `NodelikeResources.bundle`.

**NOTE**: In the future, I will offer the .framework and .bundle files directly so you can just download them. For now, you have to build them yourself ;-)