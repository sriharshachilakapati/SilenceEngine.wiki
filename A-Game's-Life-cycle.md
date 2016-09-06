Every game using SilenceEngine have four stages when viewed in a high level manner. The different stages are mentioned clearly in the following image.

![The Life Cycle](screenshots/life_cycle.png)

## Engine Initialization

This is the first stage of the game. Once the platform's entry point is invoked the JVM and the program started, the platform specific runtime (part of the respective backend) will start the work. It will create the devices that you use in SilenceEngine, and assigns them to the references in the `SilenceEngine` class. Platform detection, if required, will also be done here. Once the dependencies are loaded, then the runtime starts the game.

## Game Initialization

The second stage of the game is its initialization. This is where you load the resources that you need for your game. All the textures, sounds, levels, fonts, what not, anything that your game uses will be initialized here. The display window is created before hand. Once this is done, you will enter into the next stage.

## The Game Loop

The game loop is the stage which happens while the user is playing the game. It constantly updates the world, checks for window resize events, resizes the viewport and renders to the screen. The input polling and ticking of timers is handled automatically.

## Termination of Game

Once the user decides to close the game, the game loop ends, and the dispose routine is called. This is where you write your clean up code and dispose any resources.

## Game class skeleton

These events reach the game via the methods that you override from the `Game` class. The following shows the code example of all the methods.

~~~java
public class MyGame extends Game
{
    @Override
    public void init()
    {
        // Initialization of the game is done here
    }

    @Override
    public void update(float deltaTime)
    {
        // Update the game, check for input etc.,
    }

    @Override
    public void resized()
    {
        // Handle the game display resized event here
    }

    @Override
    public void render(float deltaTime)
    {
        // Render the game to the screen here
    }

    @Override
    public void dispose()
    {
        // This is the place to keep all the cleanup code.
    }
}
~~~

## Development mode

A game in SilenceEngine is in development mode by default, which means additional checks will be performed on the data that you pass to the GPU or the sound card. Once you are sure that there are no bugs in these areas, you can disable these checks which will give you a performance boost just before release.

~~~java
static
{
    Game.DEVELOPMENT = false;
}
~~~

Just place that block in your game class and this will disable these tests. This will disable checking for GL and AL errors on each and every native call, and increases performance.

You can now jump into your game, or continue reading [[Separating Game states]] page.
