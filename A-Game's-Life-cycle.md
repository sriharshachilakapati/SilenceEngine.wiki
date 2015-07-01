For every game, there will be a life cycle, which starts at `init()` and ends at `dispose()` methods that you will override from the `Game` class. Let's get through an outline of all the stages in the life of the game. Here are they in order.

  1. **Native Loading**
  2. **Pre-Initialization**
  3. **Initialization**
  4. **Game Loop**
    - ***Update frame***
    - ***Render frame***
  5. **Disposing**

These are the different stages in the life cycle of the game. Along with this, there are sub life cycles called as game states, which we will be covering later in the next wiki page.

## 1. Native Loading:

This is the first stage of the game in the engine. The natives (the dll, dylib and so files) required by LWJGL are unpacked from the classpath JAR into a temporary directory and loads them into the JVM. This occurs first when SilenceEngine is started. If you are not using the `SilenceEngine` and `Game` classes, you can tell the NativesLoader to run manually.

```java
NativesLoader.loadLWJGL();
```

Of course, you should be careful not to call any LWJGL methods before this step as that will result in an `UnsatisfiedLinkError` being thrown by the JVM as it will not find from where to find the called native functions. This native loading is covered extensively in the wiki page [[Using NativesLoader]] in the **Going more low-level** section in the contents.

## 2. Pre-Initialization:

This is the second stage of the game in the engine. This stage is run just after loading the essential LWJGL natives of the running platform are loaded. This stage is intended to allow you to load other natives that you might be using for other libraries. Remember not to place any OpenGL/OpenAL/OpenCL code here, as the contexts are not yet created.

```java
@Override
public void preInit()
{
    switch (SilenceEngine.getPlatform())
    {
        case WINDOWS_32:
        case WINDOWS_64:
            NativesLoader.loadLibrary("natives/myNativeA.dll");
            break;

        case LINUX_32:
        case LINUX_64:
            NativesLoader.loadLibrary("natives/myNativeA.so");
            break;

        case MACOSX:
            NativesLoader.loadLibrary("natives/myNativeA.dylib");
            break;
    }
}
```

This is how you can use the pre initialization stage to load your natives using the natives loader. How this works is covered extensively step in the [[Using NativesLoader]] wiki page. Most of the time, you do not need to use this step because you won't be dealing with natives for most libraries.

## 3. Initialization:

This is the third stage of the game in the engine, and is called before entering the game loop and after the creation of OpenAL and OpenGL contexts and the `Display` window. This is used to load the resources that your game uses. You can either use the ResourceLoader or load the resources manually here.

```java
@Override
public void init()
{
    texture = Texture.fromFilePath(FilePath.getResource("resources/texture.png"));
    model = Model.load(FilePath.getResource("resources/player.obj"));

    // And so on...
}
```

You can also handle the Display here, so if you want your game to launch in fullscreen mode, you have to call `Display.setFullscreen(true)` here in this method.

## 4. Game Loop:

The fourth stage of the game is the game loop, which makes your game different from a standard application and runs it. You can override the game loop by override the `start` method of the Game class if you want, but the default loop is an Interpolated Fixed Timestep game loop that plays catchup by skipping frames automatically when the machine running the game is slow.

### 4.1. Update frame:

This is where you have to place your game logic. You use this to gather input, change the game states, change the positions of the entities, update the animations, etc.,

```java
@Override
public void update(float delta)
{
    // Update the game here
}
```

The delta here is the amount of time it took for the last update in the default time unit (seconds).

### 4.2. Render frame:

This is where you have to render your game to the screen, and nothing else. You do it by overriding the `render` method of the game class like this.

```java
@Override
public void render(float delta, Batcher batcher)
{
    // Render your game to the screen here
}
```

The parameter `delta` here is different from the `delta` of in the update frame stage. Here, it is the interpolation that explains how much the game is lagging, where a value of **1** means we are lagging by one frame, and **0** means there is no lag. Useful if you want to do interpolated rendering, but usually it is ignored.

## 5. Disposing:

This is the last stage in the life cycle of the game. Here, any resources that your game uses are meant to be disposed. That is done by overriding the `dispose` method of the game class.

```java
@Override
public void dispose()
{
    // Dispose all the resources here
}
```

Almost every object that deal with resources, say like textures, sounds, any OpenGL objects, any OpenAL objects, or any objects that depend on OpenGL or OpenAL require disposing, just call `dispose` on those objects.
