SilenceEngine is implemented as a modular game engine, that is, it is a collection of different engines. All these engines are separate modules that drive certain parts of the game. Every engine implements the `IEngine` interface and has the following methods.

```java
public interface IEngine
{
    public void init();
    public void beginFrame();
    public void endFrame();
    public void dispose();
}
```

The engines additionally implement other useful methods like utility methods (not classes which go into the utils package instead), like intersection methods of the `CollisionEngine` or the graphics state changing methods of the `GraphicsEngine`. There are different engines that represent different aspects of a game.

  - **GraphicsEngine**
  - **AudioEngine**
  - **CollisionEngine**
  - **InputEngine**

As their name suggests, they all manage their respective aspects of the game. The GraphicsEngine takes account of what `Material` is being used, the clear color of the screen, etc., The CollisionEngine takes care of collision detection and resolution, etc., All these engines are managed in a single engine called SilenceEngine, which can be called like this.

```java
SilenceEngine.graphics;  // GraphicsEngine
SilenceEngine.audio;     // AudioEngine
SilenceEngine.collision; // CollisionEngine
SilenceEngine.input;     // InputEngine
```

Most of the time, you do not use these engines directly, the main `Game` class takes care of this for you. It will call the engine methods automatically, and hence I call the game class as the core engine, it manages all the other engines as part of the game loop. This is useful if you are using your own game loop by overriding the start method.

```java
@Override
public void start()
{
    NativesLoader.loadLWJGL();
    preInit();

    SilenceEngine.getInstance().init();
    init();

    double start = TimeUtils.currentSeconds();
    double end   = TimeUtils.currentSeconds();
    double elapsed = end - start;

    while (game.isRunning())
    {
        start = TimeUtils.currentSeconds();

        // Begin a frame in SilenceEngine
        SilenceEngine.getInstance().beginFrame();

        update((float) elapsed);
        render((float) elapsed, SilenceEngine.graphics.getBatcher());

        // End the frame in SilenceEngine
        SilenceEngine.getInstance().endFrame();

        end = TimeUtils.currentSeconds();
        elapsed = end - start;
    }

    dispose();
    SilenceEngine.getInstance().dispose();

    Game.end();
}
```

The above snippet simply overrides the default game loop with an implementation of a variable time step loop. The default loop is a fixed time step loop, which works in most of the games and is recommended to use. The above snippet is just given for information on how the engines drive your game.
