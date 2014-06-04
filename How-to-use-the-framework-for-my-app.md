Using the framework in your application is fairly easy. 

As of now, Connichiwa is a pure iOS framework, so you need an iOS application in Xcode ready. Clone the git repository. You can then download the submodules (dependencies that are already deployed with Connichiwa) by using:

    git submodule init
    git submodule update

This will pull down the dependencies. For now, this is just Nodelike, which will be pulled into the Nodelike directory.

You now have the xcode projects ready if you want to change or extend Connichiwa in any way. If you just want to use it as-is, do the following steps:

1. Open the Nodelike project in the Nodelike folder
2. Build the "Nodelike Fat Binary" target
3. Right-click "libNodelike.a" in the navigator and select "Show in Finder"
4. The directory will contain a `Nodelike.framework` and `NodelikeResources.bundle`. Drag the framework into the "Frameworks" directory of your own project and select the "Copy" option
5. Drag the bundle into the ProjectNameResources folder of your project. Also select the "Copy" option
6. Select your project in the Xcode Navigator (at the very top)
7. Select "Build Phases"
8. Drag the bundle file from the ProjectNameResources folder to the "Copy Bundle Resources" phase
9. Do the exact same steps, but with the Connichiwa project, the `Connichiwa.framework` and the `ConnichiwaResources.bundle` files
10. All done! 

**NOTE**: In the future, I will offer the .framework and .bundle files directly so you can just download them. For now, you have to build them yourself ;-)