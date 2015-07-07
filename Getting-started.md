Getting started with SilenceEngine is fairly easy, as easy as adding a few JAR files to the classpath. This page explains you how to set-up SilenceEngine with your IDE. If you haven't built SilenceEngine till now, see [this page](https://github.com/sriharshachilakapati/SilenceEngine/wiki/Building-from-Source) for instructions on how to build the engine from the source.

Once you have built it, you will have a directory structure similar to this.

```
├── build
│   ├── classes
│   ├── dependency-cache
│   ├── libs
│   │   └── SilenceEngine.jar # Required JAR file
│   ├── resources
│   └── tmp
├── build.gradle
├── gradle
├── libs
│   ├── lwjgl-natives.jar     # Required JAR file
│   └── lwjgl.jar             # Required JAR file
└── src
    └── main
```

First copy the `SilenceEngine.jar` from `build/libs` directory. SilenceEngine has it's own dependencies, so copy `lwjgl.jar` and `lwjgl-natives.jar` from the main `libs` directory. Here is the description of what each JAR file does.

|JAR File|Description|
|:------:|:----------|
|`SilenceEngine.jar`|The main SilenceEngine JAR. This JAR contains the code for the SilenceEngine and also the NativesLoader, which loads the native files automatically for you|
|`lwjgl.jar`|The LWJGL3 JAR file. LWJGL is a library that wraps OpenGL, OpenAL, OpenCL, and GLFW toolkits in Java. This is the main dependancy of SilenceEngine|
|`lwjgl-natives.jar`|This JAR file contains packaged LWJGL natives. LWJGL requires some platform specific natives to run the bindings. This JAR contains them, waiting for the NativesLoader to do the magic of loading them|

The `NativesLoader` is a class that makes the magic loading of LWJGL natives, thus making the setup extremely easy. This class creates a temp directory and extracts the natives upon the launch and when the game quits, it automatically cleans the temp directory and deletes the natives.

> Though the NativesLoader is turned on by default, you may want to disable it if you are going to distribute your game in the form of installer. In that case, running SilenceEngine with the `-DNativesLoader=false` JVM parameter disables the NativesLoader.

You are warned though, that disabling the NativesLoader means that you have to manage the natives on your own, which is often a headache. It is recommended that you keep it enabled.

##Eclipse IDE

These are the steps to setup the project in Eclipse IDE. Follow these steps after creating a Java project.

  - Create a new folder named `libs` besides the `src` folder of your project.
  - Copy the above specified JAR files into the `libs` directory you just created.
  - Now right click on the Project, and click on `Build Path` -> `Add external JARs` and select the JAR files you just copied into the `libs` directory.
  - You are ready to code using SilenceEngine.

##IntelliJ IDEA

These are the steps to setup the project in IntelliJ IDEA. Follow these steps after creating a Java project.

  - Create a new folder named `libs` besides the `src` folder of your project.
  - Copy the above specified JAR files into the `libs` directory you just created.
  - Now right click on the project, and click on `Open Module Settings`
  - In the left side bar of the settings window, select `Libraries` and add the JAR files in the `libs` directory as compile time libraries.
  - You are ready to code using SilenceEngine.

> If you are using the Ultimate Edition, you are not done yet. You have edit the generated project files a bit. Here are the steps for how to edit the project file. These steps are not required if you are using the Community Edition.
>
>  - Close your IDE first. Otherwise that will overwrite the changes you will be making to your project files.
>  - Open up either `YourProject.ipr` or `.idea/libraries/SilenceEngine.xml` into your text editor of choice.
>  - Scroll down until you see the `<library>` tag saying `<library name="SilenceEngine">`. The default code will look like this.
>
>     ```xml
>     <library name="SilenceEngine">
>         <CLASSES>
>             <root url="jar://$PROJECT_DIR$/libs/lwjgl.jar!/" />
>             <root url="jar://$PROJECT_DIR$/libs/SilenceEngine.jar!/" />
>         </CLASSES>
>         <JAVADOC />
>         <NATIVE>
>             <root url="jar://$PROJECT_DIR$/libs/lwjgl-natives.jar!/" />
>         </NATIVE>
>         <SOURCES />
>     </library>
>     ```
>
>  - Move the line under the `NATIVE` tag into the `CLASSES` tag. Now that should look like this.
>
>     ```xml
>     <library name="SilenceEngine">
>         <CLASSES>
>             <root url="jar://$PROJECT_DIR$/libs/lwjgl.jar!/" />
>             <root url="jar://$PROJECT_DIR$/libs/SilenceEngine.jar!/" />
>             <root url="jar://$PROJECT_DIR$/libs/lwjgl-natives.jar!/" />
>         </CLASSES>
>         <JAVADOC />
>         <NATIVE />
>         <SOURCES />
>     </library>
>     ```
>
>  - Now you should be ready to run SilenceEngine.
>
> This is necessary because IntelliJ Ultimate adds the `lwjgl-natives` jar to the `java.library.path` instead of the classpath as the NativesLoader expects, causing a SilenceException saying that it cannot find lwjgl native files. This problem persists even if you have disabled the NativesLoader, as LWJGL cannot find it's natives from the JAR.

##NetBeans IDE

These are the steps to setup the project in NetBeans IDE. Follow these steps after creating a Java project.

  - Create a new folder named `libs` besides the `src` folder of your project.
  - Copy the above specified JAR files into the `libs` directory you just created.
  - Now, right click on the `Libraries` directory inside your project and select `Add JAR/Folder` and select the `libs` folder you just created.
  - You are now ready to code using SilenceEngine.

##Mac OS X fix

Currently, on Mac OS X, you have to run LWJGL on the first thread to have the window open due to the nature of Cocoa implementation. Fortunately, the fix is so simple. Just add `-XstartOnFirstThread` to the JVM arguments in your IDE.

Currently, this is the only way to get it running on the Mac OS X. This JVM argument is impossible to do inside the code, but let's just hope that this will be fixed once LWJGL 3 comes out of alpha stage.

#The Project Skeleton

This section describes the Skeleton of the main class of your game. In SilenceEngine, every game must be sub-classed from the `Game` class in the `com.shc.silenceengine.core` package.

```java
public class MyGame extends Game
{
    // Initialize the resources
    public void init() {}

    // Update game logic
    public void update(float delta) {}

    // Render to screen
    public void render(float delta, Batcher batcher) {}

    // Handle window resize event
    public void resize() {}

    // Dispose the resources
    public void dispose() {}

    public static void main(String[] args)
    {
        new MyGame().start();
    }
}
```

This is the basic template that is going to form as the base of the awesome game you are going to make using this Engine. You may have noticed two arguments passed as `delta` and `batcher`. The `delta` is simply a fraction specifying the length of the previous update, in seconds. I'll not explain the `Batcher` right now, as that is a rather big topic to cover.

So if you run this sample code, you can see the following on the screen:

![First Window](https://github.com/sriharshachilakapati/SilenceEngine/blob/master/wiki-screenshots/first-window.png)

Congratulations, you have successfully created a window using SilenceEngine.
